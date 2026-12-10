---
title: "Reusable GitHub Actions Workflows: One Shared Repo for Every Project's Build and Deploy"
slug: reusable-github-actions-workflows-shared-repo
date: 2025-08-18
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [github-actions, ci-cd, reusable-workflows, devops, monorepo]
---

Every project that deploys ends up with the same few hundred lines of YAML: log in to the cloud, build an image, push it, run a playbook, tell the team. Copy that into ten repositories and the first bug fix becomes ten pull requests. GitHub's reusable workflows let you keep the pipeline in one repository and have every project call it. This is how that shape looks, and the trade-off you accept when you do it. Organisation, repo and service names are made up.

<!-- truncate -->

This is part of a small CI/CD series that starts with [Release-Please in a Monorepo](/blog/release-please-monorepo-release-and-deploy-flow).

## The shape

A shared repository, call it `acme/pipelines`, holds three workflows that call each other. Application repositories hold only a thin caller.

```text
application repo (acme/shop)               shared repo (acme/pipelines)
-----------------------------              ----------------------------------
release.yml  --- uses --->   main.yml   (entry point, accepts inputs)
                                |
                                +--- uses --->  build.yml   (build + push image)
                                                   |
                                                   +--- uses --> deploy.yml (run playbook)
```

A reusable workflow is an ordinary workflow file with a `workflow_call` trigger. Its `inputs` are its public interface:

```yaml
# acme/pipelines/.github/workflows/main.yml
name: Builder
on:
  workflow_call:
    inputs:
      service:
        required: true
        type: string
      environment:
        required: true
        type: string
        default: development
      port_map:
        required: true
        type: string
      release_tag:
        required: true
        type: string
      repository:
        description: Image repository name (optional, defaults to the calling repo)
        type: string

jobs:
  start:
    permissions:
      id-token: write
      contents: read
    uses: acme/pipelines/.github/workflows/build.yml@main
    secrets: inherit
    with:
      service: ${{ inputs.service }}
      environment: ${{ inputs.environment }}
      port_map: ${{ inputs.port_map }}
      RELEASE_TAG: ${{ inputs.release_tag }}
      repository: ${{ inputs.repository }}
```

The caller in an application repo is short:

```yaml
jobs:
  deploy:
    permissions:
      id-token: write
      contents: read
    uses: acme/pipelines/.github/workflows/main.yml@main
    with:
      service: api
      environment: production
      port_map: "28341:3001"
      release_tag: ${{ needs.release_processor.outputs.tag }}
    secrets: inherit
```

## Details that decide whether it works

**Permissions come from the caller.** A reusable workflow cannot grant itself more access than the calling job gave it. If the pipeline authenticates to the cloud with OIDC, the caller needs `id-token: write`, and so does every job in the chain that asks for a token. Forget it in one place and the failure shows up deep inside the shared workflow, far from the line you need to change.

**Secrets do not flow by default.** `secrets: inherit` passes the caller's secrets down. It is convenient, and it also means any workflow you call can read all of them. For a pipeline owned by the same team that is a reasonable choice. For a shared repo other teams can edit, name the secrets explicitly.

**The `github` context is the caller's.** Inside the shared workflow, `github.repository` and `github.event.repository.name` describe the application repo that started the run, not the pipelines repo. That is what makes a default like this work:

```yaml
echo "IMAGE_REPO=${{ inputs.repository || github.event.repository.name }}" >> "$GITHUB_ENV"
```

With no `repository` input, each project's image lands in a repository named after the project. A caller that needs a different name passes one. Because the input is optional with a fallback, existing callers keep working unchanged when you add it, which is the safe way to extend a shared interface.

**Defaults and required inputs are a contract.** Adding a required input breaks every caller at once. Add optional inputs, keep old behaviour as the default, and only tighten later.

## Choosing the path: environment and type

The build workflow does the same work for every service. The branching happens after the build, when the right deploy job has to be chosen. A simple and readable way is one job per combination, each guarded by an `if`:

```yaml
  deploy_api_production:
    needs: build
    if: ${{ inputs.type == 'api' && inputs.environment == 'production' }}
    uses: acme/pipelines/.github/workflows/deploy.yml@main
    with:
      service: ${{ inputs.service }}
      environment: production
      RELEASE_TAG: ${{ inputs.RELEASE_TAG }}
```

Four jobs cover two app types across two environments. It is repetitive, and it is also easy to read in the run view, because a skipped job tells you exactly which branch was not taken. A matrix is shorter, but skipped matrix entries are harder to follow when something goes wrong.

## The cost of `@main`

Every caller above points at `@main` of the shared repo. That is simple, and it means a change merged there affects every project's next deploy at once, including the ones nobody is watching. Two safer options:

- Tag the pipelines repo (`v1`, `v1.2.0`) and have callers use `@v1`. A breaking change becomes `v2`, and callers move when they are ready.
- Keep `@main` for a small set of projects owned by one team, and rely on a short feedback loop.

Pinning to a full commit SHA is stricter still, and it is the usual advice for third-party actions. For your own shared repo a moving tag such as `@v1` is a practical middle ground.

## What to take from this

The benefit is real: one place to fix the pipeline, and application repos that only say what to deploy and where. The costs are an interface you now have to keep stable, permissions that must line up through every layer, and a blast radius that grows with every project that calls it. Version the shared repo from the start, and keep inputs optional.

Next in the series: [how the deploy step reaches a server through a bastion with temporary firewall rules](/blog/deploy-through-bastion-temporary-firewall-rules-github-actions).
