# ADR 004 — Admin Portal sign-in through AWS IAM Identity Center

**Status** — AWS SSO is the approved administrator sign-in method. The SAML integration below is the proposed implementation.

## Decision

OrderMe Admin Portal Web uses AWS IAM Identity Center (AWS SSO) for all administrator sign-ins. Require an email address on the assigned identity, multi-factor authentication (MFA), and explicit assignment to the portal. Keep administrator access separate from customer and merchant accounts.

The Admin Portal accepts only the approved SSO path. It offers no local password or social sign-in. Signing in establishes identity. OrderMe checks administrator permissions for each API operation under [BR-11 and BR-16](../product/business-requirements.md#confirmed-requirements). Administrative actions remain open under BD-11.

## Proposed integration

1. Configure IAM Identity Center as the SAML 2.0 identity provider for the dedicated administrator Cognito user pool. Limit the portal app client to that provider.
2. Start sign-in from the portal using the existing authorization code flow with PKCE. Use the resulting administrator session for the Admin Portal API.
3. Enforce MFA at the identity source. For an IAM Identity Center directory, require MFA at sign-in. If an external identity provider supplies the identities, require MFA there. Verify the policy for the assigned administrators before enabling access.
4. Validate the token issuer, intended client, expiry, and token use in the infrastructure identity adapter. Resolve the administrator by issuer and subject. Apply OrderMe permissions in the application layer for both REST and GraphQL.

## Verification

Test an assigned administrator with MFA, an unassigned identity, a session without the required MFA, and a token from a customer or merchant pool. Verify that only the approved sign-in path grants access and that each action still requires its own permission. Check the [acceptance scenarios](../standards/acceptance-checks.md#access-and-integrity).

The [AWS federation example](https://aws.amazon.com/blogs/security/how-to-implement-trusted-identity-propagation-for-applications-protected-by-amazon-cognito/) describes the SAML integration. See [IAM Identity Center MFA](https://docs.aws.amazon.com/singlesignon/latest/userguide/mfa-configure.html) and [Cognito MFA](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html) for the identity source requirements.
