---
name: workflow-standards
description: Plan and deliver software changes, assess scope, take over a project or review completed work against acceptance criteria.
---

# Development workflow

## Define the task

- Distinguish advice, read-only review and implementation. For read-only work avoid writes, staging, branch switches and commands that update caches or snapshots. A draft or recommendation authorizes no action.
- Follow applicable instructions, user constraints, project rules and public contracts. Flag conflicts and preserve compatibility. Resolve questions from evidence first. Ask about material ambiguity affecting scope, data or compatibility.
- Define observable success, failure and boundary cases. For complex changes outline impact, steps and verification before editing.

## Establish the baseline

Inspect relevant project instructions, callers, tests, manifests, tool versions and CI. Use supplied evidence for self-contained requests. For a new project identify the smallest runnable outcome.

In Git, distinguish branch, staged, unstaged and untracked work with `git --no-optional-locks status -sb -uall`, `git diff --cached` and `git diff`. Include new files even before the first commit. Preserve user work. Record baseline failures where possible.

## Implement and verify

1. Trace affected data and interfaces. Reuse existing capabilities. Limit edits to the requested behavior and necessary tests and docs. Avoid unrelated formatting, refactors or upgrades.
2. Check each acceptance criterion. Never substitute placeholders or hardcoded examples for working behavior.
3. Run focused checks first. Scale regression tests, lint, type checks and builds to risk. Exercise startup and critical paths when feasible. For docs alone check paths, links and examples.
4. Recheck the final diff and new files for omissions, secrets and debug residue. Fix introduced failures and rerun affected checks.

Act only within authorization for commits, pushes, PRs, merges, tags and releases. Confirm approval for the specific target before deployments, costs or live data changes. Verify uncertain outcomes before retrying.

## Report

Report changes, commands, passes, failures, skips and unverified risks. Distinguish static evidence from execution. For reviews rank defects before style, with locations, triggers, impact, evidence and verifiable fixes. Separate hypotheses from findings. Even a clean review should state coverage gaps.
