# OrderMe - Agent Instructions

OrderMe is a multi-merchant QR ordering and pickup platform for multiple business categories. Customers browse menus, customize orders, track preparation, and present a pickup QR code. Merchants manage branches, catalogs, and fulfillment. Administrators oversee the platform.

## Development workflow

Start with the [specification workflow](docs/standards/specification-workflow.md) to locate the relevant requirements, architecture, and tests. For implementation, use the [system design](docs/architecture/system-design.md) and [acceptance checks](docs/standards/acceptance-checks.md).

- Follow the specification-driven workflow with OpenAI Codex, GitHub, and Markdown. Inspect the existing implementation and working tree before editing. Preserve local changes and reuse existing patterns.
- Check the [product scope](docs/product/product-scope.md), [business requirements](docs/product/business-requirements.md), and [user journeys](docs/product/user-journeys.md). Reference requirement IDs in specifications and acceptance criteria.
- Distinguish confirmed decisions from assumptions and proposals. Check the [open decisions](docs/product/business-requirements.md#open-business-decisions) before implementing a policy. Flag unresolved choices that affect the task.
- Create all new OrderMe documentation only under `D:\Development\OrderMe\docs`, including its subfolders. Record significant architecture decisions in `docs/adr`, architecture designs in `docs/architecture`, and engineering conventions in `docs/standards`.
- Keep changes focused. Report changes, verification results, and remaining issues.

## Repository and application boundaries

- Use a multi-host, modular, event-driven architecture. Keep entry points in `src/Hosts`, business domains in `src/Modules`, and shared components in `src/BuildingBlocks`. Follow Clean Architecture and keep business logic independent of infrastructure.
- Give each backend host its own `.slnx` solution. Use `OrderMe.Customer.Api`, `OrderMe.MerchantPortal.Api`, `OrderMe.AdminPortal.Api`, and `OrderMe.Worker`. Reference the shared projects each host needs.
- Keep each frontend in its own workspace under `apps`. Use the selected platform's technical naming conventions. OrderMe Web and OrderMe App use the Customer API. OrderMe Merchant Portal Web and App use the Merchant Portal API. OrderMe Admin Portal Web uses the Admin Portal API.
- Place tests in `tests`, development scripts in `scripts`, GitHub Actions workflows in `.github/workflows`, and service configuration in `infrastructure`.

## Backend standards

- Target .NET 11 and ASP.NET Core 11. Use the latest stable compatible library versions. Manage NuGet versions centrally and add dependencies only to projects that need them. Check compatibility, licenses, and known vulnerabilities before adopting or upgrading packages.
- Support both GraphQL and REST in each UI-facing API. Use Hot Chocolate for queries, filtering, and pagination. Use Ardalis.ApiEndpoints for business actions, writes, and file transfers. Apply the same authorization and business rules across both protocols.
- Keep commands and queries separate in the application layer. Use Ardalis.Specification for reusable queries, Ardalis.Result for expected business outcomes, and Ardalis.GuardClauses for invariants. Use Ardalis.SmartEnum for enumerations with behavior. Keep shared domain abstractions in `OrderMe.SharedKernel` and isolate EF Core and HTTP adapters at their respective boundaries.
- Follow SOLID, DRY, KISS, and YAGNI. Enable nullable reference types, use dependency injection, and replace magic numbers and strings with named values. Use async/await for I/O and propagate CancellationToken.

## Product and security rules

- Keep payment processing, refunds, and partial delivery outside version 1. Treat scheduled orders as a version 3 idea. Use the [order lifecycle](docs/product/business-requirements.md#order-lifecycle), [merchant roles](docs/product/business-requirements.md#merchant-and-branch-permissions), and [pickup rules](docs/product/business-requirements.md#pickup-verification).
- Require customer sign-in for menu access, ordering, tracking, and pickup QR display. Preserve the branch QR destination through registration, sign-in, and password reset. Revalidate the code before showing the menu. Resolve the required customer ID from the authenticated identity. One profile spans merchants.
- Enforce merchant and branch authorization on scoped reads and writes, including imports and administrative operations. Limit customers to their own orders. Validate external input and check ownership of the branch, products, and modifiers at checkout.
- Assign a merchant-wide unique order number at submission. Save the order, items, modifiers, initial status event, and any outbox event in one transaction. Verify the authenticated customer owns the order before returning it on a checkout retry. Reject a reused key with a different request. Check the expected current state when updating an order and record its status history atomically. Redeem a valid pickup credential once at the authorized branch and complete the ready order in the same transaction.
- Use Amazon Cognito with separate customer, merchant, and admin user pools. Require at least one verified email address or mobile number for customer and merchant registration. Verify email with an email OTP for email-and-password registration or the mobile number with an SMS OTP for phone registration. For Google or Apple, use a verified provider contact or let the user verify either contact method. Allow sign-in with email and password, phone and SMS OTP, or a linked Google or Apple identity. Use passwordless Cognito SMS OTP for both phone signup and sign-in. Never require or generate a password for a phone-only account. Verify account ownership and the provider identity before linking. Use [AWS IAM Identity Center (AWS SSO)](docs/adr/004-admin-portal-sso.md) as the sole Admin Portal sign-in method. Require MFA at the administrator identity source and verify portal assignment and OrderMe permissions. Use single-factor sign-in for customers and all merchant roles. Reuse the verified contact during merchant onboarding. AWS IAM Identity Center requires an administrator email address. Follow the [identity and access requirements](docs/product/business-requirements.md#identity-and-access) for session lifetimes, token rotation, and revocation.
- Reject registration if any supplied email or mobile number belongs to another account in the same pool. Enforce this for all registration methods, including social providers. Preserve the existing account and require explicit, verified linking. See [duplicate contacts and account linking](docs/product/business-requirements.md#duplicate-contacts-and-account-linking).
- Follow [BR-21](docs/product/business-requirements.md#password-reset) for customer and merchant password reset. Account recovery after loss of the only sign-in method is deferred beyond version 1. Show **Forgot password?** only for email-and-password sign-in. Check that the account already has this login method before sending a reset email. Send one reset email with a one-time code and the appropriate HTTPS web link. Keep the OTP out of the URL and logs. Require the code to set a new password and use a generic request confirmation. After success, ask whether to sign out all devices. Revoke all sessions for that account only on explicit selection.
- Include human verification for public flows. Registration and OTP requests are proposed challenge points. The provider and exact policy remain open. Avoid collecting national IDs, passports, or biometric data for merchant verification.
- Keep catalog onboarding AI on the server. Support guided uploads of images, PDFs, Excel files, and CSV files, including direct camera capture. Use predefined actions without free-text chat. Keep manual catalog editing in catalog management.
- Keep secrets and credentials out of code, Git, and logs. Keep local `.env` files private. Exclude sensitive customer data from logs.

## PostgreSQL and migrations

- Use Microsoft PostgreSQL Skills for PostgreSQL development. Inspect local schemas with Microsoft PostgreSQL MCP using `orderme-local` and read-only access by default. Require explicit approval for database modifications through MCP and for destructive SQL.
- Use PostgreSQL 18 with one shared database per environment. Use `OrderMeSIT` for SIT, `OrderMeDEMO` for DEMO, and `OrderMe` for Production. Use `OrderMe` as the connection string key in every environment. Verify the actual connection target before applying migrations.
- Follow the [shared PostgreSQL decision](docs/adr/001-shared-postgresql.md), [database design](docs/architecture/database/database-design.md), and [SIT migration plan](docs/architecture/database/orderme-sit-migration-plan.md). Use `sys` for identity and system operations, `mst` for master data, and `txn` for transactions.
- Use EF Core 11 as the sole ORM with Npgsql and parameterized queries. Manage schema changes through code-first EF Core migrations. Give each schema its own DbContext, migration set, and `ef_migrations_history` table. Apply initial migrations in the order `sys`, `mst`, `txn`. Resolve the [schema decisions](docs/architecture/database/database-design.md#decisions-before-migrations) before enforcing policy-dependent constraints.
- Use lowercase `snake_case` for schemas, tables, columns, indexes, and constraints. Use UTC for application timestamps. Use scalar IDs and enforce relationships in application code. Preserve primary keys, unique indexes, and check constraints. Review generated SQL for zero foreign keys, including within a schema.
- Follow the [checkout transaction decision](docs/adr/003-checkout-transaction.md). Use one writer connection and one transaction shared by the `txn` and `sys` contexts. Run the saves sequentially and commit once. Retry the entire operation with the original checkout key.
- Test migrations on a disposable database before SIT. Verify the schema and repeat the migration run to check idempotency. Review indexes, constraints, and query execution plans when optimizing queries.

## Infrastructure and events

- Keep AWS libraries and provider-specific types in infrastructure adapters. Define small, provider-neutral interfaces in the application layer and register adapters through dependency injection at host startup. Keep SDK types, exceptions, and configuration out of domain logic, use cases, endpoints, and worker logic. Follow the [cloud provider decision](docs/adr/002-cloud-provider-abstractions.md).

- Use Terraform for AWS Singapore (`ap-southeast-1`). Use Aurora PostgreSQL with a primary and a read replica, Redis for temporary state and caching, Amazon S3 for files, and AWS Secrets Manager for application configuration and secrets.
- Publish committed outbox events through Amazon SNS and SQS. Deduplicate deliveries by consumer, producer, and event ID. Commit the inbox entry, business changes, and resulting outbox messages together before acknowledging the SQS message.
- Use Serilog for structured file logs with correlation IDs. Forward logs through Fluent Bit and AWS FireLens to OpenSearch and use OpenSearch Dashboards. Defer OpenTelemetry and distributed tracing to version 3.

## Testing

- Write unit tests for business logic and integration tests for critical workflows. Cover merchant and branch isolation, customer access across merchants, unauthenticated requests, invalid transitions, checkout retries, concurrent pickup scans, stale catalog imports, transaction rollback, and duplicate event delivery where relevant.
- Build and test the affected solutions and frontend workspaces before completing a task. For documentation changes, verify local links and heading anchors. Report any checks that could not run.
