# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Role

You are working on **fernandoarteaga.dev**, a personal website (blog, resume, projects) built as a static
Astro 7 site with Tailwind CSS v4 + daisyUI v5 and an MDX blog, hosted on Cloudflare Pages.

## Workflow

Before starting any task:

1. Read the wiki docs relevant to your task
2. Verify changes with `pnpm check` and `pnpm build`

**Never commit without explicit user authorization.**

### Never commit or push to `main` — HARD RULE

Nothing reaches `main` except through a merged PR. Every push to `main` deploys to production
(Cloudflare Pages).

- Never commit on `main`, and never push to `origin/main`.
- Create branches without tracking main: `git switch --no-track -c <branch> origin/main`. Plain
  `git switch -c <branch> origin/main` sets the upstream to `origin/main`, so a later `git push` lands on `main`.
- After creating a branch, check `git rev-parse --abbrev-ref @{u}`: it must fail (no upstream) or name
  `origin/<branch>`, never `origin/main`.
- Publish a branch only with `git push -u origin <branch>`, and only with the user's authorization.

## Comments — HARD RULE

**A comment states facts about the code. It never narrates the decision that produced the code.**

Write for someone opening the file cold in a year, who has no idea any alternative was ever considered. Not for a reviewer, and never to defend a choice just questioned in conversation.

**Allowed** — any of these, stated flatly:

- What the code does, when the code itself does not make it obvious.
- An invariant, precondition or ordering constraint.
- A consequence that an innocent edit would break.
- A pointer to where the rest lives (`see wiki/conventions/icons.md`).

**Banned:**

- Justifying a choice against the alternative you rejected.
- Editorial and advocacy — _"worth keeping"_, _"deliberately"_, _"is the whole contract"_, _"Harmless:"_.
- Rhetorical contrast as explanation — _"X, not Y"_, _"the opposite case"_, em-dash asides that argue rather than inform.
- Restating the code.
- Any comment whose purpose is to pre-empt a reviewer's objection.

**The test, applied to every comment before committing it:** does this sentence still make sense to a reader who never saw the option that was rejected? If it only reads as a reply to a critique, delete it. If it restates the line below it, delete it.

**Length:** one line, two at most. A comment that needs a paragraph is a wiki page — put it in `wiki/` and leave a one-line pointer.

## Commands

```bash
pnpm dev          # Dev server on port 4321
pnpm build        # Static build to dist/
pnpm check        # Type-check (astro check: .ts, .astro, content schema)
pnpm preview      # Serve the built dist/
```

No test suite and no linter: `pnpm check` plus `pnpm build` is the verification.

**Runtime:** Node >= 24 (`.node-version`, via nvm). **Package manager:** pnpm >= 10 only — npm is blocked by `engines` config.

## Architecture

- **Path aliases** (`tsconfig.json`): `$/*` → `src/*`, `$resume` → `./resume.json`. Use these
  in imports, including inside MDX posts.
- **`resume.json` is the data source** for both `/resume` and `/projects` pages
  (JSON Resume schema, typed as `CV` in `src/types/resume.ts`). Edit content there, not in the
  pages. `resume.md` at the root is a standalone document, not used by the site.
- **Blog**: content collection in `src/content/blog/*.mdx`, schema and `glob()` loader in `src/content.config.ts`.
  Post assets live in `public/blog/<slug>/` and are referenced by absolute path
  (`/blog/<slug>/cover.png`), inline images via the `BlogImg` component.
- **Icons**: custom SVGs in `src/icons/` served by `astro-icon`. Adding one requires also adding
  its name to the `IconName` union in `src/types/app.ts`.
- **Styling**: Tailwind v4 is configured in CSS, not a JS config — plugins and the light/dark
  daisyUI themes are declared in `src/styles/global.css`.

---

## Decision Log

The project wiki lives in [wiki/](wiki/index.md). Read the pages relevant to your task before proposing any
implementation — they capture choices already made and patterns already validated.

Start at [wiki/index.md](wiki/index.md) (catalog of every page). Maintain it with the `/wiki-ingest`,
`/wiki-query`, `/wiki-save`, `/wiki-plan` and `/wiki-seed` commands; `wiki-engine lint --fix` repairs structure.
