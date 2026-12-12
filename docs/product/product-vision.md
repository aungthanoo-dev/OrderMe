# Product vision

## Vision

OrderMe gives customers a way to order from a merchant's digital menu using a QR code, follow preparation, and collect the completed order using a pickup QR code. It gives merchants a workflow for managing menus, handling orders, and recording handoff. Platform administrators need visibility and management capabilities across the multi-merchant ecosystem.

## Problem to solve

Ordering and pickup involve two handoffs. The customer needs to communicate what to prepare, including customizations. The merchant needs to match the completed order to the person collecting it. OrderMe brings menu selection, preparation status, and pickup verification into one order journey.

The initial product is designed for multiple business categories. Which categories and merchant operating models should be supported at launch remains open ([BD-01](business-requirements.md#open-business-decisions)).

## Users and intended outcomes

| User | Intended outcome |
| --- | --- |
| Customer | Find the intended merchant's menu, submit the intended order, know when it can be collected, and present a pickup QR code at handoff. |
| Merchant | Manage branches and menus, receive clear order details, communicate progress, and verify pickup before completing an order. |
| Platform administrator | Monitor the ecosystem and carry out authorized management actions within an agreed operating policy. |

## Candidate success measures

These measures are proposals. Targets, measurement windows, and reporting ownership remain open ([BD-12](business-requirements.md#open-business-decisions)).

| Measure | What it would show |
| --- | --- |
| Menu-to-order conversion | The share of eligible menu sessions that result in a submitted order. |
| Time from submission to readiness | How long customers wait for preparation after submitting an order. |
| Verified pickup completion rate | The share of orders marked ready that are completed after successful pickup verification within an agreed window. |
| Pickup exception rate | How often pickup attempts require another scan or staff intervention. |

See [product scope](product-scope.md) for the version 1 boundary and [user journeys](user-journeys.md) for the workflows.
