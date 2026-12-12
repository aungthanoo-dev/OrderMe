# Business requirements

## Confirmed requirements

The requirements below capture the approved product capabilities and repository business rules. The IDs are references for user journeys, later specifications, and acceptance criteria.

| ID | Area | Requirement |
| --- | --- | --- |
| BR-01 | Customer | A customer can scan a merchant QR code to reach the intended merchant's ordering experience. |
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
| BR-12 | Data isolation | Enforce merchant-level data isolation across merchant operations. |
| BR-13 | Order lifecycle | Preserve valid order state transitions throughout processing and completion. |
| BR-14 | Platform safeguards | Validate external input and keep sensitive customer information out of application logs. |

Payment processing and partial delivery are excluded from version 1. See [product scope](product-scope.md).

## Order lifecycle

The confirmed flow covers customer submission, merchant processing, customer tracking, and completion at pickup. Requirements BR-04, BR-09, BR-10, and BR-13 govern that flow. A candidate sequence for specification discussion is **Submitted → Preparing → Ready for pickup → Completed**. State names, permitted transitions, actor permissions, and exception paths require approval under BD-06.

## Open business decisions

| ID | Topic | Decision needed |
| --- | --- | --- |
| BD-01 | Launch audience and onboarding | Which business categories and operating models are in the first release? Who creates and activates a merchant or branch, and what information is required? |
| BD-02 | Merchant QR codes and pickup location | Does each QR code identify a merchant or a branch? How does the customer confirm the pickup location? What happens when a QR code is invalid, retired, or points to an inactive location? |
| BD-03 | Catalog and availability | Can menus, prices, customization choices, and availability vary by branch or schedule? What choice limits apply, and what happens if the menu changes before submission? Which prices or totals appear in version 1? |
| BD-04 | Order intake and submission | When can a branch take orders? Is an explicit merchant acceptance step needed? What does the customer see after a failed or uncertain submission, and how should a retry avoid creating a second order? |
| BD-05 | Customer identity and order access | Are guest orders allowed? What information must customers provide, and how can they recover access to order status or a pickup code? |
| BD-06 | States and order exceptions | What are the allowed states, transitions, and actors? Can orders be edited, rejected, or cancelled? How are uncollected orders resolved, and how are exceptions shown to customers? |
| BD-07 | Pickup credential policy | When is a pickup QR code issued? What are its validity window, reuse, and reissue rules? May another person collect the order, and how are scans for the wrong order or location handled? |
| BD-08 | Pickup fallback | What may staff do if the customer cannot display the code, the scan fails, or connectivity is lost? Who can authorize a fallback, and what evidence is required to complete the handoff? |
| BD-09 | Status visibility | Which statuses should customers see? Are in-app updates sufficient, or are notifications required? What should customers see when updates are delayed or unavailable? |
| BD-10 | Merchant permissions | Which business or branch staff can manage menus, generate QR codes, process orders, and verify or complete pickups? |
| BD-11 | Administrator permissions and oversight | Which records, metrics, and alerts can administrators view? What actions can they take across merchants, when may they access customer or order details, and which actions require an audit trail? |
| BD-12 | Success and operational reporting | Which measures should be used for launch, who owns them, and what definitions, targets, and reporting windows apply? |
