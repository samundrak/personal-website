---
title: "Release-Please in a Monorepo: One Release PR per App, and a Deploy on Every Tag"
slug: release-please-monorepo-release-and-deploy-flow
date: 2025-08-14
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [release-please, github-actions, monorepo, ci-cd, conventional-commits]
---

A monorepo with several apps has an awkward release problem: the API, the storefront and the admin app each need their own version, their own changelog and their own deploy, but they all live in one history. Release-please solves most of it by reading your commit messages. This post walks through a setup where every app gets its own release pull request, and merging one creates a tag that kicks off that app's deploy. The shop and app names are made up.

<!-- truncate -->

## How a version gets decided

Release-please does not look at your code. It reads commit messages written in the [conventional commits](https://www.conventionalcommits.org/) style and decides the next version from them:

- `fix: ...` bumps the patch version.
- `feat: ...` bumps the minor version.
- `feat!: ...` or a `BREAKING CHANGE:` footer bumps the major version.
- `chore:`, `docs:` and similar do not trigger a release on their own.

In a monorepo it also needs to know which commits belong to which app, and it works that out from the paths a commit touches. A commit that only changes files under `apps/api` counts toward the API's next version and nobody else's.

## The configuration

Two files at the repo root drive everything. The config lists each app as a package with its own settings:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "bootstrap-sha": "<commit to start reading history from>",
  "separate-pull-requests": true,
  "packages": {
    "apps/api": {
      "release-type": "node",
      "changelog-path": "CHANGELOG.md",
      "bump-minor-pre-major": false,
      "draft": false,
      "prerelease": false
    },
    "apps/web": { "release-type": "node", "changelog-path": "CHANGELOG.md" },
    "apps/admin": { "release-type": "node", "changelog-path": "CHANGELOG.md" }
  }
}
```

`separate-pull-requests` is the setting that gives each app its own release PR instead of one combined PR. `bootstrap-sha` tells release-please how far back to read history the first time, which matters in a repo that already has thousands of commits.

The second file, `.release-please-manifest.json`, records the current released version of each path:

```json
{
  "apps/api": "2.9.2",
  "apps/web": "1.4.0",
  "apps/admin": "1.0.0"
}
```

Release-please updates this file in each release PR, so it is the source of truth for "what is released right now". One thing to watch: an app that is in the manifest but missing from the config's `packages` never gets a release PR. It looks released, and nothing ever happens.

## The workflow

The workflow runs on every push to the default branch:

```yaml
name: Release Please
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: google-github-actions/release-please-action@v3
        id: release
        with:
          command: manifest
          token: ${{ secrets.GITHUB_TOKEN }}
          default-branch: main
          monorepo-tags: true
```

`command: manifest` makes it use the two files above. `monorepo-tags: true` prefixes each tag with the app's name, so you get tags like `api-v2.9.2` and `web-v1.4.0` instead of a single global `v2.9.2` that could mean anything.

The result is a loop that needs no one to run it:

```text
developer merges  feat: add refund endpoint   (touches apps/api)
        |
        v
push to main --> release-please runs
        |
        v
opens or updates one PR: "chore(main): release api 2.10.0"
   - bumps version in apps/api/package.json
   - adds entries to apps/api/CHANGELOG.md
   - updates .release-please-manifest.json
        |
        v
team merges the release PR when ready
        |
        v
release-please creates the tag api-v2.10.0 and a GitHub release
```

The release PR is also a natural place for a human check. Until someone merges it, nothing is released, and more commits just update the same PR.

## From a tag to a deploy

Creating a tag is not the same as deploying. The next link is the one most setups get wrong. Events created with the built-in `GITHUB_TOKEN` do not start other workflow runs, with one documented exception: `workflow_dispatch`. A `push` of the new tag would therefore not trigger a deploy workflow, so the release job calls the dispatch API itself:

```yaml
      - uses: actions/github-script@v7
        if: ${{ steps.release.outputs.releases_created }}
        with:
          script: |
            const outputs = ${{ toJson(steps.release.outputs) }};
            const path = JSON.parse(outputs.paths_released)[0];  // e.g. "apps/api"
            const tag = outputs[`${path}--tag_name`];            // e.g. "api-v2.10.0"

            await github.rest.actions.createWorkflowDispatch({
              owner: context.repo.owner,
              repo: context.repo.repo,
              workflow_id: 'deploy.yml',
              ref: tag,
              inputs: { message: outputs[`${path}--body`] },
            });
```

Release-please exposes outputs per path, such as `apps/api--tag_name` and `apps/api--body` (the changelog text). The deploy workflow receives that text as its release note.

The deploy workflow then has to work out which app it is deploying. The tag already says so, because of `monorepo-tags`:

```text
workflow_dispatch on ref  api-v2.10.0
        |
        v
split the tag on "-"  -->  service = "api", version = "v2.10.0"
        |
        v
lookup table for the service
   api   -> port 3001, settings "prod/api"
   web   -> port 3000, settings "prod/web"
   admin -> port 3002, settings "prod/admin"
        |
        v
call the shared build-and-deploy workflow with those values
        |
        v
notify: post the tag, release link and who ran it
```

```yaml
      - id: info
        run: |
          tag="${{ github.ref_name }}"
          echo "service=${tag%%-*}" >> "$GITHUB_OUTPUT"
          echo "version=${tag#*-}"  >> "$GITHUB_OUTPUT"
```

Because the dispatch uses `ref: tag`, the workflow file that runs is the one as it existed at that tag, and `github.ref_name` is the tag itself. That is what lets a single workflow serve every app.

## Pitfalls

- **Hyphens in names.** Splitting the tag on the first `-` works while service names are single words. A service called `admin-panel` becomes `admin` plus `panel-v1.0.0`. Either keep names hyphen-free or split on the last `-v`.
- **More than one release in a run.** `paths_released` is a list. The snippet above takes the first entry. If two release PRs are merged close together, one run can release both, and only one deploy gets dispatched. Loop over the list instead.
- **An app left out of the config.** It stays at its manifest version forever, with no error.
- **A bad bootstrap point.** Set `bootstrap-sha` too far back and the first release PR contains a huge changelog. Set it too late and you miss real changes.
- **Commit messages that do not follow the format.** A merge commit titled "update stuff" is invisible to release-please. Enforce the format on pull request titles if you squash merge.
- **Permissions.** Broad settings such as `permissions: write-all` on the release job work, but the job only needs contents and pull-request write access, plus actions write access for the dispatch call.
- **The action itself.** The `google-github-actions/release-please-action` v3 used above has since moved to the `googleapis` organisation with a newer major version. Check the current docs before copying the YAML.

## What this does not cover

The newer action version is untested here, so the snippets target v3. The deploy step is shown only as a lookup and a call into a shared workflow. Building images, credentials and the target servers are deliberately left out, and they are a separate topic.

The part worth keeping, whatever you build around it, is the shape: commit messages decide versions, a release PR is the gate, the tag carries the app's name, and the deploy reads that name instead of being told.
