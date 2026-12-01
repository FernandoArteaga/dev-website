---
id: resume
title: Resume Data
type: entity
lifecycle: current
description: "resume.json in JSON Resume format: the single data source for the /resume and /projects pages."
created: "2026-12-01"
updated: "2026-12-01"
tags: [resume, content]
depends_on: [icons]
related: [site-architecture, blog]
sources:
  - file: resume.json
  - file: src/types/resume.ts
  - file: src/pages/resume.astro
  - file: src/pages/projects.astro
  - file: src/components/ResumeSection.astro
  - file: src/components/ProjectCard.astro
  - file: src/utils.ts
  - file: README.md
---
# Resume Data

[resume.json](../../resume.json) follows the JSON Resume schema. The [README](../../README.md) states this choice. Pages import it with the `$resume` alias and cast it to the `CV` type from [src/types/resume.ts](../../src/types/resume.ts).

Edit content in `resume.json`. Do not edit text in the pages.

## Consumers

[src/pages/resume.astro](../../src/pages/resume.astro) renders these keys in [ResumeSection.astro](../../src/components/ResumeSection.astro) blocks:

- `basics` (name, label, summary)
- `education`
- `skills`
- `work`
- `certificates` (the Certifications section renders only when the array is not empty)
- `languages`

It does not render `volunteer`, `awards`, `publications`, `interests`, or `references`.

[src/pages/projects.astro](../../src/pages/projects.astro) renders each item in `projects` with [ProjectCard.astro](../../src/components/ProjectCard.astro). `ProjectCard` does these steps:

- Link the name to `url` when `url` is not empty.
- Show a red badge when `status` is `archived`.
- Select a `github`, `gitlab`, or `bitbucket` icon from the `repository` URL.
- Show `highlights` as badges.

Blog posts can also import `ProjectCard`.

## Coupling to icons

The `Work.icon` field has the type `IconName`. Each `work` entry must name an icon that exists in `src/icons/`. See [icons](../conventions/icons.md).

## Related file

`resume.md` at the repository root is a separate document. No page imports it. It contains personal data.

## Stops applying when

- `src/pages/resume.astro` or `src/pages/projects.astro` stops importing `$resume`.
