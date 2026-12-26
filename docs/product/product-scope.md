# Product scope

## Confirmed version 1 scope

The core flow starts when a customer scans a merchant QR code and ends when the merchant completes the order at pickup.

| Area | Included capabilities | Requirements |
| --- | --- | --- |
| OrderMe Web and OrderMe App | Scan merchant QR codes and sign in with one account across merchants. Browse menus, customize products, place orders, track preparation, and present a pickup QR code. | BR-01–BR-05, BR-15 |
| OrderMe Merchant Portal Web and App | Manage businesses, branches, and menus. Generate merchant QR codes, process orders, update statuses, scan pickup QR codes, and complete pickup. | BR-06–BR-10 |
| OrderMe Admin Portal Web | Manage and monitor the multi-merchant ecosystem. Administrative actions and monitoring views remain open. | BR-11 |
| Catalog onboarding | Guide merchants through menu photo capture or image, PDF, Excel, and CSV uploads. Extract catalog data with server-side AI. Provide manual editing in catalog management. | BR-19 |
| Identity and verification | Customers and merchants can register with email, phone, Google, or Apple. They need at least one verified contact, either email or mobile. Each contact must be unique within its user pool. Phone signup and sign-in use a mobile number and SMS OTP without a password. Other sign-in methods are email and password or a linked Google or Apple identity. Email and password accounts can reset their password using an emailed OTP and a web link, then choose whether to sign out all devices. Require AWS SSO with MFA for administrators. Reuse the verified contact during merchant onboarding and protect public flows with human verification. | BR-16–BR-18, BR-21 |
| Platform rules | Enforce merchant and branch access controls, valid state transitions, safe checkout retries, and single-use pickup. Validate external input and protect customer data. | BR-12–BR-14, BR-20 |

The [business requirements](business-requirements.md) give each capability a reference ID for later specifications and acceptance criteria.

## Confirmed exclusions from version 1

- Payment processing and refunds.
- Partial delivery, offline pickup redemption, and manual completion without a valid pickup QR code.
- Free-text chat, conversational AI, and AI editing of live catalogs.

## Later versions

Account recovery for users who lose access to their only sign-in method is deferred. The recovery process and release are open. Scheduled ordering is a version 3 idea. The technical roadmap defers OpenTelemetry and distributed tracing to version 3.

## Pickup and status

- Pickup takes place at the branch identified by the merchant QR code. Branch-specific pricing and menu choices remain open (BD-03).
- The customer needs a clear submission outcome and a way to return to preparation status and the pickup QR code. Notification options remain open (BD-09).

## Scope decisions pending

- Launch categories and supported merchant operating models (BD-01).
- Menu availability, pricing, and automatic intake scheduling (BD-03 and BD-04).
- Remaining administrative capabilities (BD-11).
- Status delivery and operational measures (BD-09 and BD-12).
- Data retention and any additional launch features that affect the database (BD-14 and BD-15).

See the [open business decisions](business-requirements.md#open-business-decisions) for the questions to resolve.
