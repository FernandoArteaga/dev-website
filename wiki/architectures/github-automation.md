---
id: github-automation
title: GitHub Automation
type: concept
lifecycle: current
description: "GitHub workflows, PR labeler rules, the unused setup-runtime action, and code owners."
created: "2026-12-01"
updated: "2026-12-01"
tags: [ci, github]
related: [deploy-cloudflare-pages, local-development, repo-map]
sources:
  - file: .github/workflows/labeler.yaml
  - file: .github/labels.yaml
  - file: .github/actions/setup-runtime/
  - file: CODEOWNERS
---
# GitHub Automation

The repository has one workflow. No workflow builds, checks, or deploys the site. Cloudflare Pages does the build. See [deploy-cloudflare-pages](../runbooks/deploy-cloudflare-pages.md).

## PR labeler

[.github/workflows/labeler.yaml](../../.github/workflows/labeler.yaml) runs `actions/labeler@v5` on each `pull_request`. It uses `sync-labels: true` and reads [.github/labels.yaml](../../.github/labels.yaml):

| Label | Files |
|---|---|
| `configurations` | `astro.config.mjs`, `package.json`, `tsconfig.json` |
| `documentation` | `**/*.md` |
| `source` | `public/**`, `src/**` |
| `blog` | `src/content/blob/**` |
| `devops` | `.github/**` |

The `blog` rule and the exclusions use the path `src/content/blob/`. The blog posts are in `src/content/blog/`. See the open questions in [repo-map](../prologue/repo-map.md).

## setup-runtime action

[.github/actions/setup-runtime/](../../.github/actions/setup-runtime/) is a composite action. It installs pnpm 8 and Node 20 with the pnpm cache. No workflow uses it. `package.json` requires Node 24 or higher and pnpm 10 or higher.

## Code owners

[CODEOWNERS](../../CODEOWNERS) assigns all files to one owner.

## Stops applying when

- A new file appears in `.github/workflows/`.
