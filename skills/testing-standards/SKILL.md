---
name: testing-standards
description: Design, write, run or review unit, integration and end-to-end tests, reproduce defects, assess regression coverage and diagnose flaky tests.
---

# Testing standards

## Choose the smallest credible test

Derive outcomes from requirements and public contracts. Check current tests and commands. Cover success, boundaries, failures and state transitions in proportion to risk.

- Unit test isolated decisions. For free shipping from 10000 cents, charge at 9999 and waive at 10000 and 10001. Confirm how discounts affect the threshold.
- For a bug, reproduce with a minimal regression test. Verify failure for the intended reason before the fix and success after. Setup errors prove nothing.
- Before refactoring run relevant tests and characterize uncovered behavior. Repeat the same tests afterward.
- Use isolated integration tests for real storage constraints, mappings, protocol contracts, recovery and component interactions. Check both sides of external contracts.
- Keep a few critical end-to-end flows including failure recovery. Test combinations at cheaper layers.

## Make failures diagnostic

Follow project conventions. Name the condition and expected result. Arrange, act and assert one behavior per test. Parameterize equivalent cases with identifiable inputs.

Compute expectations independently. Assert precise results, state, errors or effects. Multiple related assertions are fine. Check interaction order or counts only if contractual, such as preventing double charges.

Prefer fast deterministic real components, then fakes or stubs. Mock difficult paths like timeouts. Exercise the system beyond mock responses. Use small fixtures, local helpers and reliable cleanup. Avoid shared mutable state and order dependence. Control time, zones and randomness. Await completion with a timeout instead of sleeping.

Respect existing coverage gates. Ask whether reversing a condition or omitting an effect would fail a test. Avoid assertions tied to internals or added solely for coverage.

## Verify

Confirm discovery, execution, filters, skips and caching. Zero tests is not a pass. Run focused tests then relevant suites, static checks and builds. Preserve the first useful error. Separate regressions, verified baseline failures and unknowns without overwriting user work.

Investigate timing, isolation and concurrency. Never skip failures, blindly refresh snapshots or rerun until green. Justify changed expectations from the contract. Report commands, results, skips and gaps. In read-only reviews specify missing scenarios, consequences and assertions.
