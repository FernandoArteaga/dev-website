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
  - file: src/components/PageHeader.astro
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

`global.css` defines every color token of the two themes in OKLCH. Both themes use a slate base and a green `primary`:

| Theme | Flag | `--color-base-100` | `--color-primary` |
|---|---|---|---|
| `light` | `default: true` | `oklch(99% 0.002 250)` | `oklch(55% 0.14 160)` |
| `dark` | `prefersdark: true` | `oklch(18% 0.015 255)` | `oklch(80% 0.16 160)` |

Both themes set `--depth: 0`, `--radius-box: 0.75rem`, and `--radius-field: 0.5rem`.

## UI conventions

- Cards use `card card-border bg-base-100` with `hover:border-primary/60`. Cards have no custom shadows.
- Monospace (`font-mono`) marks the site name, navigation, dates, tags, and the shell-style kicker above each page title.
- [PageHeader.astro](../../src/components/PageHeader.astro) renders the kicker, the title, and the description of the Blog and Projects pages.
- Secondary text uses `text-base-content/60` or `text-base-content/70`. Components do not use the Tailwind `dark:` variant.
- daisyUI gives `flex-grow: 1` to a `p` in `card-body`. Add `grow-0` to a card paragraph that must keep its height.
- A component that MDX posts embed, such as `ProjectCard`, has the `not-prose` class.

## Fonts

The site uses the Tailwind default system font stacks (`font-sans` and `font-mono`). It loads no web font.

## Theme toggle

[ThemeToggle.astro](../../src/components/ThemeToggle.astro) is a daisyUI `swap` with the `lightbulb-on` and `lightbulb-off` icons. Its client script does these steps:

1. Read `localStorage.theme`. If it is empty, use the system preference from `prefers-color-scheme`.
2. Set the `light` or `dark` class and the `data-theme` attribute on `<html>`.
3. Write the selection to `localStorage.theme`.

The script also supports the value `system`, but the checkbox only writes `light` or `dark`. `Nav.astro` shows the toggle at all breakpoints.

## Stops applying when

- The repository adds a `tailwind.config.*` file.
- `package.json` no longer lists `daisyui` or `tailwindcss` v4.
