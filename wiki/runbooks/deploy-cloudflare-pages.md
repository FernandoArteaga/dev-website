---
id: deploy-cloudflare-pages
title: Deploy to Cloudflare Pages
type: runbook
lifecycle: current
description: "Deploy the site: a push to main triggers a Cloudflare Pages build and release."
created: "2026-12-01"
updated: "2026-12-01"
tags: [runbook, deploy, cloudflare]
related: [local-development, github-automation, site-architecture]
sources:
  - file: README.md
  - file: astro.config.mjs
---
# Deploy to Cloudflare Pages

The [README](../../README.md) states that Cloudflare Pages hosts the site and deploys each new commit on `main`. The Cloudflare project settings are not in this repository. No GitHub workflow does the deploy. See [github-automation](../architectures/github-automation.md).

## Steps

1. Run the checks from [local-development](local-development.md).
   **Verify:** `pnpm check && pnpm build` exits with code 0.
2. Merge or push the change to `main`.
   **Verify:** `git log origin/main -1 --format=%H` shows the commit.
3. Wait for the Cloudflare Pages build to complete.
   **Verify:** `curl -sfI https://fernandoarteaga.dev/ | head -1` shows status `200`.
4. Check a changed page on the live site.
   **Verify:** `curl -sf https://fernandoarteaga.dev/rss.xml | grep -c '<item>'` gives the number of blog posts.

## Verification

`curl -sfI https://fernandoarteaga.dev/sitemap-index.xml` shows status `200`.
