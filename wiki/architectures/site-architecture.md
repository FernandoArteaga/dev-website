---
id: site-architecture
title: Site Architecture
type: concept
lifecycle: current
description: "Static Astro site: routes, layout shell, path aliases, head metadata, and build output."
created: "2026-12-01"
updated: "2026-12-01"
tags: [astro, architecture]
related: [repo-map, blog, resume, styling, icons, deploy-cloudflare-pages, local-development]
sources:
  - file: astro.config.mjs
  - file: tsconfig.json
  - file: src/pages/
  - file: src/layouts/Default.astro
  - file: src/components/BaseHead.astro
  - file: src/components/Nav.astro
  - file: src/components/Footer.astro
  - file: src/components/HeaderLink.astro
  - file: src/consts.ts
  - file: src/env.d.ts
---
# Site Architecture

The site is a static Astro 7 site. `astro build` writes all pages to `dist/`. The site has no server code and no client framework.

## Configuration

[astro.config.mjs](../../astro.config.mjs) sets `site: 'https://fernandoarteaga.dev'` and `compressHTML: true`. With `compressHTML: true`, Astro keeps one space between inline elements. It loads these integrations:

- `@astrojs/mdx` for the blog posts.
- `@astrojs/sitemap`. The sitemap index is at `/sitemap-index.xml`.
- `astro-icon`. See [icons](../conventions/icons.md).
- `@tailwindcss/vite` as a Vite plugin. See [styling](../conventions/styling.md).

## Path aliases

[tsconfig.json](../../tsconfig.json) extends `astro/tsconfigs/strict` and defines two aliases:

- `$/*` resolves to `src/*`.
- `$resume` resolves to `./resume.json`.

Use these aliases in `.astro`, `.ts`, and `.mdx` files.

## Routes

| Route | File | Data source |
|---|---|---|
| `/` | [src/pages/index.astro](../../src/pages/index.astro) | Static text |
| `/blog` | [src/pages/blog/index.astro](../../src/pages/blog/index.astro) | [blog](../features/blog.md) |
| `/blog/<slug>/` | [src/pages/blog/[...slug].astro](../../src/pages/blog/[...slug].astro) | [blog](../features/blog.md) |
| `/rss.xml` | [src/pages/rss.xml.js](../../src/pages/rss.xml.js) | [blog](../features/blog.md) |
| `/resume` | [src/pages/resume.astro](../../src/pages/resume.astro) | [resume](../features/resume.md) |
| `/projects` | [src/pages/projects.astro](../../src/pages/projects.astro) | [resume](../features/resume.md) |

## Layout shell

```mermaid
flowchart TD
  Page[src/pages/*] --> Default[layouts/Default.astro]
  Post[blog/[...slug].astro] --> BlogPost[layouts/BlogPost.astro] --> Default
  Default --> BaseHead[BaseHead.astro]
  Default --> Nav[Nav.astro]
  Default --> Footer[Footer.astro]
  BaseHead --> CSS[styles/global.css]
  Nav --> HeaderLink[HeaderLink.astro]
  Nav --> ThemeToggle[ThemeToggle.astro]
```

- [Default.astro](../../src/layouts/Default.astro) renders the `<html>` document. It always passes `SITE_TITLE` and `SITE_DESCRIPTION` from [src/consts.ts](../../src/consts.ts) to `BaseHead`. It does not read its own props.
- [BaseHead.astro](../../src/components/BaseHead.astro) imports `global.css` for all pages. It writes the canonical URL, the font preloads, and the Open Graph and Twitter tags. The default social image is `/website-card.jpg`.
- [Nav.astro](../../src/components/Nav.astro) lists the four top-level routes. [HeaderLink.astro](../../src/components/HeaderLink.astro) marks a link as active when the first path segment matches.
- [Footer.astro](../../src/components/Footer.astro) links to Astro, Cloudflare Pages, and the source repository.

## Static assets

`public/` holds the favicon, fonts, `website-card.jpg`, `resume-hero.jpeg`, and blog images. Astro copies it to `dist/` without change.

## Stops applying when

- `astro.config.mjs` sets `output` to `server` or adds an adapter.
- `src/layouts/Default.astro` is no longer the root layout of every page.
