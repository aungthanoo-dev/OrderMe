# Business requirements

## Confirmed requirements

The requirements below capture the approved product capabilities and repository business rules. The IDs are references for user journeys, later specifications, and acceptance criteria.

| ID | Area | Requirement |
| --- | --- | --- |
| BR-01 | Customer | A customer can scan a merchant QR code to reach the intended merchant's ordering experience. Preserve the branch destination through registration, sign-in, and password reset. |
| BR-02 | Customer | A customer can browse the merchant's digital menu and customize products using the options made available by the merchant. |
| BR-03 | Customer | A customer can submit an order with the selected products and customizations to the merchant. |
| BR-04 | Customer | A customer can track the order's preparation status. |
| BR-05 | Customer | A customer can receive and present an order's pickup QR code to collect the completed order. |
| BR-06 | Merchant | A merchant can manage its business and branches. |
| BR-07 | Merchant | A merchant can manage digital menus and generate merchant QR codes for customers to scan. |
| BR-08 | Merchant | A merchant can receive and process customer orders, including viewing the products and customizations needed for preparation. |
| BR-09 | Merchant | A merchant can update an order's status as preparation progresses, subject to valid state transitions. |
| BR-10 | Merchant | A merchant can scan a customer's pickup QR code and complete the associated order at pickup. |
| BR-11 | Administration | Platform administrators can manage and monitor the multi-merchant ecosystem. |
| BR-12 | Data isolation | Restrict staff to authorized merchants and branches. Registered customers can access only their own orders across merchants. |
| BR-13 | Order lifecycle | Preserve valid order state transitions throughout processing and completion. |
| BR-14 | Platform safeguards | Validate external input and keep sensitive customer information out of application logs. |
| BR-15 | Customer access | Customers must sign in to browse menus, place orders, track preparation, and view pickup QR codes. Each customer uses one profile across merchants and can access only their own orders. |
| BR-16 | Authentication | Require at least one verified contact method for customers and merchants, either an email address or a mobile number. Reject registration if either supplied contact already belongs to another account in the same pool. Support the registration and sign-in methods below in separate customer and merchant pools. Use a dedicated administrator pool and require MFA only for administrators. |
| BR-17 | Merchant verification | Verify at least one merchant contact method and reuse the verified email or mobile number from registration. Keep business review separate from sign-in and contact verification. Exclude national ID, passport, and biometric collection. |
| BR-18 | Human verification | Protect public flows against automated abuse. The proposed starting points are registration and OTP requests. The provider and exact challenge policy remain open. |
| BR-19 | Catalog onboarding | Merchants can capture menu photos or upload images, PDFs, Excel files, and CSV files through a guided interface. Server-side AI extracts catalog data. The interface uses predefined actions without free-text chat. Merchants edit their menus in catalog management. |
| BR-20 | Order integrity | Check merchant and branch ownership at checkout. A retry by the same authenticated customer with the same checkout key and request returns the existing order. Reject a different request with that key. A second scan cannot complete the same order twice. |
| BR-21 | Password reset | Customers and merchants who use email and password can request a reset email containing a one-time code and a link to the appropriate web page for setting a new password. |

Payment processing, refunds, and partial delivery are excluded from version 1. See [product scope](product-scope.md).

## Identity and access

Amazon Cognito provides a separate user pool for each audience. Authentication establishes identity. The APIs check permissions for each operation, including the merchant and branch scope of staff assignments.

### Customer and merchant accounts

Customers and merchants need at least one verified contact method to finish registration. Either an email address or a mobile number is sufficient. Both are allowed. Each sign-in method must belong to the account in the appropriate user pool. The same rules apply to every merchant role.

| Method | Registration | Sign-in |
| --- | --- | --- |
| Email | Enter an email address and password. Confirm the email address with the one-time passcode (OTP) sent to it. | Enter the registered email address and password. |
| Phone | Enter a mobile number and confirm the SMS OTP to create a passwordless account. | Enter the registered mobile number and a fresh SMS OTP. |
| Google | Authenticate with Google to register and link that identity to the new account. | Use the Google identity linked to the account. |
| Apple | Authenticate with Apple to register and link that identity to the new account. | Use the Apple identity linked to the account. |

For Google and Apple registration, use a verified contact supplied by the provider when available. Otherwise, let the user choose an email address or a mobile number and verify it with an OTP through that channel.

### Duplicate contacts and account linking

Within each user pool, an email address or mobile number can belong to only one account. If any supplied contact belongs to another account in that pool, reject the entire registration, including Google and Apple registration. Do not create a second account, transfer the contact, or link identities automatically. The customer and merchant pools are separate, so the same contact can be used once in each.

A verified contact supplied during social registration does not enable a new sign-in method. A contact email does not create an email-and-password login. OrderMe requires no additional factor for customer or merchant sign-in.

To link Google or Apple to an existing account, verify control of both the signed-in account and the provider identity. A matching email address or mobile number alone must never link accounts. Reject a link if the provider identity or contact already belongs to a different account in that pool. An unlinked identity cannot sign in to an existing account.

Merchant onboarding reuses the verified contact from registration. Check merchant and branch permissions on each action.

### Password reset

Show **Forgot password?** only on the email-and-password sign-in screen for customers and merchants. Send the reset OTP and an HTTPS link in one email to the verified address for the account. The link opens OrderMe Web for customers or OrderMe Merchant Portal Web for merchants, including when the request starts in a mobile app.

The user enters their registered email, reset OTP, and new password on the web page. The link contains no code or account details. Opening it alone cannot change the password. Accept the code only for the intended account and user pool. Reject expired, invalid, and previously used codes. After a successful reset, show a dialog asking **Sign out on all devices?** Offer **Sign out all devices** and **Keep existing sessions**. The password change is complete before the choice.

**Sign out all devices** ends all existing OrderMe sessions for this account in the selected pool, including the current device. Require fresh sign-in. **Keep existing sessions** leaves valid sessions in place. Closing the dialog makes no global sign-out request. Either way, the old password stops working.

Give the same request confirmation whether or not an eligible account exists. Keep reset codes and passwords out of logs. Only accounts with an existing email-and-password login qualify. A verified contact email alone is insufficient. Accounts that use only phone, Google, or Apple sign-in cannot set a password through this flow. Administrators use AWS SSO.

### Administrator access

AWS IAM Identity Center requires an email address on each administrator identity. Use [AWS IAM Identity Center (AWS SSO)](../adr/004-admin-portal-sso.md) only. Require MFA at the identity source and explicit Admin Portal assignment. Check OrderMe permissions for every administrator action. A successful SSO sign-in alone grants no administrative permissions.

Use OAuth 2.0 authorization code flow with PKCE for federated browser sign-in. Use a custom Cognito flow for passwordless phone registration and sign-in. Phone users need only their mobile number and an SMS OTP for each flow. Protect web sessions with secure, HTTP-only cookies and use secure storage for mobile credentials. Rotate refresh tokens and support session revocation. The lifetimes below apply to signed-in users. Validate the settings against the selected Cognito flows during implementation.

| Audience | Access token lifetime | Refresh token lifetime |
| --- | --- | --- |
| Customer | 15 minutes | 30 days |
| Merchant | 15 minutes | 7 days |
| Administrator | 10 minutes | 8 hours |

## Merchant and branch permissions

Grant staff only the permissions for their assigned merchant or branch. An account can have multiple assignments. Check the resource's merchant and branch on every action. A branch assignment never grants access to a sibling branch.

| Role | Scope | Allowed actions |
| --- | --- | --- |
| Merchant owner | Merchant and its branches | Manage the business, branches, branch staff assignments, catalogs, and QR codes. Perform branch manager actions. |
| Branch manager | Assigned branch | Set order intake availability, manage branch menu availability and QR codes, process orders, and handle exceptions. |
| Branch staff | Assigned branch | View the order queue and preparation details, start preparation, mark orders ready, and verify pickup. |

Merchant owners manage the shared catalog, including import review and publication. Only owners can grant or revoke branch assignments within their merchant. Staff cannot grant themselves access. The initial owner assignment follows the business approval process under BD-01.

## Branch QR codes and checkout

Each merchant QR code identifies one branch. Display the merchant, branch, and pickup location before submission. A branch with paused intake can show its menu with ordering disabled. Preserve the destination through registration, sign-in, and password reset. On return, revalidate the code and branch. An invalid, retired, or inactive destination shows an unavailable message and asks the customer to scan a valid code. Never redirect to another branch automatically.

Only active merchants and active branches accepting orders can receive new submissions. A branch manager or owner can pause intake without interrupting existing orders. Validate the current catalog and price at submission. If the selection or price changes, show the change and require confirmation before a new submission.

OrderMe assigns a unique order number within the merchant across all branches. It remains fixed on retries. Show it with the branch name. An order number alone grants no access or pickup authority.

## Order lifecycle

The first preparation action accepts the order. No separate acceptance step is required. The customer can track each status. Record the actor, time, and reason for exceptions. The following are the only permitted transitions.

| From | To | Actor and condition |
| --- | --- | --- |
| New order | Submitted | Customer submits a valid order. |
| Submitted | Preparing | Authorized branch staff start preparation. |
| Submitted | Cancelled | The ordering customer cancels before preparation starts. |
| Submitted | Rejected | Manager or owner declines the order with a reason. |
| Preparing | Ready for pickup | Authorized branch staff confirm the order is ready. |
| Preparing or Ready for pickup | Cancelled | Manager or owner cannot fulfill the order and records the reason. |
| Ready for pickup | Completed | Authorized staff redeem a valid pickup QR code at the assigned branch. |
| Ready for pickup | Uncollected | Manager or owner closes the order after 24 hours without pickup, measured from readiness. |

Completed, Cancelled, Rejected, and Uncollected are terminal. Submitted orders cannot be edited. A customer who needs a change can cancel before preparation and submit a new order. Cancelled or uncollected orders invalidate any outstanding pickup credential.

## Pickup verification

Issue the pickup QR code when the order becomes ready. It is valid for 15 minutes or until the 24-hour pickup window ends, whichever comes first. The signed-in customer who placed the order may refresh the code while the order remains ready within that window. Reissue invalidates the previous code. The customer may share the valid code with someone collecting on their behalf. At the 24-hour deadline, reject pickup even if staff have yet to mark the order uncollected.

Staff verify the code online at the fulfilling branch. A failed scan leaves the order unchanged. Ask the customer to reopen or refresh the code, or retry after connectivity returns. Manual completion and offline redemption are excluded from version 1.

## Open business decisions

| ID | Topic | Decision needed |
| --- | --- | --- |
| BD-01 | Launch audience and onboarding | Which business categories and operating models are in the first release? Who approves the business and its initial owner, and what evidence is required? |
| BD-03 | Catalog and pricing | Can menus, prices, customization choices, and availability vary by branch or schedule? What choice limits apply? Which prices, currencies, taxes, discounts, and rounding conventions apply? |
| BD-04 | Order intake | Should opening hours automate intake pauses? What messages should customers see when a submission fails or a checkout key conflicts? |
| BD-09 | Status visibility | Are in-app updates sufficient, or are notifications required? What should customers see when updates are delayed or unavailable? |
| BD-11 | Administrator permissions and oversight | Which records, metrics, and alerts can administrators view? What actions can they take across merchants, when may they access customer or order details, and which actions require an audit trail? |
| BD-12 | Success and operational reporting | Which measures should be used for launch, who owns them, and what definitions, targets, and reporting windows apply? |
| BD-14 | Retention | How long should orders, imports, audit events, and message records be retained? What replay window must inbox records cover? |
| BD-15 | Additional launch capabilities | Do stock tracking, promotions, or customer notifications require dedicated data or workflows in version 1? |
