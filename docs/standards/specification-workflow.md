# Specification workflow for OrderMe

Start with [AGENTS.md](../../AGENTS.md) and the current request. Inspect the working tree and existing implementation before changing files. Use the smallest set of documents that answers the task.

## Find the relevant context

| Task | Read first |
| --- | --- |
| Understand the product or check a feature boundary | [Vision](../product/product-vision.md) and [version 1 scope](../product/product-scope.md) |
| Specify behavior or investigate an exception | [Business requirements](../product/business-requirements.md), [open decisions](../product/business-requirements.md#open-business-decisions), and [user journeys](../product/user-journeys.md) |
| Place a feature or review a dependency | [System design](../architecture/system-design.md) and the applicable decision records in `docs/adr` |
| Integrate an AWS service | [Cloud provider decision](../adr/002-cloud-provider-abstractions.md) and [cloud integration checks](acceptance-checks.md#cloud-integration-checks) |
| Change data, migrations, or local setup | [Database design](../architecture/database/database-design.md), [SIT plan](../architecture/database/orderme-sit-migration-plan.md), and [local PostgreSQL guide](../../infrastructure/postgres/README.md) |
| Plan or verify a change | [Acceptance checks](acceptance-checks.md) and the tests for the affected workflow |

## Work from a requirement to an implementation

1. Identify the actor, intended outcome, affected hosts, and relevant BR identifiers. Confirm the release boundary.
2. Check related BD identifiers. Treat a proposed state, permission, or fallback as a design option until approved. If a decision blocks part of the task, identify that part and continue with independent work.
3. For a feature, describe the normal path, access checks, failure cases, and observable results. Identify any transaction, retry, or event effects. Reuse an existing specification when possible.
4. Implement the smallest change that satisfies the confirmed behavior. Keep authorization and domain rules consistent across APIs and background processing.
5. Verify the relevant cases, including invalid input and unauthorized access. Report what passed, what could not run, and which decisions still affect the outcome.

For a small fix, the task description and tests can carry the acceptance criteria. For a new workflow, put a durable specification under `docs` with the following information.

| Field | What to capture |
| --- | --- |
| Outcome | Actor, goal, version, and requirement IDs |
| Boundaries | Affected hosts, permissions, and excluded behavior |
| Behavior | Preconditions, success path, exceptions, and observable results |
| Data and events | Ownership, transaction boundary, retries, and side effects where applicable |
| Decisions | Applicable BD identifiers and unresolved choices |
| Verification | Examples that can become unit or integration tests |

## Worked example

A request to prevent duplicate orders after a lost response maps to BR-03, BR-12, BR-15, and BR-20. The Customer API receives the retry. The order use case resolves the signed-in customer's profile and checks the merchant, checkout key, and request contents.

- Given the original order committed, an authorized retry with the same key and request returns the original order. Verify that the order, initial status, and any outbox message appear only once.
- Given the same key with changed contents, reject the request without changing the original order.
- Given a different customer or an unauthenticated caller, reveal no order data even with the original checkout key.
- BD-04 still governs the customer-facing message. The retry checks can proceed independently of that wording.

## Keep the documents current

When a decision is approved, update the relevant requirement or decision entry, the affected journey, and any design or acceptance checks that depend on it. Record significant architectural changes in `docs/adr` with context, decision, consequences, and links to affected designs. Preserve the existing identifiers so references remain traceable.

For documentation-only work, check relative links, heading anchors, requirement IDs, and agreement with configuration. For implementation, build and test the affected projects. The current repository has no application or test projects.
