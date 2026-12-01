---
id: styling
title: Styling and Theme
type: concept
lifecycle: current
description: "Tailwind CSS v4 and daisyUI v5 configured in CSS, light and dark themes, and the theme toggle."
created: "2026-12-01"
updated: "2026-12-01"
tags: [styling, tailwind, daisyui]
related: [site-architecture, icons]
sources:
  - file: src/styles/global.css
  - file: src/components/ThemeToggle.astro
  - file: postcss.config.cjs
  - file: astro.config.mjs
  - file: public/fonts/
---
# Styling and Theme

## Tailwind CSS v4

Tailwind v4 runs through the `@tailwindcss/vite` plugin in [astro.config.mjs](../../astro.config.mjs). The repository has no `tailwind.config.*` file. [src/styles/global.css](../../src/styles/global.css) holds all configuration:

- `@import "tailwindcss"`.
- `@plugin '@tailwindcss/typography'`. Blog post bodies use the `prose` class.
- `@theme` adds the breakpoint `--breakpoint-xs: 32rem`.
- `@plugin "daisyui"` and two `@plugin "daisyui/theme"` blocks.

[BaseHead.astro](../../src/components/BaseHead.astro) imports `global.css`. Thus every page gets the styles.

[postcss.config.cjs](../../postcss.config.cjs) has no plugins.

## daisyUI themes

`global.css` defines two themes:

| Theme | Flag | `--color-primary` |
|---|---|---|
| `light` | `default: true` | `#e0ce58` |
| `dark` | `prefersdark: true` | `#e0ce58` |

Components use daisyUI classes such as `card`, `badge`, `hero`, `swap`, `tooltip`, `breadcrumbs`, and `divider`.

## Fonts

`global.css` declares the `Atkinson` font from `public/fonts/atkinson-regular.woff` and `public/fonts/atkinson-bold.woff`. `BaseHead.astro` preloads both files. A code comment in `global.css` states that the base CSS comes from the Bear Blog default CSS (MIT license).

## Theme toggle

[ThemeToggle.astro](../../src/components/ThemeToggle.astro) is a daisyUI `swap` with the `lightbulb-on` and `lightbulb-off` icons. Its client script does these steps:

1. Read `localStorage.theme`. If it is empty, use the system preference from `prefers-color-scheme`.
2. Set the `light` or `dark` class and the `data-theme` attribute on `<html>`.
3. Write the selection to `localStorage.theme`.

The script also supports the value `system`, but the checkbox only writes `light` or `dark`. `Nav.astro` shows the toggle only at the `sm` breakpoint and above.

## Stops applying when

- The repository adds a `tailwind.config.*` file.
- `package.json` no longer lists `daisyui` or `tailwindcss` v4.
