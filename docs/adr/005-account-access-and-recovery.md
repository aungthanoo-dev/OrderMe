# ADR 005 — Customer and merchant account access

**Status** — Accepted for version 1. Provider session behavior requires verification in SIT.

## Context

Customers and merchants can register with a single verified contact. A phone-only account may have no email, and a social account may have a verified contact without a password.

## Decision

- Use a custom Cognito flow for passwordless phone signup and sign-in. Both use a mobile number and SMS OTP as the sole authentication method. Use authorization code flow with PKCE for federated sign-in. Resolve accounts by issuer and subject within the appropriate pool.
- Check every supplied contact for conflicts before confirming registration or linking. Preserve the original account. Use explicit verified linking for an existing account.
- Limit password reset to email-and-password accounts. After a successful reset, let the user choose whether to revoke all sessions. Closing the dialog keeps existing sessions. Bind the choice to the completed reset and the affected account.
- Defer account recovery for users who lose access to their only sign-in method beyond version 1.

## Consequences

The API must enforce revocation on requests carrying previously issued tokens. Both sign-out choices need tests on web and mobile, including session refresh. A user who loses their only sign-in method and cannot use email password reset may be unable to regain access in version 1.

See the [account rules](../product/business-requirements.md#customer-and-merchant-accounts), [password reset](../product/business-requirements.md#password-reset), and [acceptance checks](../standards/acceptance-checks.md#access-and-integrity).
