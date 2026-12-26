# ADR 003 — One PostgreSQL transaction for checkout

**Status** — Accepted.

## Context

Checkout writes the order to `txn` and, when an event is required, an outbox message to `sys`. A failed checkout must leave neither record behind. The [shared database decision](001-shared-postgresql.md) gives each schema its own EF Core context and migration history.

## Decision

Use a checkout coordinator in infrastructure to own one writer connection and one local PostgreSQL transaction per attempt. The application calls the coordinator through a checkout-specific interface. Keep EF Core and Npgsql types inside infrastructure.

1. Open one Npgsql connection to the environment's database writer. Configure the `txn` and `sys` contexts with the same open connection instance. The coordinator owns the connection and disposes it after both contexts finish.
2. Start the transaction through the `txn` context with `BeginTransactionAsync`. Before either context writes, enlist `sys` using `UseTransactionAsync(transaction.GetDbTransaction())`. Sharing a connection string alone is insufficient.
3. Save the order, items, modifiers, and initial status event through `txn`. Save the required outbox message through `sys` using the resulting order ID. Await the saves sequentially.
4. Commit once after both saves succeed. On failure or cancellation before commit, roll back the entire transaction and discard both contexts. The worker publishes the outbox message only after commit.

## Retries and uncertain outcomes

If transient retries are enabled, run the entire transaction as one retryable operation with fresh contexts and the original checkout key. If the commit result is uncertain, check the writer for the existing order before attempting another insert. Resolve the customer ID from the authenticated account. Verify that it matches the order's customer ID and that the request matches before returning the order. A checkout key alone grants no access.

## Verification

Use a disposable PostgreSQL database with the reviewed migrations. Choose a signed-in customer checkout with modifiers and a required outbox event. Force a failure after both saves succeed and before commit. Query through a fresh connection and verify that no records from the attempt remain in either schema. Repeat with a successful checkout and an authorized retry. Verify one order, one initial status, the expected items and modifiers, and one outbox message.

See the [acceptance checks](../standards/acceptance-checks.md#integration-checks-for-shared-data), [EF Core transaction guidance](https://learn.microsoft.com/en-us/ef/core/saving/transactions), and [retry guidance](https://learn.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency).
