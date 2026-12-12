# OrderMe

OrderMe is a multi-merchant QR-based ordering and pickup platform. Customers scan a merchant QR code, browse the menu, customize and submit an order, track preparation, and present a pickup QR code to collect it. Merchants manage businesses, branches, menus, and orders. Platform administrators manage and monitor the ecosystem.

## Product foundation

| Document | What it covers |
| --- | --- |
| [Product vision](docs/product/product-vision.md) | The problem, intended outcomes, and candidate measures of success |
| [Product scope](docs/product/product-scope.md) | Version 1 capabilities, exclusions, and scope assumptions |
| [Business requirements](docs/product/business-requirements.md) | Confirmed requirements and the decisions still open |
| [User journeys](docs/product/user-journeys.md) | Customer, merchant, and administrator workflows and exceptions |

The [business requirements decision register](docs/product/business-requirements.md#open-business-decisions) is the reference for unresolved product policy. Assumptions support initial specification work. Proposals require a decision before they become requirements.

## Confirmed architecture

- Customer mobile app, merchant mobile app, and admin web portal, each with a separate backend API.
- Hybrid REST and GraphQL APIs, modular business domains, and a shared database.
- Aurora PostgreSQL with a primary and a read replica.
- Event-driven architecture using Amazon SNS and SQS.
- AWS Singapore (`ap-southeast-1`) with Terraform for infrastructure as code.

## Repository status

OrderMe uses an AI-driven, specification-driven SDLC with OpenAI Codex, GitHub, Markdown specifications, and Architecture Decision Records (ADRs). Product requirements and approved decisions inform implementation specifications. ADRs record significant architecture decisions.

Application source and test directories are empty at this stage. The repository includes a [local PostgreSQL setup](infrastructure/postgres/README.md) and [agent instructions](AGENTS.md). Payment processing and partial delivery are outside version 1.
