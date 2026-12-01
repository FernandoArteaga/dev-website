---
id: log
title: Wiki Log
lifecycle: current
description: "Append-only timeline of wiki maintenance activity."
---
# Wiki Log

Append-only timeline of wiki maintenance activity.

## [2026-12-01] ingest | Rename the Kind post

- Renamed the kind post to kind-kubernetes-docker. Added public/_redirects. Updated blog.md.

## [2026-12-01] ingest | Polish the UI and the theme colors

- Replaced the theme colors with a slate base and a green primary. Removed the Atkinson web font.
- Added the UI conventions section to styling.md.

## [2026-12-01] ingest | Upgrade to Astro 7 and Content Layer API

- Moved the blog schema to src/content.config.ts with the glob() loader. Updated blog.md.
- Set the site version to Astro 7 in site-architecture.md.
- Removed the legacy collection API open question from repo-map.md.

## [2026-12-01] update | Align wiki layout with the standard repo layout

- Moved entities/icon-system.md to conventions/icons.md and architectures/styling-and-theme.md to conventions/styling.md.
- Moved entities/blog-collection.md to features/blog.md and entities/resume-data.md to features/resume.md.
- Kept runbooks/ as a local category.
- Added the wiki content rule, project conventions, and agent guidance to README.md. Added phase 3 to phases.md.

## [2026-12-01] lint | Remove example template pages

- Deleted decisions/example-decision.md and architectures/example-architecture.md.
- Removed their entries from index.md.

## [2026-12-01] seed | Initial wiki seed from repository

- Wrote 8 pages: site-architecture, styling-and-theme, github-automation, blog-collection, resume-data, icon-system, local-development, deploy-cloudflare-pages.
- Filled repo-map.md and recorded 11 open questions. Set phase 1 to completed.
- Overlaps: none. The example pages stay unchanged.
