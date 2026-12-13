# OrderMe - Agent Instructions

## Project Overview
OrderMe is a digital ordering platform supporting
multiple business categories.

## Architecture
- Follow Clean Architecture.
- Separate Customer and Merchant APIs.
- Keep business logic independent of infrastructure.
- Avoid unnecessary architectural complexity.

## Coding Standards
- Follow SOLID, DRY, KISS and YAGNI.
- Use async/await for I/O operations.
- Support CancellationToken.
- Enable nullable reference types.
- Use dependency injection.
- Avoid magic numbers and strings.

## Database
- Use PostgreSQL.
- Inspect existing schemas using PostgreSQL MCP.
- Use parameterized queries.
- Generate migrations for schema changes.
- Never execute destructive SQL without approval.

## Security
- Never hardcode secrets.
- Validate all external input.
- Enforce merchant-level data isolation.
- Never log sensitive customer information.

## Business Rules
- Preserve valid order state transitions.
- Payment processing is outside version 1 scope.
- Partial delivery is outside version 1 scope.

## Testing
- Write unit tests for business logic.
- Write integration tests for critical workflows.
- Run build and tests before completing a task.

## Development Workflow
- Inspect existing implementation before editing.
- Reuse existing patterns and components.
- Avoid unrelated modifications.
- Document significant architecture decisions.
- Report changes and remaining issues.

## PostgreSQL Development Guidelines

- Use Microsoft PostgreSQL Skills for PostgreSQL-related development.
- Use Microsoft PostgreSQL MCP to inspect the local database.
- Use the `orderme-local` connection profile.
- Use PostgreSQL 18.
- Use a single database named `OrderMe`.
- Separate business modules using PostgreSQL schemas.
- Use lowercase snake_case for schemas, tables, columns, indexes and constraints.
- Use EF Core and Npgsql for database access.
- Maintain separate migrations for each business module where appropriate.
- Manage schema changes through EF Core migrations.
- Do not execute database modification commands through MCP without explicit approval.
- Use read-only MCP access by default.
- Use UTC for application timestamps.
- Never expose database credentials.
- Review indexes, constraints and query execution plans when optimizing queries.
