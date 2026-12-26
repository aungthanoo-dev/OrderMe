# OrderMeSIT initial migration plan

The [local PostgreSQL setup](../../../infrastructure/postgres/README.md) targets `OrderMeSIT` on PostgreSQL 18. The initial read-only inspection through `orderme-local` found PostgreSQL 18.7 with only the `public` user schema and no tables or views. Verify the current target and schema inventory before generating migrations. The [database design](database-design.md) proposes 29 application tables across `mst`, `txn`, and `sys`. Confirm the [schema decisions](database-design.md#decisions-before-migrations) and revise the inventory if those decisions change the design.

## Migration sequence

Use EF Core 11 code-first migrations with Npgsql. The repository currently has no backend projects, so the first implementation step is to create a migrations project and a design-time context factory. Use one context and migration history per schema. Keep the connection string outside source control and check the actual database name before applying migrations.

| Order | Schema | Application tables | Initial migration |
|---|---|---:|---|
| 1 | `sys` | 8 | Users, identities, roles, scoped assignments, outbox, inbox, job runs, and audit events |
| 2 | `mst` | 13 | Business categories, merchants, branches, merchant QR codes, platform-wide customers, and catalog data |
| 3 | `txn` | 8 | Orders, items, modifiers, status history, pickup credentials, catalog imports and files, and merchant verification reviews |

Each context uses its own schema and a lowercase `ef_migrations_history` table. The current design yields 29 application tables plus three migration history tables. Apply each migration in a transaction. If a later migration fails, correct it and resume from the last successful migration.

## Keys, constraints, and indexes

- Use scalar IDs for all relationships. Avoid EF Core navigation mappings that generate foreign keys, including within a schema. Review the generated SQL for both `foreign key` and `references`. The expected foreign key count is zero.
- Use generated bigint identity keys for single-ID tables and the documented composite primary keys for `mst.branch_product_variants`, `mst.product_modifier_groups`, and `sys.inbox_messages`.
- Preserve unique indexes for merchant-scoped checkout keys, one customer profile per user, merchant and pickup QR lookup keys, and one role assignment per user, role, and scope. Require a unique `(merchant_id, order_number)` across branches. Require `mst.merchant_qr_codes.branch_id`, `mst.branches.pickup_location`, and `mst.branches.accepts_orders`. Use separate partial unique indexes for platform, merchant, and branch assignments.
- Keep required columns, UTC timestamps, and row-level checks for positive quantities, modifier limits, role scope, and valid monetary totals. Constrain order statuses to the seven values in the [order lifecycle](../../product/business-requirements.md#order-lifecycle).
- Implement the [starting indexes](database-design.md#starting-indexes-and-growth-plan) for order history, item detail, status events, pickup, imports, and messaging. Reuse existing primary and unique indexes where they cover the same lookup. Add the active-order queue index for `submitted`, `preparing`, and `ready` orders.

## Application validation

Implement the [checkout transaction decision](../../adr/003-checkout-transaction.md) with separate `txn` and `sys` contexts sharing one writer connection and transaction. Verify the [cross-schema rollback check](../../standards/acceptance-checks.md#integration-checks-for-shared-data) on a disposable PostgreSQL database before SIT.

The checkout service resolves the platform-wide customer from the authenticated account and validates merchant ownership of the branch, products, and modifiers. Require a non-null `txn.orders.customer_id` resolved from that account. Save the order, items, modifiers, initial status event, and any outbox message together. Keep referenced IDs stable and deactivate retired master records. Apply the same ownership checks to imports and administrative writes. Require merchant owner approval and validate catalog revisions before publishing a draft. Commit inbox deduplication and consumer changes together before acknowledging SQS messages.

## Acceptance checks

1. Confirm `OrderMeSIT` is the target and compare the generated table and column list with the design. Review the SQL before applying it. Check the applicable [open business decisions](../../product/business-requirements.md#open-business-decisions) against the generated constraints and indexes.
2. Apply the migrations to a disposable test database first. Verify the exact table inventory, primary keys, unique indexes, row checks, and zero foreign keys. Repeat the migration run and verify that it applies no additional changes.
3. Run integration tests for merchant and branch isolation, registered customer access across merchants, invalid branch and catalog IDs, rejection of unauthenticated checkout and order access, invalid status transitions, concurrent pickup scans, stale catalog imports, and duplicate event deliveries. Verify that an authorized retry returns the original order and that a changed request or unauthorized retry fails. Test rollback of the order, related records, and outbox message. Verify branch QR routing, intake pauses, merchant-wide order number uniqueness, role boundaries, and pickup expiry and reissue.
4. Apply the reviewed migrations to SIT and repeat the schema checks. Use representative test data to measure checkout latency and inspect query plans for branch and customer history. Check for orphan records and mismatched merchant ownership after the tests.
