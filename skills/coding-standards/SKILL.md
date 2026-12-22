---
name: coding-standards
description: Implement, refactor or review application code for naming, design, compatibility, error handling, logging, resource use and dependency changes.
---

# Coding standards

## Design

- Check nearby code and callers. Follow project and language idioms. Use lower camel case for Java variables, methods and ordinary fields, e.g. `userId` and `findUserById`. Verify ORM mappings to `user_id` and preserve serialized names or plan migration.
- Prefer the simplest current solution (KISS, YAGNI). Reuse existing tools. Extract shared rules only when they change for the same reason (DRY). Pricing and display precision can diverge.
- Apply SOLID through cohesive responsibilities. Separate decisions from I/O. Use small interfaces at real substitution boundaries. Avoid speculative layers, factories and options.
- Reduce nesting. Name constants and units. Check nulls, overflow, rounding, time zones and boundary conditions. Preserve public results, errors and side effects.
- Remove unused code and debugging introduced by the change. Regenerate derived files from their source using project tools and inspect the diff.

## Failure paths

Distinguish invalid input, business rejection, dependency failure and defects. Catch specific errors where recovery, compensation or translation is possible. Keep causes and context. Propagate cancellation. Never swallow failures or invent defaults to hide missing data.

Release locks, streams, connections and tasks on every exit. Bound external calls. Retry transient failures only with idempotency or deduplication, backoff and an overall deadline. Check uncertain writes before repeating them.

Use existing logging with DEBUG for diagnostics, INFO for key events, WARN for recoverable issues and ERROR for failed operations. Log correlation ID, stage and outcome once. Omit secrets, personal data and full payloads. Return stable codes and actionable errors. Verify resource cleanup, retries and caller-visible behavior.

## Dependencies

Compare built-ins and existing libraries first. Check provenance, maintenance, runtime compatibility, licenses, risks and transitive costs. Flag unknowns. Respect package manager and version policy. Separate development and runtime dependencies. Generate lockfiles with the existing tool. Avoid unrelated upgrades.

Review breaking changes. Verify a locked install, build and affected call paths where allowed. Report blockers without disabling checks.
