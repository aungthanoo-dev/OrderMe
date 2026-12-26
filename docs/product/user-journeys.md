# User journeys

These journeys describe the intended workflows. The main paths use confirmed capabilities. Steps marked as assumptions or proposals depend on the [open business decisions](business-requirements.md#open-business-decisions).

## Customer or merchant registers and signs in

1. Choose the customer or merchant application and a registration method (BR-16).
   - **Email.** Enter an email address and password, then confirm the emailed code.
   - **Phone.** Enter a mobile number and confirm the SMS code. Registration requires no password or email address.
   - **Google or Apple.** Sign in with the provider. If it supplies no verified contact, choose an email address or mobile number and confirm the code sent to it.
2. On a later visit, sign in with the registered email and password, mobile number and a new SMS OTP, or the linked Google or Apple identity (BR-16).
3. A signed-in user who wants to add a Google or Apple identity verifies that identity before linking it to the existing account. An unlinked provider identity cannot open an existing account (BR-16).

If an email address or mobile number already belongs to an account in the same pool, registration stops. The user can sign in to the existing account with a registered method (BR-16).

If a code expires, request a new one for the outstanding contact check. Registration requires at least one verified contact. Merchant onboarding reuses that contact (BR-17).

## Customer or merchant resets a forgotten password

1. On the web or mobile email sign-in screen, the user selects **Forgot password?** and enters the email address used for password sign-in (BR-21).
2. The app shows a generic confirmation. For an eligible account, the user receives an email with a reset OTP and a link to the appropriate web password reset page.
3. The user opens the link, enters the registered email and OTP, and sets a new password. If the code expires, the user requests a new email.
4. After the password changes, the user chooses **Sign out all devices** or **Keep existing sessions**. Closing the dialog leaves existing sessions alone. The previous password and used code no longer work.
5. The user signs in with the new password wherever a fresh sign-in is required.

## Customer orders and collects

**Starting point** — The customer has access to a merchant QR code.

1. The customer scans the merchant QR code in OrderMe Web or OrderMe App. If needed, the customer registers, signs in, or resets a forgotten password. After sign-in the app revalidates the code and opens the original branch menu (BR-01, BR-15, BR-16, BR-21).
2. The customer browses the menu, selects products, and chooses available customizations (BR-02).
3. The customer confirms the pickup branch and submits the order. The service checks the selected branch, products, and modifiers against the merchant's catalog. The service associates the order with the signed-in customer's profile (BR-03, BR-12, BR-15, BR-20).
4. The customer tracks preparation. When the order is ready, the customer can display the single-use pickup QR code, refresh it after 15 minutes, and collect within 24 hours of readiness (BR-04, BR-05).
5. The customer or someone collecting on their behalf presents the QR code at the selected branch. Staff scan it and complete the order at handoff (BR-05, BR-10).

| Exception | Response |
| --- | --- |
| The merchant QR code is invalid or the branch cannot accept orders. | For an invalid destination, ask the customer to scan a valid code. For paused intake, keep the selected branch and disable ordering (BR-01, BR-03). |
| An item becomes unavailable. | Show the change and require the customer to confirm a revised selection before submission (BR-03). |
| The customer cannot tell whether submission succeeded. | Retry the same request with its original checkout key. If the first submission succeeded, return the order only to the customer who placed it (BR-20, BD-04). |
| The customer loses their session or cannot present the pickup QR code. | Sign in again to access the order. Refresh an expired code while pickup is still available. A valid code is required for handoff (BR-05, BR-15). |

## Merchant prepares for ordering

**Starting point** — A merchant signs in to OrderMe Merchant Portal Web or App. Merchant onboarding uses the verified email or mobile number from registration. Human verification is proposed at registration. Business approval remains open (BR-16, BR-17, BR-18, BD-01).

1. The owner manages the business, branches, and staff assignments. Managers can pause or resume intake for their assigned branches (BR-06, BR-12).
2. The merchant manages the digital menu customers will browse and makes customization options available where applicable (BR-02, BR-07).
3. The owner or branch manager generates a QR code for the branch. Retired codes stop routing customers to that branch (BR-07, BR-12).

## Merchant imports a catalog

1. The merchant owner takes a menu photo or uploads an image, PDF, Excel file, or CSV file through the guided catalog assistant (BR-19).
2. The server validates the file and uses AI to extract catalog entries into a draft. The merchant uses predefined actions to follow progress (BR-19).
3. The owner reviews the draft, edits entries in catalog management, and approves publication after checking for intervening catalog changes (BR-19).

## Merchant processes an order and completes pickup

**Starting point** — A customer has submitted an order to the merchant.

1. Authorized staff at the fulfilling branch receive the order and review products and customizations (BR-08, BR-12).
2. Staff accept the order by starting preparation, then mark it ready. The customer can follow progress and cancel only before preparation starts (BR-04, BR-09, BR-13).
3. At pickup, the merchant scans the customer's pickup QR code. The service checks the branch, order readiness, and credential validity (BR-10, BR-12, BR-13).
4. A successful scan redeems the credential and completes the order once. Staff hand over the prepared order (BR-10, BR-13, BR-20).

| Exception | Response |
| --- | --- |
| The merchant cannot fulfill the order or the customer never collects it. | A manager or owner records rejection before preparation, cancellation after preparation starts, or uncollected status after the pickup window ends. The customer sees the outcome (BR-13, BD-09). |
| The code is unusable or appears to belong to a different order or location. | Keep the order unchanged. Check the branch, refresh an expired code, or retry when online. Staff must verify a valid code before handoff (BR-10, BR-20). |
| The order is already completed when staff scan again. | Show that the order is already complete and prevent a second handoff (BR-20). |

## Platform administrator monitors and manages the ecosystem

**Confirmed goal** — Platform administrators manage and monitor the multi-merchant ecosystem through OrderMe Admin Portal Web. Administrators sign in through AWS IAM Identity Center (AWS SSO) with MFA and an assigned email address. OrderMe checks portal assignment and permissions for each action (BR-11, BR-16).

**Proposed flow** — An administrator identifies a merchant or operational issue, reviews the information their role permits, and takes an authorized management action or escalates the issue. The available views, interventions, escalation responsibilities, and audit requirements remain open (BD-11, BD-12). Merchant-level data isolation remains a platform requirement (BR-12).
