---
name: database-standards
description: Design or review schemas, SQL, ORM mappings, indexes, transactions, concurrent writes, migrations and data backfills.
---

# Database standards

## Model and query

- Follow table conventions and separate column words with underscores, e.g. `user_id`. Check models, serialization, SQL and reports. Prefer mapping a renamed Java property over renaming an existing column unnecessarily.
- Choose types, lengths, nullability, defaults and time zones by meaning. Distinguish missing, zero and empty. Specify currency, units, precision and rounding. Use exact decimals or integer minor units.
- Enforce invariants with primary keys, foreign keys, scoped unique constraints or equivalents. Handle concurrency and duplicate requests. A check followed by an insert cannot guarantee uniqueness. Define transaction boundaries and rollback or compensation for partial writes.
- Bind values, enforce tenant scope and use stable pagination. Batch reads to avoid N+1. Base indexes on query plans, data size and write cost. A scan may suit a small table.
- Verify round trips, conflicting writes, transaction failures and races in an isolated target engine. Memory substitutes cannot establish dialect, lock or index behavior.

## Evolve existing data

1. Inspect migration tooling, applied versions, old clients, nulls, duplicates and outliers. Add traceable migrations rather than editing applied history.
2. Estimate volume, lock duration, backup and recovery needs. For rolling upgrades expand first, migrate, then contract. Before enforcing a required field support compatible writes, backfill in batches and verify. Retire old columns only after all readers and writers migrate.
3. Rehearse clean setup, representative upgrades, replay protection and recovery in isolation. Track progress and verify row counts, relationships, totals and samples. Plan restoration or a forward fix for irreversible steps.
4. Deliver order, compatibility window, validation queries, stop conditions and recovery steps. Writing a migration grants no permission to run it on live data. On unexpected differences halt destructive steps and preserve evidence.
