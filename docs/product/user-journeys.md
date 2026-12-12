# User journeys

These journeys describe the intended workflows. The main paths use confirmed capabilities. Steps marked as assumptions or proposals depend on the [open business decisions](business-requirements.md#open-business-decisions).

## Customer orders and collects

**Starting point** — The customer has access to a merchant QR code.

1. The customer scans the merchant QR code and opens the merchant's ordering experience (BR-01).
2. The customer browses the menu, selects products, and chooses available customizations (BR-02).
3. The customer submits the order to the merchant (BR-03).
4. The customer uses the app to track preparation and receives a pickup QR code. Its issuance point remains open (BR-04, BR-05, BD-07).
5. The customer presents the pickup QR code at the merchant's pickup location. The merchant scans it and completes the order at handoff (BR-05, BR-10). A physical pickup location is a working assumption. How the customer identifies it remains open (BD-02).

| Exception | Policy to resolve |
| --- | --- |
| The merchant QR code is invalid or the branch cannot accept orders. | Decide what the app shows and how the customer can recover (BD-02, BD-04). |
| An item becomes unavailable or the customer cannot tell whether submission succeeded. | Decide how to surface changes and offer a safe retry (BD-03, BD-04). |
| The customer loses access to order status or cannot present the pickup QR code. | Define order access recovery and any authorized pickup fallback (BD-05, BD-08, BD-09). |

## Merchant prepares for ordering

**Starting point** — A merchant can access its business in the merchant app. Onboarding and staff access rules remain open (BD-01, BD-10).

1. The merchant manages its business and branches (BR-06).
2. The merchant manages the digital menu customers will browse and makes customization options available where applicable (BR-02, BR-07).
3. The merchant generates a QR code for customers to scan (BR-07). The rules for location assignment and code retirement remain open (BD-02).

## Merchant processes an order and completes pickup

**Starting point** — A customer has submitted an order to the merchant.

1. The merchant receives the order and reviews products and customizations (BR-08).
2. The merchant prepares the order and updates its status through permitted transitions so the customer can follow progress (BR-04, BR-09, BR-13).
3. At pickup, the merchant scans the customer's pickup QR code to verify the associated order (BR-10).
4. The merchant hands over the prepared order and completes it at pickup (BR-10, BR-13).

| Exception | Policy to resolve |
| --- | --- |
| The merchant cannot fulfill the order or the customer never collects it. | Define permitted actions, resulting states, and what the customer sees (BD-06, BD-09). |
| The code is unusable or appears to belong to a different order or location. | Define scan outcomes and when an authorized fallback can complete the handoff (BD-07, BD-08). |
| The order is already completed when staff scan again. | Define the scan response and permitted actions for a completed order (BD-06, BD-07). |

## Platform administrator monitors and manages the ecosystem

**Confirmed goal** — Platform administrators manage and monitor the multi-merchant ecosystem through the admin web portal (BR-11).

**Proposed flow** — An administrator identifies a merchant or operational issue, reviews the information their role permits, and takes an authorized management action or escalates the issue. The available views, interventions, escalation responsibilities, and audit requirements remain open (BD-11, BD-12). Merchant-level data isolation remains a platform requirement (BR-12).
