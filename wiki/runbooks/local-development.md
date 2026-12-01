---
id: local-development
title: Local Development
type: runbook
lifecycle: current
description: "Install dependencies, run the dev server, type-check, build, and preview the site."
created: "2026-12-01"
updated: "2026-12-01"
tags: [runbook, development]
related: [site-architecture, deploy-cloudflare-pages, github-automation]
sources:
  - file: package.json
  - file: .node-version
  - file: README.md
---
# Local Development

The repository has no test suite and no linter. Use `pnpm check` and `pnpm build` to verify a change.

## Steps

1. Select Node 24. [.node-version](../../.node-version) gives the exact version. [package.json](../../package.json) requires Node `>= 24` and pnpm `>= 10`. It blocks npm.
   **Verify:** `node --version` shows `v24`.
2. Install the dependencies.
   `pnpm install`
   **Verify:** `pnpm list astro` shows `astro` 5.
3. Start the dev server.
   `pnpm dev`
   **Verify:** `curl -sf http://localhost:4321/ >/dev/null && echo ok` prints `ok`.
4. Type-check the project. `astro check` checks `.ts` and `.astro` files and the content schema.
   `pnpm check`
   **Verify:** the command exits with code 0 and reports 0 errors.
5. Build the static site.
   `pnpm build`
   **Verify:** `ls dist/index.html dist/rss.xml dist/sitemap-index.xml` lists the three files.
6. Preview the build.
   `pnpm preview`
   **Verify:** `curl -sf http://localhost:4321/blog/ >/dev/null && echo ok` prints `ok`.

## Verification

`pnpm check && pnpm build` exits with code 0.
