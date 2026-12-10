---
title: "Release Notices and a Release Log as Two Small GitHub Actions"
slug: release-log-and-slack-notifications-github-actions-custom-actions
date: 2025-08-25
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [github-actions, slack, notifications, javascript, release-management]
---

A deploy pipeline is easier to trust when it talks. People want to know that a build started, that a deploy finished, who triggered it and which version went out, ideally without opening the Actions tab. Two small custom actions cover most of it: a composite action that posts status messages to Slack, and a JavaScript action that writes a release record to a log service. Service names and URLs are placeholders.

<!-- truncate -->

Part of the CI/CD series, after [deploying through a bastion](/blog/deploy-through-bastion-temporary-firewall-rules-github-actions).

## Two kinds of custom action

GitHub offers three ways to package an action. Two are useful here:

- **Composite actions** are a list of steps with inputs, written in YAML. They suit glue code such as "post this message".
- **JavaScript actions** run Node code. They suit anything with real logic, or where shell quoting would hurt.

Both live in a folder with an `action.yml`, and a workflow calls them by path or by repo:

```yaml
- uses: acme/pipelines/.github/actions/notify@main
  with:
    state: build-started
    service: api
    RELEASE_TAG: ${{ env.RELEASE_TAG }}
```

## A status notifier as a composite action

The notifier takes a `state` input and posts a different Slack message for each state. One step per state, each guarded by an `if`:

```yaml
name: Notify
inputs:
  state:
    description: build-started, build-completed, deploy-started, deploy-completed or error
  service:
    description: Service being deployed
  RELEASE_TAG:
    description: Release tag or commit id
  environment:
    description: development or production
  SLACK_WEBHOOK:
    description: Slack incoming webhook URL

runs:
  using: composite
  steps:
    - name: Deploy started
      if: ${{ inputs.state == 'deploy-started' }}
      shell: bash
      run: |
        curl -X POST -H "Content-type: application/json" -m 2 -d '{
          "text": "Deploying ${{ inputs.service }} ${{ inputs.RELEASE_TAG }} to ${{ inputs.environment }}"
        }' "${{ inputs.SLACK_WEBHOOK }}"
```

The pipeline then calls it at the interesting points: when the build starts and completes, and when the deploy starts and completes. The `-m 2` is a deliberate detail. It gives the request a two second timeout, so a slow chat service cannot hold up a deploy.

Failures need a different mechanism, because a normal step never runs after an earlier step fails. A final job with `if: failure()` and `needs:` pointing at the jobs it watches is the usual way, and it needs `needs` to work, which comes up again in [the hardening post](/blog/hardening-a-github-actions-deploy-pipeline).

## A release log as a JavaScript action

Chat messages scroll away. A release log is a durable record: project, version, link to the release notes, and who ran it. A small Node action can post that to any HTTP endpoint, such as an internal service or a spreadsheet API.

```yaml
# action.yml
name: ReleaseLog
inputs:
  tag:
    description: Release tag
  actor:
    description: Who triggered the release
  repo:
    description: Repository name
  message:
    description: Release notes text
runs:
  using: node20
  main: dist/index.js
```

```js
// index.js
const core = require('@actions/core');

const tag = core.getInput('tag');
const repo = core.getInput('repo');
const actor = core.getInput('actor');
const message = core.getInput('message');

async function run() {
  await fetch('https://releases.example.com/api/log', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      project: repo,
      version: tag,
      log: `https://github.com/acme/${repo}/releases/tag/${tag}`,
      releasedBy: actor,
    }),
  });

  await fetch('https://releases.example.com/api/notify', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ project: repo, version: tag, message }),
  });
}

run().catch((err) => core.setFailed(err.message));
```

Notice `main: dist/index.js`. A JavaScript action runs the file you point at, and the runner does not install your dependencies. The usual approach is to bundle the code and its packages into a single file with a tool such as `ncc` and commit that `dist/` folder. It looks odd in a code review, since the diff shows generated code, and it is simply how these actions work. Rebuild before every release of the action, or the workflow runs stale code.

## Two traps in the calling workflow

**An input you forget to pass is an empty string, not an error.** `core.getInput('repo')` returns `""` when the caller omitted `repo`, and a template string happily builds `https://github.com/acme//releases/tag/v1.0.0`. The release log gets a broken link, and no step fails. When an input is required in practice, check it at the top of the action and fail loudly:

```js
const repo = core.getInput('repo', { required: true });
```

The `required` option throws when the input is missing or empty. Putting `required: true` in `action.yml` documents the intent, though the check is the code's.

**Say what happens when the log service is down.** The sketch above fails the step. For a release log you probably want the deploy to stay green and the failure to be noisy elsewhere. Make that choice on purpose: either `continue-on-error: true` at the call site, or catch the error inside the action and use `core.warning`.

## Keeping secrets out of the message

A Slack webhook URL is a secret, and so is anything in release notes you would not post publicly. Pass the webhook through `secrets`, never in an `inputs` default. Also remember that the text in `-d '{...}'` is built by interpolating `${{ }}` values into a shell script. Values you control are fine. Free text from a commit message or a PR title is not, and belongs in an environment variable, which the next post covers.

## Is it worth building?

Both actions are under a hundred lines, and they remove a steady stream of "did that go out?" questions. The notifier is a good first custom action because it is tiny and tolerant of failure. The release log earns its place when more than one person can ship, because the record answers "which version is running, and who put it there".

Next: [hardening the pipeline](/blog/hardening-a-github-actions-deploy-pipeline).
