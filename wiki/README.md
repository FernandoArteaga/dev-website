---
id: README
title: Wiki
type: concept
lifecycle: current
description: "Overview of the wiki structure, rules, and navigation."
---
# Wiki

This directory is the repository-local knowledge base.

The wiki is the working memory for repo analysis, architectural summaries, operating procedures, and durable answers that should survive beyond a single chat session. It is meant to be updated incrementally instead of regenerated from zero.

## Rules

### What the wiki stores — HARD RULE

**The wiki stores facts, technical decisions, project rules, findings, learnings and concepts
(architecture, technical, tradeoffs). It NEVER points to plans, specs or handoffs** (`.wiki-engine/handoff.md`,
issue threads used as a plan). Those are written for one task and are outdated the moment it merges.

The wiki explains **what** the code is and **why** it was built that way. The code says **how**. When a plan
or handoff holds something durable, write the fact or decision into the wiki page itself; never link to the plan.

### General

- Start from active context (`wiki-engine context --active`) before doing broad repo analysis.
- Check each page's `lifecycle` before relying on it; do not treat `planned`, `legacy`, or `superseded` pages as current fact.
- Keep files plain Markdown with stable filenames, unique `id` fields, and grep-friendly headings.
- Cite exact source files or directories in frontmatter `sources:` whenever documenting code.
- Append dated entries to [prologue/log.md](prologue/log.md) for ingest, query, and lint activity.

## Required Files

- [index.md](index.md) tracks the catalog.
- [prologue/log.md](prologue/log.md) tracks chronology.
- [prologue/schema.md](prologue/schema.md) defines the contract.
- [prologue/phases.md](prologue/phases.md) tracks rollout.
- [prologue/repo-map.md](prologue/repo-map.md) records the current repo model.
- [operations/](operations/ingest.md) holds repeatable workflows.

## Shell-First Navigation

```bash
wiki-engine context --active
wiki-engine graph
wiki-engine search <term>
wiki-engine relevant <query>
wiki-engine check
wiki-engine lint
```

## Update Loop

1. Read [index.md](index.md) or run `wiki-engine context --active`.
2. Read the last few entries in [prologue/log.md](prologue/log.md).
3. Read the relevant page under [operations/](operations/ingest.md).
4. Read only the topic pages needed for the task.
5. Read source files when the wiki lacks detail or needs verification.
6. Write durable findings back into the wiki, then run `wiki-engine lint` and `wiki-engine check`.

## Project Conventions

Source of truth for agent rules is [CLAUDE.md](../CLAUDE.md) (always loaded). Summary:

- Edit site content at its data source: blog posts in `src/content/blog/` ([features/blog.md](features/blog.md)), resume and projects in `resume.json` ([features/resume.md](features/resume.md)).
- A new icon also needs an entry in the `IconName` union — see [conventions/icons.md](conventions/icons.md).
- Comments state facts about the code, never the decision that produced it; one or two lines max, longer explanations go in a wiki page with a one-line pointer.
- Verify with `pnpm check` and `pnpm build`; never commit without explicit authorization. A push to `main` deploys to production.

## AI Agent Guidance

- Read the relevant pages in [index.md](index.md) before proposing an implementation — they record decisions already made.
- Describe behaviour over API names; keep technical detail that saves rediscovery.
- When adding a topic page, place it in a category directory (`architectures/`, `conventions/`, `features/`, `decisions/`, `runbooks/`), give it front matter, and add it to [index.md](index.md).
- Source comments that point at the wiki use repo-root paths, e.g. `see wiki/conventions/icons.md`.
