---
id: blog
title: Blog Content Collection
type: entity
lifecycle: current
description: "The blog content collection: MDX posts, frontmatter schema, list page, post page, RSS feed, and post assets."
created: "2026-12-01"
updated: "2026-12-01"
tags: [blog, content, astro]
depends_on: []
related: [site-architecture, resume]
sources:
  - file: src/content.config.ts
  - file: src/content/blog/
  - file: src/pages/blog/index.astro
  - file: src/pages/blog/[...slug].astro
  - file: src/layouts/BlogPost.astro
  - file: src/pages/rss.xml.js
  - file: src/components/BlogImg.astro
  - file: src/components/BlogBreadcrumb.astro
  - file: src/components/FormattedDate.astro
  - file: public/blog/
  - file: public/_redirects
---
# Blog Content Collection

## Schema

[src/content.config.ts](../../src/content.config.ts) defines the `blog` collection with the Content Layer API. The `glob()` loader reads `**/[^_]*.{md,mdx}` from `src/content/blog/`. `z` comes from `astro/zod` (Zod 4). The pages use `post.id` as the slug and `render(post)` from `astro:content`.

| Field | Type | Required |
|---|---|---|
| `title` | string | yes |
| `description` | string | yes |
| `pubDate` | date (coerced from string) | yes |
| `updatedDate` | date (coerced) | no |
| `heroImage` | string path | no |
| `topics` | string array | yes |

## Posts

Posts are `.mdx` files in [src/content/blog/](../../src/content/blog/). The file name is the slug. A post can import components with the `$/` alias, for example `ProjectCard` or `BlogImg`.

Put post images in `public/blog/<slug>/`. Refer to them with an absolute path, for example `heroImage: '/blog/<slug>/cover.png'`. Use [BlogImg.astro](../../src/components/BlogImg.astro) to center an inline image.

When you rename a post, add a `301` line from the old URL to the new URL in [public/_redirects](../../public/_redirects). Cloudflare Pages reads this file.

## Consumers

- [src/pages/blog/index.astro](../../src/pages/blog/index.astro) lists all posts as cards. It sorts by `updatedDate`, or by `pubDate` when `updatedDate` is empty, newest first. It shows a `new` or `updated` badge when the date is less than 30 days before the build time.
- [src/pages/blog/[...slug].astro](../../src/pages/blog/[...slug].astro) generates one static page for each post. It renders the post in [BlogPost.astro](../../src/layouts/BlogPost.astro).
- `BlogPost.astro` shows [BlogBreadcrumb.astro](../../src/components/BlogBreadcrumb.astro), the hero image, the title, the dates with [FormattedDate.astro](../../src/components/FormattedDate.astro), and the body in a `prose` block.
- [src/pages/rss.xml.js](../../src/pages/rss.xml.js) builds `/rss.xml` with `@astrojs/rss`. Each item spreads `post.data` and links to `/blog/<slug>/`.

`BlogPost.astro` passes `title` and `description` to `Default.astro`, but `Default.astro` ignores them. See [site-architecture](../architectures/site-architecture.md).

## Stops applying when

- The collection stops using the `glob()` loader, or `post.id` stops matching the file name.
- The `blog` collection is removed or renamed.
