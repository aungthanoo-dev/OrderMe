# OrderMe

OrderMe supports QR ordering and pickup across multiple merchants and business categories. Customers scan a merchant QR code and sign in with one account across merchants to browse menus, customize products, and place orders. They track preparation and present a pickup QR code at collection. Merchants manage branches, import or edit menus, and fulfill orders. Administrators manage and monitor the platform.

## Product foundation

| Document | What it covers |
| --- | --- |
| [Product vision](docs/product/product-vision.md) | The problem, intended outcomes, and candidate measures of success |
| [Product scope](docs/product/product-scope.md) | Version 1 capabilities, exclusions, and scope assumptions |
| [Business requirements](docs/product/business-requirements.md) | Confirmed requirements and the decisions still open |
| [User journeys](docs/product/user-journeys.md) | Customer, merchant, and administrator workflows and exceptions |

The [business requirements decision register](docs/product/business-requirements.md#open-business-decisions) is the reference for unresolved product policy. Assumptions support initial specification work. Proposals require a decision before they become requirements.

## Development guides

- [Specification workflow](docs/standards/specification-workflow.md) maps tasks to the relevant requirements, decisions, and verification steps.
- [System design](docs/architecture/system-design.md) covers host responsibilities, access boundaries, and critical workflows.
- [Acceptance checks](docs/standards/acceptance-checks.md) give test scenarios for every version 1 requirement.
- [Shared PostgreSQL decision](docs/adr/001-shared-postgresql.md) explains the database boundaries and integrity rules.
- [Cloud provider abstractions](docs/adr/002-cloud-provider-abstractions.md) explains how infrastructure adapters isolate AWS dependencies.
- [Checkout transaction](docs/adr/003-checkout-transaction.md) defines how the order and outbox message commit together across schemas.
- [Admin Portal SSO](docs/adr/004-admin-portal-sso.md) defines administrator sign-in through AWS IAM Identity Center and the proposed Cognito integration.
- [Customer and merchant account access](docs/adr/005-account-access-and-recovery.md) covers registration, sign-in, and password reset.

## Confirmed architecture

| Applications | Backend host |
| --- | --- |
| OrderMe Web and OrderMe App | `OrderMe.Customer.Api` |
| OrderMe Merchant Portal Web and App | `OrderMe.MerchantPortal.Api` |
| OrderMe Admin Portal Web | `OrderMe.AdminPortal.Api` |

The planned architecture uses separate .NET 11 hosts with shared business modules. Each API and the background worker (`OrderMe.Worker`) have their own `.slnx` solution. Each frontend has an independent workspace with platform-specific naming.

- Each ASP.NET Core 11 API uses Hot Chocolate GraphQL for queries and Ardalis.ApiEndpoints for REST actions and file transfers. Both protocols apply the same business rules and permissions.
- Amazon Cognito separates customer, merchant, and administrator identities. Customers and merchants register by email, phone, Google, or Apple. Registration requires at least one verified email address or mobile number. They sign in with email and password, phone and SMS OTP, or a linked Google or Apple identity. Administrators sign in through AWS IAM Identity Center (AWS SSO) with MFA. The APIs enforce OrderMe permissions.
- EF Core 11 is the sole ORM. Npgsql connects to PostgreSQL 18 for local SIT. The AWS design uses Aurora PostgreSQL with a primary and a read replica. Redis holds temporary state, Amazon S3 stores files, and AWS Secrets Manager supplies configuration and secrets.
- Workers publish transactional outbox events through Amazon SNS and SQS. Consumers use an inbox to handle duplicate deliveries.
- Serilog writes structured file logs. Fluent Bit and AWS FireLens forward them to OpenSearch for analysis in OpenSearch Dashboards.
- Terraform manages infrastructure in AWS Singapore (`ap-southeast-1`).

## Database documentation

Each planned environment has one database shared by its API hosts and worker. The connection string key is `OrderMe` in every environment.

| Environment | Database |
| --- | --- |
| SIT | `OrderMeSIT` |
| DEMO | `OrderMeDEMO` |
| Production | `OrderMe` |

- [Database design](docs/architecture/database/database-design.md) describes the proposed PostgreSQL schemas, tables, relationships, and indexes.
- [SIT migration plan](docs/architecture/database/orderme-sit-migration-plan.md) outlines the initial EF Core migration sequence and acceptance checks for `OrderMeSIT`.

## Repository structure

| Directory | Purpose |
| --- | --- |
| `src/Hosts/` | Customer, merchant portal, and admin portal APIs and background workers |
| `src/Modules/` | Business domains and their application logic |
| `src/BuildingBlocks/` | Components shared across backend modules |
| `apps/` | Customer and merchant web and mobile apps and the admin web portal |
| `tests/` | Unit and integration tests |
| `scripts/` | Development and maintenance scripts |
| `docs/product/` | Product vision, scope, requirements, and user journeys |
| `docs/architecture/database/` | Database design and migration planning |
| `docs/adr/` | Architecture Decision Records (ADRs) |
| `docs/standards/` | Engineering standards and conventions |
| `.github/workflows/` | GitHub Actions workflows |
| `infrastructure/postgres/` | Local PostgreSQL setup |
| `infrastructure/redis/` | Redis configuration |
| `infrastructure/opensearch/` | OpenSearch configuration |
| `infrastructure/terraform/` | Terraform configuration for AWS resources |

## Repository status

OrderMe uses an AI-driven, specification-driven SDLC with OpenAI Codex, GitHub, Markdown specifications, and Architecture Decision Records (ADRs). Product requirements and approved decisions inform implementation specifications. ADRs record significant architecture decisions.

The application and test projects are planned. The repository includes a [local PostgreSQL setup](infrastructure/postgres/README.md) and [agent instructions](AGENTS.md). Version 1 excludes payment processing, refunds, partial delivery, and scheduled ordering.
