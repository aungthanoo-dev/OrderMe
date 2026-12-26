# OrderMe system design

This is the planned architecture for [version 1](../product/product-scope.md). The repository contains specifications and local PostgreSQL configuration. The applications, worker, and deployment infrastructure are planned.

## Application boundaries

| Entry point | Host | Responsibilities |
| --- | --- | --- |
| OrderMe Web and OrderMe App | `OrderMe.Customer.Api` | Resolve merchant QR codes, browse menus, submit orders, track preparation, and display pickup credentials. |
| OrderMe Merchant Portal Web and App | `OrderMe.MerchantPortal.Api` | Manage branches, menus, catalog imports, and QR codes. Process orders and verify pickup. |
| OrderMe Admin Portal Web | `OrderMe.AdminPortal.Api` | Monitor the platform and perform authorized administrative actions. The permitted views and interventions depend on BD-11. |
| Background work | `OrderMe.Worker` | Publish committed messages and process asynchronous work such as catalog extraction. |

Each host has its own `.slnx` solution. Each frontend has its own workspace and follows its platform's naming conventions. Web and mobile frameworks remain open.

## Where a change belongs

- Put API endpoints, GraphQL resolvers, worker entry points, and dependency registration in `src/Hosts`.
- Put business rules and use cases in `src/Modules`. Organize by business responsibility. For example, checkout and pickup share order rules across the customer and merchant APIs.
- Put reusable infrastructure and shared abstractions in `src/BuildingBlocks`. Keep shared domain primitives in `OrderMe.SharedKernel`. Keep merchant-specific policy in the responsible module.
- Keep the domain independent of transport and persistence. Application use cases coordinate authorization, validation, and transactions. Infrastructure adapters implement database, storage, identity, and messaging access.
- Put user interfaces in `apps`, tests in `tests`, and deployment configuration in `infrastructure`.

## Cloud provider boundaries

The application defines the operations it needs. Infrastructure adapters implement those interfaces with AWS libraries. Host startup selects and registers the implementations. Keep provider types and configuration inside the adapters. See the [cloud provider decision](../adr/002-cloud-provider-abstractions.md).

For example, catalog import passes a private file reference to a storage interface. The S3 adapter resolves the reference and translates failures into application outcomes. The import workflow can use a different storage adapter without changing catalog rules.

## Request and authorization model

Each UI-facing API supports both protocols. Use Hot Chocolate GraphQL for reading, filtering, and paging data. Use Ardalis.ApiEndpoints REST endpoints for actions, writes, and file transfers. For example, read order progress with GraphQL and submit an order with REST. Apply the same access rules in both paths.

Amazon Cognito separates customer, merchant, and administrator identities. Customers and merchants use the same [registration and sign-in methods](../product/business-requirements.md#customer-and-merchant-accounts) in their respective pools, including staff with sensitive merchant permissions. The [Admin Portal uses AWS IAM Identity Center](../adr/004-admin-portal-sso.md) with MFA. The proposed integration federates the administrator pool through SAML. Resolve the caller from the authenticated identity. Require customer sign-in before showing a menu, accepting an order, or displaying status or pickup details. Check the requested resource against that caller's scope before returning data or changing state.

Configure customer and merchant sign-in for password and SMS OTP. Use email OTP to confirm email-and-password registration. Use hosted authorization code flow with PKCE for federated sign-in. Require a verified email or mobile number for customer and merchant access. Accept a verified provider contact for Google or Apple. If neither contact is verified, let the user verify either one. Resolve Google and Apple identities by verified provider identity within the correct pool. For an existing account, complete the explicit link before allowing provider sign-in. Keep registration separate from returning-user sign-in so an unlinked provider cannot silently create or take over an account.

### Passwordless phone signup and sign-in

Enable `SMS_OTP` as a first factor in each customer and merchant Cognito pool and allow `USER_AUTH` on their app clients. Use the Cognito SDK through the infrastructure identity adapter for both flows.

- **Signup.** Submit the mobile number using `SignUp` with no password. Confirm the SMS code using `ConfirmSignUp` before completing registration.
- **Sign-in.** Start `USER_AUTH` with the registered mobile number and select `SMS_OTP`. Complete the challenge with a fresh SMS code. An unknown number must not trigger registration.

See [Cognito signup requirements](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html) and [passwordless sign-in](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow-methods.html).

### Contact verification and account linking

Enforce [contact uniqueness](../product/business-requirements.md#duplicate-contacts-and-account-linking) per pool across all registration methods. Compare normalized email addresses and mobile numbers in international format. Check each supplied contact before registration or linking. Handle concurrent registrations so only one account can claim a contact. Preserve the existing owner on conflicts. Never force a Cognito alias transfer. Check ownership before verifying a replacement attribute because Cognito can transfer an alias during verification. See [Cognito alias behavior](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-attributes.html).

Keep email and mobile number individually optional in the customer and merchant pools. Check that at least one is verified before allowing access to menus, orders, or merchant operations. See [Cognito contact verification](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-email-phone-verification.html).

### Password reset

For [password reset](../product/business-requirements.md#password-reset), use the customer or merchant identity adapter for the requesting application. Require an existing email-and-password login in the selected pool before requesting a reset. A verified contact email alone does not establish eligibility. Configure Cognito recovery for verified email only. Request the code through `ForgotPassword` and confirm the new password through `ConfirmForgotPassword`. Use an environment-specific HTTPS link from trusted configuration in the reset email. The page collects the email, OTP, and new password. Keep account details, credentials, and codes out of the URL and logs.

Use Amazon SES and the Cognito custom message trigger for the reset email. Keep the provider integration inside infrastructure. See [Cognito password recovery](https://docs.aws.amazon.com/cognito/latest/developerguide/managing-users-passwords.html) and [custom reset messages](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-message.html).

After a successful reset, present the session choice. Bind the choice to the confirmed reset and its account and pool. Only **Sign out all devices** triggers global sign-out. Use the identity adapter to revoke provider sessions and invalidate OrderMe sessions across devices. Enforce revocation on REST and GraphQL, including for unexpired tokens. Require fresh authentication and handle managed login cookies. If revocation fails, report that the password changed but sign-out is incomplete and allow retry without repeating the reset. Verify provider behavior for **Keep existing sessions** before release. See [Cognito global sign-out](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminUserGlobalSignOut.html) and [token revocation](https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html).

| Caller | Access boundary |
| --- | --- |
| Registered customer | Their own orders across merchants, using one customer profile. |
| Merchant staff | Use the [merchant role matrix](../product/business-requirements.md#merchant-and-branch-permissions) to check merchant and branch assignments for each action. |
| Administrator | Explicit portal assignment and OrderMe permissions for each action. Cross-merchant access depends on BD-11. |

See [ADR 005](../adr/005-account-access-and-recovery.md) for account access decisions and [identity and access](../product/business-requirements.md#identity-and-access) for sign-in, MFA, and session rules. The [open decisions](../product/business-requirements.md#open-business-decisions) govern permissions and exception handling.

## Critical workflows

**Checkout and pickup.** Preserve the scanned branch code as an opaque destination across registration, sign-in, and password reset. Keep the destination in the initiating app or browser and revalidate it on return. Use an internal route only. Check intake, branch ownership, catalog entries, and current pricing before submission. The [checkout coordinator](../adr/003-checkout-transaction.md) shares one connection and transaction across `txn` and `sys` to commit the order, items, modifiers, initial status, and any outbox event together. On retry, verify the authenticated customer owns the order and compare the request before returning it. At pickup, check the current state, branch, and credential. Redeem the credential and complete the order once in the same transaction. Use the [order lifecycle](../product/business-requirements.md#order-lifecycle) and [pickup rules](../product/business-requirements.md#pickup-verification).

**Catalog import.** Accept a menu photo or a validated image, PDF, Excel, or CSV file. Keep uploads private in S3. Server-side AI extracts a draft. Merchants use predefined actions and edit entries in catalog management. Require owner approval and compare the draft's base revision with the live catalog before applying changes.

**Events.** Record status history with each successful change. Write an outbox entry in the same transaction when another component needs the event. The worker publishes to Amazon SNS for delivery through SQS. Each consumer deduplicates by consumer, producer, and event ID. Commit the inbox record and effects before acknowledging delivery. See [order events and inbox processing](database/database-design.md#order-events).

## Data and operations

- Each environment shares one database across hosts. See the [database design](database/database-design.md) and [shared database decision](../adr/001-shared-postgresql.md). Use EF Core 11 with Npgsql for commands and queries.
- Local SIT uses PostgreSQL 18. The AWS design uses Aurora PostgreSQL with a primary and a read replica. Redis holds temporary sessions, rate limits, and cached data. PostgreSQL holds durable orders and access records.
- Use Terraform for AWS Singapore (`ap-southeast-1`). Keep configuration and secrets in AWS Secrets Manager. Use S3 for files.
- Write structured Serilog file logs with correlation IDs. Route logs through Fluent Bit and AWS FireLens to OpenSearch and inspect them in OpenSearch Dashboards. Exclude credentials, pickup codes, and sensitive customer information. OpenTelemetry and distributed tracing are deferred to version 3.

Use the [acceptance checks](../standards/acceptance-checks.md) to turn these boundaries into tests.
