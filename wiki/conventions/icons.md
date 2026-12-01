---
id: icons
title: Icon System
type: entity
lifecycle: current
description: "Local SVG icons served by astro-icon and the IconName type that lists them."
created: "2026-12-01"
updated: "2026-12-01"
tags: [icons, component]
depends_on: []
related: [resume, styling, site-architecture]
sources:
  - file: src/icons/
  - file: src/types/app.ts
  - file: src/components/Icon.astro
  - file: README.md
---
# Icon System

The `astro-icon` integration loads SVG files from [src/icons/](../../src/icons/). The file name without `.svg` is the icon name. The [README](../../README.md) states that the icons come from the Remix Icon set on Iconify. Company logos such as `telus`, `dimonoff`, and `unity` are also in this folder.

[src/components/Icon.astro](../../src/components/Icon.astro) wraps the `astro-icon` component. It sets width and height from `size` (default `32`) and adds `hover:text-primary`.

## Add an icon

1. Put the SVG file in `src/icons/<name>.svg`.
2. Add `'<name>'` to the `IconName` union in [src/types/app.ts](../../src/types/app.ts).

`Icon.astro` and the `Work.icon` field of [resume](../features/resume.md) use `IconName`. `pnpm check` reports a name that is not in the union.

## Stops applying when

- `src/types/app.ts` no longer defines `IconName`.
- `astro.config.mjs` no longer loads `astro-icon`.
