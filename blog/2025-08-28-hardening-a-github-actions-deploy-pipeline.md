---
title: "Hardening a GitHub Actions Deploy Pipeline: A Review Checklist"
slug: hardening-a-github-actions-deploy-pipeline
date: 2025-08-28
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [github-actions, security, ci-cd, devops, code-review]
---

A pipeline that works is not the same as a pipeline you can trust. Deploy workflows grow by accretion: a fix here, a new service there, an input added for one caller. This is a review checklist for a typical release and deploy setup of the kind described earlier in this series, with the reason for each item. Everything below comes from reading workflow files. None of the fixes were tested by running a broken deploy, so each one is a recommendation, not a measured result.

<!-- truncate -->

Part of the CI/CD series. It builds on [reusable workflows](/blog/reusable-github-actions-workflows-shared-repo), [the bastion deploy](/blog/deploy-through-bastion-temporary-firewall-rules-github-actions) and [the notifier actions](/blog/release-log-and-slack-notifications-github-actions-custom-actions).

## 1. Failure alerts that never fire

A shared workflow often ends with a notify job meant to tell the team when a deploy fails:

```yaml
jobs:
  start:
    uses: acme/pipelines/.github/workflows/build.yml@main
  notify:
    runs-on: ubuntu-latest
    if: failure()
    steps:
      - uses: rtCamp/action-slack-notify@v2.0.2
```

The `failure()` function reports whether any job this job depends on has failed. This `notify` job has no `needs`, so it depends on nothing, and the condition is never true. The alert looks configured and never runs. The fix is one line:

```yaml
  notify:
    needs: start
    if: failure()
```

If you want the alert on any outcome, use `needs` with `if: always()` and inspect `needs.start.result` in the message.

## 2. Cleanup that only runs on success

Anything that must happen whether or not the deploy worked, such as revoking a firewall rule or removing a temporary file, needs `if: always()`. Without it, the step is skipped as soon as an earlier step fails, which is exactly when cleanup matters most. The previous post shows the case in detail.

## 3. Moving tags and `@main`

Look at every `uses:` line and ask what it points at:

```yaml
uses: actions/checkout@v2                      # old major version
uses: google-github-actions/release-please-action@v3
uses: shimataro/ssh-key-action@v2              # third party, tag only
uses: acme/pipelines/.github/workflows/main.yml@main   # a branch
```

A tag can be moved by whoever owns the action, and a branch changes with every merge. For third-party actions that handle secrets, such as SSH keys and cloud credentials, pin to a full commit SHA and let a dependency bot propose updates. For your own shared repo, a version tag you control (`@v1`) is a reasonable compromise. Also retire old major versions: `checkout@v2` and similar run on runtimes that have since been deprecated.

## 4. Broad permissions

```yaml
permissions: write-all
```

This gives the job's token write access to everything in the repository. A release job needs to write contents and pull requests, and to start another workflow:

```yaml
permissions:
  contents: write
  pull-requests: write
  actions: write
```

Set `permissions` explicitly at the top of each workflow, and start from the minimum. A job that does not list a scope does not get it.

## 5. Script injection through `${{ }}`

When a step writes `${{ inputs.something }}` inside a `run:` block, GitHub substitutes the text before the shell sees it. If the value can ever contain a quote or a command, it becomes part of the script:

```yaml
run: |
  ansible-playbook deploy.yml --extra-vars 'parameterstorename=${{ inputs.parameterstore }}'
```

When inputs come only from maintainers who can already deploy, the risk is small. It stops being small the day an input comes from a PR title, a branch name or an issue body. The safe pattern costs one extra line, because the value reaches the shell as data in an environment variable:

```yaml
env:
  PARAMSTORE: ${{ inputs.parameterstore }}
run: |
  ansible-playbook deploy.yml --extra-vars "parameterstorename=${PARAMSTORE}"
```

## 6. Downloading code and not checking it

A deploy that fetches its own playbook looks like this:

```bash
curl -O https://cdn.example.com/<hash>/ansible.zip
unzip -o ansible.zip -d ansible
```

Whatever is at that URL runs with deploy credentials. Pin a checksum and verify it, or better, keep the playbooks in the repository and check them out at the exact commit being deployed:

```bash
echo "<sha256>  ansible.zip" | sha256sum -c -
```

A second thing to look for here: two download steps writing to the same file, with the later one guarded by a condition. The later step overwrites the first. It may be intended, and it deserves a comment.

## 7. Trusting a host key on first contact

```bash
ssh-keyscan -p "$PORT" -H "$HOST" >> ~/.ssh/known_hosts
```

`ssh-keyscan` records whatever key the host presents right now. That protects against later changes and does nothing against a man in the middle on this connection. Store the expected host key (or its fingerprint) as a variable and write that to `known_hosts` instead.

## 8. `continue-on-error` hides real problems

```yaml
- name: Add runner IP to security group
  continue-on-error: true
```

On a cleanup step that can fail harmlessly, this is correct. On a step that sets up access, it lets the job continue and fail later, with a confusing error far from the cause. Use it on steps where failure truly does not matter, and not as a way to make a workflow green.

## 9. Optional inputs that are secretly required

A composite action with an input documented as optional, which the code uses to build a URL, will produce a bad URL silently when a caller omits it. List the inputs your pipeline passes and compare them with what each action reads. Missing ones are bugs that nothing reports.

## 10. A deploy trigger left on a feature branch

A workflow with `on: push: branches: [feat/some-experiment]` and a hard-coded environment is usually a leftover from testing. It deploys to a real environment whenever someone pushes to that branch. Search for branch names in `on:` blocks, and remove or fence them.

## A short order of work

If time is limited, the changes with the most effect for the least work are: add `needs` to the failure notifier, put cleanup under `if: always()`, replace `write-all`, and move `${{ }}` values in `run:` blocks into `env`. Pinning actions and verifying downloads come next, and they take longer.

None of this was run against a live pipeline for this post, so test each change on a non-production service first.

The last post in the series covers [conventional commits and PR titles](/blog/conventional-commits-pr-titles-release-please), the input that makes release-please work.
