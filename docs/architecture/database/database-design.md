# OrderMe database design

Each of the three planned environments has one shared PostgreSQL database. SIT uses `OrderMeSIT`, DEMO uses `OrderMeDEMO`, and Production uses `OrderMe`. All environments use the `OrderMe` connection string key.

Each database has three schemas. `mst` holds business master data, `txn` holds orders, pickup credentials, catalog imports, and merchant reviews, and `sys` holds identities and application operations. Schemas, tables, columns, indexes, and constraints use lowercase `snake_case`. Use scalar IDs and enforce relationships in application code across all three schemas. The design uses primary keys, unique indexes, and row-level checks without foreign keys. See the [SIT migration plan](orderme-sit-migration-plan.md) for the code-first migration sequence.

## Scope

The table inventory is the proposed initial design. The [business requirements](../../product/business-requirements.md) define the product rules. Resolve the [decisions before migrations](#decisions-before-migrations) before locking in policy-dependent columns, checks, and indexes.

Version 1 covers QR-based ordering, catalog browsing and customization, preparation tracking, and pickup verification. A registered customer has one platform-wide profile and can order from any merchant. Every order requires a customer profile, one merchant, and one fulfilling branch. Branch-specific prices and availability are proposed. Payment processing, refunds, and partial delivery are outside version 1. Amounts on orders represent the quoted price.

For guided catalog onboarding, accept menu photos and validated file uploads through predefined actions. Extract drafts with server-side AI and keep manual edits in catalog management. Production uses Aurora PostgreSQL as the source of truth, Redis for temporary state and caches, S3 for files, and Secrets Manager for deployment configuration. The application validates all relationships described below.

## Column conventions

- An `id` or `*_id` is a `bigint` unless specified. Generated primary keys use identity columns.
- `*_at` columns are `timestamptz`. Write application timestamps in UTC. Required creation times default to the current time. Business dates, if needed for reporting, are calculated in the branch time zone.
- Amounts are `bigint` in the smallest unit of the applicable currency. Currency codes are three-letter `text` values. Store the currency on the order and use it for all item and order totals.
- Codes, names, email addresses, status values, and provider references are `text`. `is_*` columns are boolean, and sort order, line number, selection limits, and attempt counts are integers. Required columns are `not null` unless marked optional. Define status values with `check` constraints and enforce valid transitions in the owning service.
- Table descriptions list the primary key first. A named relationship such as `order_id` identifies an application-validated reference. Unique rules, primary keys, and row-level checks are enforced by PostgreSQL.

## Master data

| Table | Columns | Rules and purpose |
|---|---|---|
| `mst.business_categories` | `business_category_id`, `category_code`, `name`, `is_active` | Unique `category_code`. Describes the business type independently of the features the merchant uses. |
| `mst.merchants` | `merchant_id`, `merchant_code`, `business_category_id`, `name`, `is_active`, `catalog_revision` bigint, `created_at`, `updated_at` | Unique `merchant_code`. One primary category initially. Increment `catalog_revision` on live catalog edits and publication. Deactivate retired merchants. |
| `mst.branches` | `branch_id`, `merchant_id`, `branch_code`, `name`, `time_zone`, `currency_code`, `pickup_location`, `is_active`, `accepts_orders`, `created_at`, `updated_at` | Unique `(merchant_id, branch_code)`. Use an IANA time-zone name. Keep merchant ownership stable. Store the customer-facing pickup location. Pause new orders with `accepts_orders` while allowing fulfillment of existing orders. |
| `mst.merchant_qr_codes` | `merchant_qr_code_id`, `merchant_id`, `branch_id`, `public_code`, `created_at`, optional `retired_at` | Unique `public_code`. Each code identifies one branch of its merchant. Validate branch ownership and active status. Retired codes cannot be reused. |
| `mst.customers` | `customer_id`, `user_id`, `display_name`, `created_at`, `updated_at` | Unique `user_id`. One platform-wide profile per registered customer account. |
| `mst.categories` | `category_id`, `merchant_id`, `name`, `sort_order`, `is_active` | Groups products for menu display. |
| `mst.products` | `product_id`, `merchant_id`, optional `category_id`, `product_code`, `name`, optional `description`, `is_active`, `created_at`, `updated_at` | Unique `(merchant_id, product_code)`. A category must belong to the same merchant. |
| `mst.product_variants` | `product_variant_id`, `product_id`, `name`, optional `sku`, `is_active` | Each product has one or more sellable variants. A product with no selectable variants gets one default row. Separate variants such as packaged sizes from add-on modifiers. |
| `mst.branch_product_variants` | Composite key `(branch_id, product_variant_id)`, `unit_price_minor`, `is_available`, `updated_at` | The variant's product and branch must belong to the same merchant. Row presence lists the variant on the branch menu, and the branch currency applies. |
| `mst.product_images` | `product_image_id`, `product_id`, `object_key`, `sort_order`, `created_at` | References a published product image in S3. Generate delivery URLs when needed. |
| `mst.modifier_groups` | `modifier_group_id`, `merchant_id`, `name`, `min_selections`, `max_selections`, `is_active` | Check `0 <= min_selections <= max_selections`. Examples include drink size and toppings. |
| `mst.modifier_options` | `modifier_option_id`, `modifier_group_id`, `name`, `price_delta_minor`, `sort_order`, `is_active` | Options belong to one group. This first design assumes a group is shared across branches using the same currency. |
| `mst.product_modifier_groups` | Composite key `(product_id, modifier_group_id)`, `sort_order` | The product and modifier group must belong to the same merchant. |

## Transactions

| Table | Columns | Rules and purpose |
|---|---|---|
| `txn.orders` | `order_id`, `merchant_id`, `branch_id`, `customer_id`, `order_number`, `checkout_key`, `checkout_request_hash`, `status`, `fulfillment_type`, `currency_code`, `subtotal_minor`, `discount_minor`, `tax_minor`, `total_minor`, `created_at`, `updated_at` | Unique `(merchant_id, checkout_key)`. Unique `(merchant_id, order_number)` across all branches. OrderMe generates the number once at submission and preserves it on retries. Use opaque, high-entropy checkout keys. Return an existing order only when the authenticated customer owns it and the request matches. Reject a different request with that key. |
| `txn.order_items` | `order_item_id`, `order_id`, `line_number`, `product_variant_id`, `product_name`, optional `variant_name`, `quantity` integer, `unit_price_minor`, `subtotal_minor`, `discount_minor`, `tax_minor`, `total_minor` | Unique `(order_id, line_number)`. Quantity must be positive. Store the product and variant names and prices as ordered. Item subtotal includes selected modifiers. |
| `txn.order_item_modifiers` | `order_item_modifier_id`, `order_item_id`, `modifier_option_id`, `group_name`, `option_name`, `quantity_per_item` integer, `unit_price_delta_minor` | Positive quantity. Snapshot modifier names and prices, including free selections. |
| `txn.order_status_events` | `order_status_event_id`, `order_id`, optional `from_status`, `to_status`, optional `actor_user_id`, optional `reason`, `occurred_at` | Append-only. Write in the same transaction as the order status change. A null `from_status` marks order creation. |
| `txn.pickup_credentials` | `pickup_credential_id`, `order_id`, `public_id` uuid, `signing_key_id`, `issued_at`, `expires_at`, optional `revoked_at`, optional `used_at`, optional `used_by_user_id` | Unique `public_id`. The service signs the credential's public ID and expiry so an authorized customer can display the same single-use QR again. Store the signing key ID and keep the signing key in Secrets Manager. Issue on readiness. Expire after 15 minutes or at the end of the 24-hour pickup window, whichever comes first. Revoke the previous code when issuing a replacement. Serialize reissue and redemption on the order row. |
| `txn.catalog_imports` | `catalog_import_id`, `merchant_id`, `created_by_user_id`, `status`, `base_catalog_revision` bigint, optional `draft_catalog` jsonb, optional `error_code`, `created_at`, `updated_at`, optional `published_at` | A file upload or camera capture creates an import. Server-side AI extracts a draft for review. Publication requires merchant owner approval and checks the base revision before applying validated changes once. |
| `txn.catalog_import_files` | `catalog_import_file_id`, `catalog_import_id`, `object_key`, `media_type`, `size_bytes` bigint, `created_at` | References a private S3 upload. Accept validated image, PDF, Excel, and CSV formats. Keep upload and extracted draft retention separate from live catalog data. |
| `txn.merchant_verification_reviews` | `merchant_verification_review_id`, `merchant_id`, `status`, optional `reviewed_by_user_id`, optional `decision_code`, `created_at`, optional `reviewed_at` | Tracks business review separately from contact verification and account authentication. Use business details and verified contact status. Exclude national IDs, passports, and biometric data. |

The draft uses pre-tax subtotals and calculates `total_minor = subtotal_minor - discount_minor + tax_minor`. Order amounts are the sums of the corresponding item amounts. Allocate order-wide discounts to items before recording totals. Confirm the tax and rounding convention before creating migrations.

Use the [order lifecycle](../../product/business-requirements.md#order-lifecycle) for transitions and actor permissions. Constrain order status to `submitted`, `preparing`, `ready`, `completed`, `cancelled`, `rejected`, or `uncollected`. Use the timestamp of the single transition to `ready` in `txn.order_status_events` to calculate the pickup deadline. Reissue never extends it.

## System and identity

| Table | Columns | Rules and purpose |
|---|---|---|
| `sys.users` | `user_id`, `display_name`, `status`, `created_at`, `updated_at` | Represents a sign-in account. Each ordering customer has a platform-wide profile in `mst.customers`. |
| `sys.user_identities` | `user_identity_id`, `user_id`, `issuer`, `subject`, `created_at` | Unique `(issuer, subject)`. The issuer distinguishes the chosen Cognito customer, merchant, and administrator pools. Resolve linked Google and Apple sign-ins to the same account within the relevant pool. Keep customer, merchant, and administrator identities separate. |
| `sys.roles` | `role_id`, `role_code`, `scope_type`, `name` | Unique `role_code`. Scope is `platform`, `merchant`, or `branch`. Start with application-defined permissions for each role. |
| `sys.user_role_assignments` | `user_role_assignment_id`, `user_id`, `role_id`, `scope_type`, optional `merchant_id`, optional `branch_id`, `created_at` | Platform uses neither ID, merchant uses merchant only, and branch uses both. Enforce the column combinations with a check. Add a partial unique index per scope to prevent duplicate assignments. Validate the role scope and branch ownership on writes. |
| `sys.outbox_messages` | `outbox_message_id`, `event_type`, `aggregate_type`, `aggregate_id`, `payload` jsonb, `available_at`, optional `lease_token`, optional `lease_expires_at`, optional `published_at`, `attempt_count`, `created_at` | Written with the business change. Workers claim messages for publication to SNS and update them only while their lease token is current. Publish a stable event ID in the envelope and reuse it on every retry. For internal events, use the outbox row ID with a stable producer namespace. |
| `sys.inbox_messages` | Composite key `(consumer_name, producer_name, event_id)` using text columns, plus `processed_at` | Records successful handling per logical consumer. Instances of the same handler share a consumer name. Separate handlers process the same event independently. |
| `sys.job_runs` | `job_run_id`, `job_name`, `status`, `started_at`, optional `finished_at`, optional `error_code` | Operational job history. |
| `sys.audit_events` | `audit_event_id`, optional `actor_user_id`, optional `merchant_id`, `action`, `entity_type`, `entity_key` text, `details` jsonb, `occurred_at` | Append-only history for security and administrative changes, such as granting a branch role. A text entity key supports both generated IDs and named settings. Record order status changes in `txn.order_status_events`. |

Cognito separates the customer, merchant, and administrator pools. Administrators sign in through [AWS IAM Identity Center](../../adr/004-admin-portal-sso.md) with MFA enforced at the identity source. Use the [customer and merchant account rules](../../product/business-requirements.md#customer-and-merchant-accounts). Cognito handles passwords and OTPs. Store the verified account mapping in `sys.user_identities` and keep passwords and OTPs out of application tables. Use the identity provider as the source for contact details and verification status. Enforce uniqueness for each supplied email and mobile number within its pool. Keep the existing account mapping when registration conflicts. Customers and merchants require a verified email or mobile number. Reuse that contact for merchant onboarding. AWS IAM Identity Center requires an administrator email address. Human verification is separate from authentication. Registration and OTP requests are proposed challenge points. The provider and exact policy remain open. Store temporary session and rate-limit state in Redis. Keep pickup credentials durable in PostgreSQL and keep their secrets out of logs and audit payloads.

Use the [merchant role matrix](../../product/business-requirements.md#merchant-and-branch-permissions) for merchant owners, branch managers, and branch staff. Map merchant owners to merchant scope and branch managers and staff to branch scope.

### Order events

Record each status change in `txn.order_status_events`. When another component needs to react, write the corresponding event to `sys.outbox_messages` in the same transaction. The worker publishes committed events to SNS for delivery to SQS consumers.

The success path maps submission to `order_submitted`, preparation to `order_preparing`, readiness to `order_ready`, and verified pickup to `order_completed`. For exceptions, use `order_cancelled`, `order_rejected`, and `order_uncollected` when subscribers need them. A checkout retry or repeated pickup scan must not create a second event for the same change.

### Transactional inbox processing

Standard SQS queues can deliver the same message more than once. Deduplicate by logical consumer, producer, and event ID from the envelope. A second publication of the same event can have a different SQS message ID. [Amazon SQS at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)

1. Begin a database transaction and insert the inbox key with `on conflict do nothing returning event_id`.
2. If the insert succeeds, apply the consumer's database changes and write any resulting outbox messages in the same transaction. A failure rolls back both the inbox entry and the changes.
3. Delete the message from SQS after the database transaction commits. If the key already exists, skip the handler and delete the duplicate. If the commit succeeds but deletion fails, a later delivery follows the same duplicate path.

For example, a consumer receiving `order_ready` can write a notification request to the outbox as part of its inbox transaction. The inbox protects the database changes. External delivery uses the provider's idempotency support where available.

Keep inbox rows through the supported replay window, including dead-letter queue redrive. Expire them in batches using `processed_at`. If an older replay is required, verify that the handler can safely reapply the event before redriving it.

## Write rules without foreign keys

For checkout, follow the [shared transaction decision](../../adr/003-checkout-transaction.md). The infrastructure coordinator enlists the `sys` context in the `txn` transaction on the same writer connection before either context saves changes.

1. **Checkout.** Resolve the required `customer_id` from the authenticated customer account. Validate the branch, variants, and modifiers in the merchant's scope. Calculate the price from the branch menu. Save the order, items, modifiers, initial status event, and any outbox message in one transaction. On a retry, verify the order belongs to the authenticated customer and match the request hash before returning it. Coordinate intake changes and checkout on the same branch row. Check merchant and branch activity and `accepts_orders` before creating a new order. A retry of a committed order still returns that order after intake pauses.
2. **Order access and status.** Customers can access only orders linked to their own profile across merchants. Staff access orders only within their authorized merchant and branch and receive the customer fields needed for fulfillment. Update an order from the expected current status and write its status event in the same transaction.
3. **Pickup and publication.** Redeem a valid, unexpired pickup credential only for a ready order at the authorized branch. Mark it used, complete the order, and append the status event atomically. For publication, check the merchant's current catalog revision and apply the validated draft and publication state in one transaction.
4. **Retirement and deletion.** Keep referenced IDs immutable and retire business master records through deactivation. Coordinate any permanent purge with dependent data and retention rules. Route imports and admin writes through the same validation or validate staged rows before they enter live tables.
5. **Reconciliation.** Periodically check branch ownership on orders, registered customer links, and parent links for items, pickup credentials, and import files. Alert on discrepancies so the responsible write path can be corrected.

## Starting indexes and growth plan

| Query | Starting index |
|---|---|
| Branch order history | `txn.orders (merchant_id, branch_id, created_at desc, order_id desc)` |
| Registered customer order history across merchants | `txn.orders (customer_id, created_at desc, order_id desc)` |
| Order details | The unique key on `txn.order_items (order_id, line_number)` and an index on `txn.order_item_modifiers (order_item_id)` |
| Order timeline | `txn.order_status_events (order_id, occurred_at, order_status_event_id)` |
| QR credential lookup | Unique indexes on merchant `public_code` and pickup `public_id`. Index pickup credentials by `order_id` for revocation and reissue. |
| Catalog import history | `txn.catalog_imports (merchant_id, created_at desc, catalog_import_id desc)` and `txn.catalog_import_files (catalog_import_id)` |
| Pending outbox work | `sys.outbox_messages (available_at, outbox_message_id)` where `published_at is null` |
| Inbox deduplication and cleanup | The composite primary key on `sys.inbox_messages` for deduplication and an index on `processed_at` for batched retention cleanup |

Use cursor pagination for branch and customer histories with `(created_at, order_id)`. Index the active branch queue on `(merchant_id, branch_id, created_at, order_id)` for orders in `submitted`, `preparing`, or `ready`. Load-test checkout, pickup redemption, and the branch queue using peak write concurrency and representative retained history. Measure p95 latency and throughput.

Start with unpartitioned orders so order-number and idempotency uniqueness are straightforward. Consider date partitions first for append-only operational tables when retention and measured volume justify them. PostgreSQL requires a partitioned table's primary and unique keys to include its partition key, so review deduplication keys before partitioning a table. [PostgreSQL table partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)

## Decisions before migrations

Use the [open business decisions](../../product/business-requirements.md#open-business-decisions) to review the following dependencies before finalizing the initial migration.

| Decisions | Design impact |
| --- | --- |
| BD-01, BD-11 | Launch categories, business verification, initial owner approval, remaining administrative permissions, and audit coverage. |
| BD-03, BD-04 | Branch menus, operating hours, temporary closures, availability, prices, currencies, taxes, and rounding. |
| BD-09 | Customer notification channels and delayed status updates. |
| BD-12 | Reporting definitions and whether existing order and status history can support the selected measures. |
| BD-14 | Retention for orders, catalog uploads, audit events, and replayable messages. |
| BD-15 | Whether stock, promotions, or customer notifications require additional tables. |

## Project references

- [Merchant and customer verification](https://chatgpt.com/c/6b1e11d4-504c-83ec-a471-06e8307a89a4)
- [Business categories and catalog entry](https://chatgpt.com/c/6b1e0698-ea30-83ec-8ee5-3f872fa00667)
- [System architecture discussion](https://chatgpt.com/c/6b1d62b2-b3e4-83ec-9fc0-0d140bc9fcc4)
- [Version 1 product scope](../../product/product-scope.md)
