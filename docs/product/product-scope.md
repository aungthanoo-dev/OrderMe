# Product scope

## Confirmed version 1 scope

The core flow starts when a customer scans a merchant QR code and ends when the merchant completes the order at pickup.

| Area | Included capabilities |
| --- | --- |
| Customer mobile app | Scan merchant QR codes, browse menus, customize products, submit orders, track preparation, receive pickup QR codes, and collect completed orders. |
| Merchant mobile app | Manage businesses and branches, manage digital menus, generate merchant QR codes, receive and process orders, update statuses, scan pickup QR codes, and complete orders. |
| Admin web portal | Manage and monitor the multi-merchant ecosystem. Specific permissions, actions, and monitoring views remain open. |
| Platform rules | Enforce merchant-level data isolation and valid order state transitions. |

The [business requirements](business-requirements.md) give each capability a reference ID for later specifications and acceptance criteria.

## Confirmed exclusions from version 1

- Payment processing.
- Partial delivery.

## Working assumptions

- Pickup involves a physical handoff at a merchant location. The rules for QR-to-branch mapping, pickup location assignment, and branch-specific menus remain open (BD-02 and BD-03).
- The customer needs a clear submission outcome and a way to return to preparation status and the pickup QR code. Identity, access recovery, and notification options remain open (BD-05 and BD-09).

## Scope decisions pending

- Launch categories and supported merchant operating models (BD-01).
- Menu availability, pricing display, order intake, and configuration (BD-03 and BD-04).
- Customer identity, merchant staff permissions, and administrative capabilities (BD-05, BD-10, and BD-11).
- Order exceptions, pickup credential rules, and pickup recovery (BD-06, BD-07, and BD-08).
- Status delivery and operational measures (BD-09 and BD-12).

See the [open business decisions](business-requirements.md#open-business-decisions) for the questions to resolve.
