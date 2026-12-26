# ADR 001 — Shared PostgreSQL database per environment

**Status** — Accepted architecture. The initial table inventory remains a proposal.

## Context

Customer, merchant, and administrator APIs and background workers share business data. A checkout can change order records, status history, and the outbox together. Customers have one profile across merchants, while staff access is scoped to their assigned merchants and branches.

## Decision

Use one PostgreSQL database per environment, shared by all hosts in that environment. The connection string key is `OrderMe`. The databases are `OrderMeSIT`, `OrderMeDEMO`, and `OrderMe` for SIT, DEMO, and Production respectively.

Use `sys` for identity and operations, `mst` for master data, and `txn` for transactions. Use EF Core with Npgsql and a separate context, migration set, and history table per schema.

Represent relationships with scalar IDs. Enforce ownership and reference validity in application code. Keep primary keys, unique indexes, and row-level checks in PostgreSQL. The initial design uses zero foreign keys, including within a schema.

## Consequences

- A shared database supports transactional writes across schemas. The [checkout transaction decision](003-checkout-transaction.md) specifies how the `txn` and `sys` contexts share one connection and transaction.
- Schema boundaries organize data. Each access path must still check the caller's permissions and resource ownership.
- With application-managed references, imports, administrative changes, and normal writes must follow the same integrity rules. Test concurrent writes and check for orphan records and ownership mismatches.
- Review generated SQL before applying migrations. Verify the database target and test the migration sequence on a disposable database first.

The [database design](../architecture/database/database-design.md) defines the proposed tables and integrity checks. The [SIT migration plan](../architecture/database/orderme-sit-migration-plan.md) defines the sequence and verification steps. The [decision register](../product/business-requirements.md#open-business-decisions) tracks product choices that may change the schema.
