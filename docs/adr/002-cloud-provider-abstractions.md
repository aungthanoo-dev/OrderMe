# ADR 002 — Isolate cloud provider libraries in infrastructure

**Status** — Accepted.

## Context

OrderMe uses AWS. Business workflows such as catalog import, order fulfillment, and access control need to remain portable if the cloud provider changes.

## Decision

Define interfaces in the application layer around the operations each use case needs. Implement them in infrastructure adapters. Keep AWS SDK packages, clients, request and response types, exceptions, and provider-specific configuration in infrastructure. Register the implementations through dependency injection at each host's entry point.

Use OrderMe types for inputs, results, and errors. Keep the domain, use cases, API endpoints, and worker logic independent of AWS libraries. Keep deployment resources and Terraform configuration under `infrastructure`.

| Application need | Infrastructure responsibility |
| --- | --- |
| Store and retrieve a private catalog file by an opaque reference | Use Amazon S3 and translate storage failures into application outcomes. |
| Publish a committed event and acknowledge a processed delivery | Use Amazon SNS and SQS. Preserve the producer event ID across retries and acknowledge only after commit. |
| Establish the caller's identity | Validate Cognito credentials and map the verified identity to application data. Apply merchant and branch permissions in the application. |
| Supply configuration and secrets | Load values from AWS Secrets Manager and bind them to application settings without exposing secrets in logs. |

## Consequences

A provider change should require new adapters, configuration, and deployment resources. Verify the replacement against the same application contracts, especially access controls, retry behavior, and duplicate delivery handling. Data transfer and operational changes require their own migration plan.

Define only the operations OrderMe uses. Introduce another provider implementation when needed. See the [system design](../architecture/system-design.md#cloud-provider-boundaries) for placement and the [acceptance checks](../standards/acceptance-checks.md#cloud-integration-checks) for verification.
