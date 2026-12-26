# Product vision

## Vision

OrderMe gives customers a way to order from a merchant's digital menu using a QR code, follow preparation, and collect the completed order using a pickup QR code. Customers sign in with one account across merchants to browse menus, order, and track pickup. Merchants can turn existing menu files or photos into a draft catalog, manage menus, process orders, and verify handoff. Platform administrators need visibility and management capabilities across the multi-merchant ecosystem.

## Problem to solve

Ordering and pickup involve two handoffs. The customer needs to communicate what to prepare, including customizations. The merchant needs to verify that the pickup code matches the prepared order before handing it over. OrderMe brings menu selection, preparation status, and pickup verification into one order journey.

Merchants may already have menus in photos, documents, or spreadsheets. Guided import lets them start with those files and use the same catalog tools for later changes.

The initial product is designed for multiple business categories. Which categories and merchant operating models should be supported at launch remains open ([BD-01](business-requirements.md#open-business-decisions)).

## Users and intended outcomes

| User | Intended outcome |
| --- | --- |
| Customer | Find the right menu on OrderMe Web or OrderMe App, submit an order, know when it is ready, and present a pickup QR code. |
| Merchant | Use OrderMe Merchant Portal Web or App to manage branches, review imported menus, communicate order progress, and verify pickup. |
| Platform administrator | Use OrderMe Admin Portal Web to monitor the platform and carry out authorized actions across merchants. |

## Candidate success measures

These measures are proposals. Targets, measurement windows, and reporting ownership remain open ([BD-12](business-requirements.md#open-business-decisions)).

| Measure | What it would show |
| --- | --- |
| Menu-to-order conversion | The share of eligible menu sessions that result in a submitted order. |
| Time from submission to readiness | How long customers wait for preparation after submitting an order. |
| Verified pickup completion rate | The share of orders marked ready that are completed after successful pickup verification within an agreed window. |
| Pickup exception rate | How often pickup attempts require another scan or staff intervention. |

See [product scope](product-scope.md) for the version 1 boundary and [user journeys](user-journeys.md) for the workflows.
