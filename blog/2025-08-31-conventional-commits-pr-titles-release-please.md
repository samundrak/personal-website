---
title: "Conventional Commits in Practice: Enforcing the Format So Release-Please Sees Every Change"
slug: conventional-commits-pr-titles-release-please
date: 2025-08-31
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [conventional-commits, release-please, git, github, ci-cd]
---

Automated releases are only as good as the commit messages that feed them. A tool such as release-please reads those messages to decide the next version and write the changelog, so a message that does not follow the convention is invisible to it. Getting a team to write them consistently is a process problem, not a tooling one. This is a practical approach built around one idea: enforce the format where it is cheapest, on the pull request title.

<!-- truncate -->

The last post in the CI/CD series. It pairs with [Release-Please in a Monorepo](/blog/release-please-monorepo-release-and-deploy-flow).

## The format

A conventional commit message has a type, an optional scope and a description:

```text
<type>(<scope>): <description>

[optional body]

[optional footer, e.g. BREAKING CHANGE: ...]
```

The types that matter for versioning:

| Message | Effect on the version |
| --- | --- |
| `fix: handle empty cart` | patch (1.4.0 to 1.4.1) |
| `feat: add refund endpoint` | minor (1.4.0 to 1.5.0) |
| `feat!: drop the v1 API` | major (1.4.0 to 2.0.0) |
| `chore: bump dependencies` | no release by itself |
| `docs:`, `test:`, `refactor:`, `ci:` | no release by itself |

A `BREAKING CHANGE:` footer in the body also marks a major bump. Everything else is housekeeping and appears in a changelog only if you configure it to.

## Where the message comes from

Teams usually merge in one of three ways, and each changes what release-please sees:

- **Squash merge.** GitHub creates one commit on the default branch, using the PR title as the subject. This is the easiest case, because only the title needs to be right.
- **Merge commit.** The default branch gets a "Merge pull request" commit, plus every commit from the branch. Release-please reads the individual commits, and a messy branch history becomes a messy changelog.
- **Rebase merge.** Each commit lands as is, so every commit needs a good message.

For a team that wants a clean changelog without policing every commit, squash merge plus a checked PR title is the simplest route. In the repository settings, allow squash merging, set the default message to the PR title, and disable the other two.

## Enforce it on the PR title

Asking people to remember a format fails. A check that fails the pull request does not. Several actions validate a PR title against the convention. One widely used example:

```yaml
name: PR title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  pull-requests: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            docs
            refactor
            test
            chore
            ci
          requireScope: false
```

Make the check required in branch protection. Now a title such as "updated stuff" cannot merge, and the failure message tells the author what to change. This workflow is written from the action's documentation and is not tested against a live repo here, so check its options before relying on it.

## Scopes in a monorepo

In a monorepo, release-please decides which app a commit belongs to by the files it touches, not by the scope text. A `fix(api): ...` that only changes `apps/web` is still counted for the web app. Scopes are therefore documentation for humans and for the changelog. If you want them consistent, the same title check can list the allowed scopes:

```yaml
          scopes: |
            api
            web
            admin
```

A single PR that touches two apps produces a release entry for both. Keep PRs focused when you can, or accept that one title describes both.

## Optional: check commits locally

A commit hook gives faster feedback than waiting for CI:

```text
git commit -m "fix: handle empty cart"   # accepted
git commit -m "fixed stuff"              # rejected locally by the hook
```

Tools such as commitlint with a Git hook manager do this. It helps people who commit often, and it is easy to bypass, so treat it as a convenience and keep the PR title check as the rule.

## Things that go wrong

- **A feature hidden in a `chore`.** The commit ships behaviour, and the release PR never includes it. Reviewers should read the type as part of the review.
- **A breaking change without the marker.** The version goes up by a minor, consumers upgrade, and things break. Add the `!` or the footer when the change is breaking, and say what to do about it in the body.
- **Reverts.** A revert commit needs the right type too (`revert:` or `fix:`), or the original feature stays in the changelog.
- **Release-please PRs themselves.** The release PR title (`chore(main): release api 2.10.0`) follows the convention too. If the title check applies to it, make sure the format is allowed.
- **Existing history.** Turning the convention on in a repo whose past commits are free-form is fine. Set the starting point in the release-please config so it ignores older history.

## What to expect

The convention does not make a better product, and it does a small job well: it turns "what changed since the last release" into something a tool can answer. The investment is a one-time repository setting, one required check and a short note in the contributing guide. After that, versions and changelogs write themselves, and the release PR becomes a place to review rather than to compose.

Back to the start of the series: [Release-Please in a Monorepo](/blog/release-please-monorepo-release-and-deploy-flow).
