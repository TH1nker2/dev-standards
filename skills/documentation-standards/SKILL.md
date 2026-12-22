---
name: documentation-standards
description: Write or review READMEs, Markdown paths, API and configuration docs, code comments, migration guides and changelogs for consistency with implementation.
---

# Documentation standards

## Follow the change

Trace affected behavior to its readers. Update only material made inaccurate by the change.

- Features and startup commands need current usage examples.
- API, event and error changes need contracts, sample calls and compatibility notes.
- Configuration and dependencies need defaults, required settings, placeholder secrets and minimum versions.
- Architecture, schema and upgrades need decision context, migration order, backfill and recovery.
- Releases need applicable changelog entries, release notes and upgrade guidance.

Add concise instructions only where existing docs cannot serve the need. Avoid duplicate checklists, unsolicited task reports and unrelated history.

## Preserve paths

Use lowercase `.md`, as in `README.md` and `SKILL.md`. Preserve the filename stem when changing only the extension. Respect tool-required paths, third-party and generated files, and exact external URL casing.

Limit renames to scope. Check collisions, untracked files and staging first. On case-insensitive systems use a free temporary name for a two-step rename. Never overwrite an existing destination.

`git mv` stages changes. Use it only when authorized and safe for the index. For worktree-only edits use filesystem operations. Compare actual spelling with the index and report unrecorded case changes. Leave global Git settings alone.

## Verify

Update local links, scripts and configuration together. Check each path component, relative base and anchor for case-sensitive CI. Verify examples against actual commands and behavior. Identify anything not run.

Explain decisions, units, constraints and compatibility workarounds in comments. Document public arguments, results, errors and side effects per project style. Remove stale commentary in scope. Avoid line-by-line narration, commented-out implementations and real user data.
