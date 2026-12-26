# Version 1 acceptance checks

Use these examples to derive tests from the [business requirements](../product/business-requirements.md) and [user journeys](../product/user-journeys.md). They describe expected outcomes for future implementation. Use synthetic merchants, branches, orders, and identities. Outstanding policy questions are listed in the [open decisions](../product/business-requirements.md#open-business-decisions).

## Customer ordering and pickup

| Requirement | Scenario | Expected result |
| --- | --- | --- |
| BR-01 | Scan a branch QR code while signed out. Repeat with first-time registration and password reset from a mobile app. | After sign-in, the original branch menu opens in the initiating app or browser. A code retired during sign-in shows an unavailable message and never redirects to another branch. |
| BR-02 | Browse the menu and choose an available customization. | The selected item shows the chosen option. Options from another merchant are unavailable. |
| BR-03 | Submit a valid order with a customized item. | The intended branch receives one order with the selected item, customization, and merchant-wide unique order number. |
| BR-04 | Refresh an authorized order after a preparation update. | The customer sees the latest order status. |
| BR-05 | Open the pickup view when the order becomes ready. | The customer can present the QR code for that order. |
| BR-15 | Use one account at two merchants. Try to access another customer's order. Repeat menu, checkout, status, and pickup requests while signed out. | The signed-in customer can reach only their own orders across merchants. Signed-out requests require sign-in and create no order or event. |

## Merchant and administrator operations

| Requirement | Scenario | Expected result |
| --- | --- | --- |
| BR-06 | An authorized merchant user updates a branch. | Only the intended branch changes. |
| BR-07 | Edit a menu and generate a merchant QR code. | The code opens the assigned branch and shows its published menu and pickup location. |
| BR-08 | Open an incoming order at the fulfilling branch. | Staff see the ordered items, quantities, and customizations as submitted, even after a menu edit. |
| BR-09 | A permitted staff member records a valid preparation change. | The current status and history reflect the same change. |
| BR-10 | Scan a valid pickup code for a ready order at the authorized branch. | The credential is redeemed and the associated order completes once. |
| BR-11 | An administrator opens an approved monitoring view and attempts an action outside their assigned permissions. | Only explicitly authorized records and actions are available. The unauthorized action is denied. |
| BR-19 | Capture a menu photo or upload an image, PDF, Excel, or CSV file. | The server extracts a catalog draft. The guided interface offers predefined actions. The merchant can edit entries in catalog management. |

## Access and integrity

| Requirement | Scenario | Expected result |
| --- | --- | --- |
| BR-12 | Attempt to read or update another merchant's order or an unassigned branch through each applicable API. | No protected data is returned and no change is committed. |
| BR-13 | Attempt a transition forbidden by the approved lifecycle. | The order, status history, and outbox remain unchanged. |
| BR-14 | Submit malformed input and inspect diagnostic logs. | Validation rejects invalid input. Logs contain no secrets, pickup codes, or sensitive customer information. |
| BR-16 | Test registration and returning sign-in for both audiences, including a merchant with sensitive permissions. Try a token from the wrong pool. | Each approved method works without an additional OrderMe factor at sign-in. Reject tokens from the wrong pool and enforce role permissions. |
| BR-17 | Register a merchant with neither contact verified, then verify either email or mobile. | Contact verification remains incomplete until one contact is verified. Onboarding accepts that contact without requesting the other. Business approval is tracked separately. The flow does not request national ID, passport, or biometric data. |
| BR-18 | Fail human verification on a flow that requires it. | The protected action does not proceed. The exact challenge points and provider are open. |
| BR-20 | Retry a committed checkout, change the request under the same key, or scan the same pickup code concurrently. | An authorized identical retry returns the original order. A changed request fails. Only one scan completes the order. |
| BR-21 | Request a password reset from each customer and merchant web and mobile email sign-in screen. Follow the emailed link and submit the reset OTP and new password. | The verified address receives one email with the code and the correct web link. The old password fails after confirmation. The user can sign in with the new password. |

Run these BR-16 checks separately for customers and merchants.

- **Email.** Register with email and password. Reject invalid or expired confirmation codes. After confirmation, sign in with email and password alone. An email OTP alone cannot sign in.
- **Phone.** Register with a mobile number and SMS OTP, then sign in with that number and a fresh SMS OTP. Verify that neither flow requests a password, email, or second factor. Reject invalid, expired, and reused codes. An unknown number on the sign-in screen must not create an account.
- **Google and Apple.** Test each provider for registration and returning sign-in. Accept a verified provider email or mobile number. If neither is verified, require the user to verify one before granting access. Verify that the linked identity resolves to the original account. Reject access to an existing account through an unlinked identity, even with a matching email. After verified linking, confirm the original profile and permissions are preserved.
- **Duplicate contacts.** Try to register an existing email or mobile number in the same pool through each applicable method, including Google and Apple. Reject the registration even if the other contact is new. Verify that the original account retains its contact, sign-in methods, and permissions. Repeat with simultaneous requests and verify that only one succeeds. The same contact can register independently in the other pool.

Run these [BR-21 password reset checks](../product/business-requirements.md#password-reset) for both account types.

- Show **Forgot password?** only for email-and-password sign-in. Verify that phone, Google, Apple, and administrator sign-in paths omit it.
- Verify that the link opens the correct web application and environment without exposing the email address or OTP in the URL. Opening the link without a valid code leaves the password unchanged.
- Reject invalid, expired, reused, and wrong-account codes, including a customer code submitted to the merchant pool. Check that credentials and codes stay out of logs.
- Compare the request confirmation for eligible, unknown, and ineligible accounts. It must reveal no account status. Verify that accounts using only phone, Google, or Apple receive no reset email and cannot set a password, even when they have a verified contact email.
- Show the session dialog only after a successful reset. Verify that **Sign out all devices** ends existing sessions on web and mobile for the affected account only. Reject old tokens and refresh attempts. Verify that **Keep existing sessions** and closing the dialog leave valid sessions in place. The old password must fail in every case. Verify both choices against Cognito in SIT before release.
- Simulate a global sign-out failure. Confirm the new password still works and the user can retry sign-out without resetting the password again.

For [Admin Portal SSO](../adr/004-admin-portal-sso.md), verify that an assigned administrator with an email address and MFA can sign in and exercise only permitted actions. Reject identities without an email address, unassigned identities, local password and social sign-in attempts, sessions without required MFA, and tokens from the wrong pool. Check both REST and GraphQL.

## Integration checks for shared data

Use the [database design](../architecture/database/database-design.md) for the transaction boundaries and the [SIT plan](../architecture/database/orderme-sit-migration-plan.md) for migration verification.

- **Checkout rollback.** Follow the [checkout transaction decision](../adr/003-checkout-transaction.md). Use a signed-in customer's order with modifiers and a required outbox message. Force a failure after both context saves succeed and before commit. Use a fresh connection to verify that no order, items, modifiers, initial status, or outbox message survives in either schema.
- **Checkout success and retry.** Run the same scenario without the failure. Verify that all expected records persist, including one initial status and one outbox message. A retry by the same customer with the same key and request must return the original order without adding records. A different customer using the same key must receive no order details and create no records.
- **Branch permissions.** Verify owners can manage branch assignments within their merchant. Managers can pause intake and manage QR codes only at assigned branches. Staff can prepare and fulfill orders but cannot change roles, publish catalogs, or cancel an order after preparation starts.
- **Order intake.** Pause a branch and attempt a new order. Reject it while allowing existing orders to progress. Verify an authorized retry of a committed order still returns its original number. Submit concurrently at two branches of the same merchant and verify distinct numbers.
- **Order transitions.** Exercise each permitted transition and reject all others. Race customer cancellation against preparation. Only one change may commit. Verify that a terminal order cannot reopen or redeem a code.
- **Pickup window.** Issue a code at readiness. Reject it at 15 minutes and reject a replaced code immediately. A replacement cannot extend the 24-hour window. At the deadline, reject pickup and allow a manager or owner to mark the order uncollected. Reject manual and offline completion. Verify a valid code presented by a delegate works at the correct branch.
- **Pickup race.** Run two valid scans against the same credential. Verify one redemption, one completion entry, and at most one corresponding outbox event. A wrong-branch scan cannot redeem the credential.
- **Duplicate delivery.** Deliver the same producer event twice to one logical consumer, including a retry after commit but before acknowledgment. Verify one committed effect. A different consumer can process the event independently.
- **Catalog conflict.** Before owner approval, change the live catalog after creating a draft. A stale import must leave the newer catalog intact.
- **Access parity.** Check the same resource boundary in GraphQL reads and REST actions. Test authorized and unauthorized callers using distinct merchant and branch assignments.

Use unit tests for rules such as ownership and transition validation. Use integration tests for persistence, authorization, concurrency, and message handling. Keep policy-dependent cases tied to their decision IDs until the relevant rules are approved.

## Cloud integration checks

- Review project dependencies and public interfaces. AWS packages belong in infrastructure. Application contracts use OrderMe types and expose no SDK types or exceptions.
- Run use case tests with a substitute adapter and no AWS credentials. Verify that provider failures produce the expected application outcomes.
- Test each infrastructure adapter against its contract. For example, check private file access and verify that message retries preserve the producer event ID.
