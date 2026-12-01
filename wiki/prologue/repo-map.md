---
id: repo-map
title: Repo Map
type: concept
lifecycle: current
description: "Overview of the repository architecture, high-signal areas, and build instructions."
sources:
  - file: README.md
  - file: package.json
  - file: astro.config.mjs
  - file: .wikirc
---
# Repo Map

## Purpose

This repository is the source of the personal website fernandoarteaga.dev. It holds a blog, a resume, and a project list. It is a static Astro site that Cloudflare Pages hosts. See [README.md](../../README.md).

## High-Signal Areas

- [astro.config.mjs](../../astro.config.mjs): site URL and integrations. See [site-architecture](../architectures/site-architecture.md).
- [tsconfig.json](../../tsconfig.json): strict TypeScript and the `$/` and `$resume` aliases.
- [src/pages/](../../src/pages/): routes. See [site-architecture](../architectures/site-architecture.md).
- [src/layouts/](../../src/layouts/): `Default.astro` shell and `BlogPost.astro`.
- [src/content/](../../src/content/): blog collection and schema. See [blog](../features/blog.md).
- [resume.json](../../resume.json): data for `/resume` and `/projects`. See [resume](../features/resume.md).
- [src/icons/](../../src/icons/) and [src/types/app.ts](../../src/types/app.ts): icons. See [icons](../conventions/icons.md).
- [src/styles/global.css](../../src/styles/global.css): Tailwind and daisyUI configuration. See [styling](../conventions/styling.md).
- [.github/](../../.github/): PR labeler. See [github-automation](../architectures/github-automation.md).
- [public/](../../public/): static files copied to the build output.

## Generated Artifacts

- `dist/`: output of `astro build`. Git ignores it.
- `.astro/`: generated types for content collections. Git ignores it. `src/env.d.ts` refers to `.astro/types.d.ts`.
- `node_modules/`: dependencies. Git ignores it.

## Build and Run Path

See [local-development](../runbooks/local-development.md) and [deploy-cloudflare-pages](../runbooks/deploy-cloudflare-pages.md).

```bash
pnpm install
pnpm dev       # dev server
pnpm check     # astro check
pnpm build     # static build to dist/
pnpm preview   # serve dist/
```

## Ignored Paths (from .wikirc)

- `wiki/`
- `bin/`
- `.wiki-engine/`
- `*.log`
- `*.tmp`

## Open questions

- `Default.astro` ignores the `title` and `description` props that `BlogPost.astro` passes, so each blog post has the site title and description in `<title>` and in the Open Graph tags. Evidence: [src/layouts/Default.astro](../../src/layouts/Default.astro).
- The labeler rules use `src/content/blob/` instead of `src/content/blog/`, so the `blog` label never applies. Evidence: [.github/labels.yaml](../../.github/labels.yaml).
- The `setup-runtime` action has no consumer and pins Node 20 and pnpm 8, but `package.json` requires Node 24 and pnpm 10. Evidence: [.github/actions/setup-runtime/action.yaml](../../.github/actions/setup-runtime/action.yaml).
- No GitHub workflow runs `pnpm check` or `pnpm build`, and the Cloudflare Pages build settings are not in the repository. Evidence: [.github/workflows/labeler.yaml](../../.github/workflows/labeler.yaml).
- The blog list computes the `new` and `updated` badges at build time, so a badge stays until the next build. Evidence: [src/pages/blog/index.astro](../../src/pages/blog/index.astro).
- The resume page does not render the `volunteer`, `awards`, `publications`, `interests`, and `references` keys of `resume.json`. Evidence: [src/pages/resume.astro](../../src/pages/resume.astro).
- `resume.md` has no consumer in the site and contains personal contact data. Evidence: [resume.md](../../resume.md).
- `BaseHead.astro` declares the favicon as `image/svg+xml`, but the file is a PNG. Evidence: [src/components/BaseHead.astro](../../src/components/BaseHead.astro).
- `HeaderLink.astro` has the class `inline-block,` with a comma, so `inline-block` does not apply. Evidence: [src/components/HeaderLink.astro](../../src/components/HeaderLink.astro).
- `postcss.config.cjs` has no plugins and no code uses the `autoprefixer` dependency. Evidence: [postcss.config.cjs](../../postcss.config.cjs).
- The blog collection uses the legacy `type: 'content'` API of Astro 5. Evidence: [src/content/config.ts](../../src/content/config.ts).

## Related

- [schema.md](schema.md) — the contract this page must satisfy.
- [operations/ingest.md](../operations/ingest.md) — how this page gets updated.
- [README.md](../README.md) — wiki rules and navigation.
