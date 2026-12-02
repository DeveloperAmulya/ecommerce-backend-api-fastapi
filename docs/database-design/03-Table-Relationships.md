# Database Tables Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-DBT-001  
**Version:** 1.0  
**Status:** Draft for Review  

---

# 1. Introduction

## 1.1 Purpose

This document identifies the proposed database tables required to support the E-Commerce Backend API.

It describes the purpose of each table, its important columns, ownership and relationships.

The database tables are organized according to microservice ownership.

## 1.2 Database Standards

The following conventions are proposed:

- Primary keys: UUID.
- Table names: lowercase snake_case.
- Column names: lowercase snake_case.
- Timestamp fields: `TIMESTAMPTZ`.
- Currency: INR.
- Monetary values: `NUMERIC`, not floating-point types.
- Boolean fields: `BOOLEAN`.
- Structured provider payloads: `JSONB`, where justified.
- Status fields: constrained values, with a consistent application-level enum or database constraint.
- Database migrations: Alembic.

Common columns may include:

- `id`
- `created_at`
- `updated_at`

These columns should be included only where appropriate for the table's lifecycle and audit requirements.

# 2. Authentication Database – auth_db

Purpose: Manage authentication credentials, roles, tokens and authentication sessions.

## 2.1 users_credentials

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | User Service identifier |
| email | VARCHAR(255) | Login email |
| password_hash | VARCHAR(255) | Hashed password |
| is_active | BOOLEAN | Account activation status |
| is_verified | BOOLEAN | Email verification status |
| created_at | TIMESTAMPTZ | Record creation time |
| updated_at | TIMESTAMPTZ | Last update time |

## 2.2 roles

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(50) | Role name |
| description | TEXT | Role description |
| created_at | TIMESTAMPTZ | Creation time |

## 2.3 user_roles

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Authentication user identifier |
| role_id | UUID | Role identifier |
| created_at | TIMESTAMPTZ | Assignment time |

## 2.4 refresh_tokens

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Authentication user identifier |
| token_hash | VARCHAR(255) | Hashed refresh token |
| expires_at | TIMESTAMPTZ | Expiration time |
| revoked_at | TIMESTAMPTZ | Revocation time |
| created_at | TIMESTAMPTZ | Creation time |

## 2.5 authentication_sessions

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Authentication user identifier |
| session_status | VARCHAR(30) | Session status |
| ip_address | INET | Optional client IP |
| user_agent | TEXT | Client information |
| expires_at | TIMESTAMPTZ | Expiration |
| created_at | TIMESTAMPTZ | Creation time |

# 3. User Database – user_db

Purpose: Manage customer profiles and delivery addresses.

## 3.1 customer_profiles

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| auth_user_id | UUID | Authentication Service user identifier |
| first_name | VARCHAR(100) | Customer first name |
| last_name | VARCHAR(100) | Customer last name |
| phone_number | VARCHAR(20) | Contact number |
| date_of_birth | DATE | Optional date of birth |
| profile_status | VARCHAR(30) | Profile status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 3.2 customer_addresses

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | Customer profile identifier |
| address_line_1 | VARCHAR(255) | Address line 1 |
| address_line_2 | VARCHAR(255) | Address line 2 |
| city | VARCHAR(100) | City |
| state | VARCHAR(100) | State |
| postal_code | VARCHAR(15) | Postal code |
| country | VARCHAR(100) | Country |
| address_type | VARCHAR(30) | Home, office or other |
| is_default | BOOLEAN | Default address indicator |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

# 4. Catalog Database – catalog_db

Purpose: Manage products, categories and product images.

## 4.1 categories

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| parent_category_id | UUID | Optional parent category |
| name | VARCHAR(150) | Category name |
| slug | VARCHAR(180) | URL-friendly identifier |
| description | TEXT | Category description |
| is_active | BOOLEAN | Active status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 4.2 products

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| category_id | UUID | Category identifier |
| sku | VARCHAR(100) | Stock keeping unit |
| name | VARCHAR(255) | Product name |
| slug | VARCHAR(255) | Product URL identifier |
| description | TEXT | Product description |
| brand | VARCHAR(150) | Brand |
| base_price | NUMERIC(12,2) | Proposed catalog price |
| is_active | BOOLEAN | Product availability |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

The final ownership and meaning of `base_price` must be reconciled with Pricing Service. It must not create competing authoritative prices.

## 4.3 product_images

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| product_id | UUID | Product identifier |
| image_url | TEXT | Image location |
| alt_text | VARCHAR(255) | Alternative image text |
| display_order | INTEGER | Display position |
| is_primary | BOOLEAN | Primary image indicator |
| created_at | TIMESTAMPTZ | Creation time |

# 5. Inventory Database – inventory_db

Purpose: Manage available stock, stock reservations and inventory movements.

## 5.1 inventory_items

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| product_id | UUID | Catalog product identifier |
| available_quantity | INTEGER | Available stock |
| reserved_quantity | INTEGER | Reserved stock |
| reorder_level | INTEGER | Reorder threshold |
| updated_at | TIMESTAMPTZ | Last update |

## 5.2 stock_reservations

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Order identifier |
| product_id | UUID | Product identifier |
| quantity | INTEGER | Reserved quantity |
| reservation_status | VARCHAR(30) | Reservation status |
| expires_at | TIMESTAMPTZ | Reservation expiry |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 5.3 stock_movements

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| product_id | UUID | Product identifier |
| movement_type | VARCHAR(30) | Stock movement type |
| quantity | INTEGER | Movement quantity |
| reference_id | UUID | Related business reference |
| reason | TEXT | Movement reason |
| created_at | TIMESTAMPTZ | Movement time |

# 6. Cart Database – cart_db

Purpose: Maintain active shopping carts and their items.

## 6.1 carts

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | Customer identifier |
| cart_status | VARCHAR(30) | Cart status |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 6.2 cart_items

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| cart_id | UUID | Cart identifier |
| product_id | UUID | Product identifier |
| quantity | INTEGER | Requested quantity |
| added_at | TIMESTAMPTZ | Addition time |
| updated_at | TIMESTAMPTZ | Last update |

# 7. Wishlist Database – wishlist_db

## 7.1 wishlists

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | Customer identifier |
| name | VARCHAR(100) | Wishlist name |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 7.2 wishlist_items

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| wishlist_id | UUID | Wishlist identifier |
| product_id | UUID | Product identifier |
| added_at | TIMESTAMPTZ | Addition time |

# 8. Order Database – order_db

Purpose: Maintain customer orders and order history.

## 8.1 orders

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| order_number | VARCHAR(50) | Human-readable order number |
| customer_id | UUID | Customer identifier |
| order_status | VARCHAR(40) | Order status |
| subtotal | NUMERIC(12,2) | Item subtotal |
| discount_amount | NUMERIC(12,2) | Discount amount |
| tax_amount | NUMERIC(12,2) | GST amount |
| shipping_amount | NUMERIC(12,2) | Shipping amount |
| total_amount | NUMERIC(12,2) | Final order total |
| currency | CHAR(3) | INR |
| shipping_address_snapshot | JSONB | Address snapshot at order time |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 8.2 order_items

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Order identifier |
| product_id | UUID | Catalog product identifier |
| product_name_snapshot | VARCHAR(255) | Product name at purchase |
| sku_snapshot | VARCHAR(100) | SKU at purchase |
| quantity | INTEGER | Purchased quantity |
| unit_price | NUMERIC(12,2) | Unit price snapshot |
| tax_amount | NUMERIC(12,2) | Item tax amount |
| discount_amount | NUMERIC(12,2) | Item discount |
| line_total | NUMERIC(12,2) | Item line total |
| created_at | TIMESTAMPTZ | Creation time |

## 8.3 order_status_history

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Order identifier |
| previous_status | VARCHAR(40) | Previous status |
| new_status | VARCHAR(40) | New status |
| changed_by | UUID | Actor identifier |
| reason | TEXT | Change reason |
| created_at | TIMESTAMPTZ | Change time |

# 9. Payment Database – payment_db

Purpose: Manage payment attempts, provider events, refunds and reconciliation.

## 9.1 payments

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Order identifier |
| customer_id | UUID | Customer identifier |
| provider | VARCHAR(50) | Razorpay |
| provider_order_id | VARCHAR(150) | Provider order identifier |
| provider_payment_id | VARCHAR(150) | Provider payment identifier |
| amount | NUMERIC(12,2) | Payment amount |
| currency | CHAR(3) | INR |
| payment_status | VARCHAR(30) | Payment status |
| captured_at | TIMESTAMPTZ | Capture time |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 9.2 payment_attempts

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Payment identifier |
| attempt_number | INTEGER | Attempt sequence |
| provider_payment_id | VARCHAR(150) | Provider payment identifier |
| amount | NUMERIC(12,2) | Attempt amount |
| attempt_status | VARCHAR(30) | Attempt status |
| failure_code | VARCHAR(100) | Provider failure code |
| failure_description | TEXT | Failure description |
| created_at | TIMESTAMPTZ | Attempt time |

## 9.3 payment_provider_events

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| provider_event_id | VARCHAR(150) | Unique provider event identifier |
| event_type | VARCHAR(100) | Webhook event type |
| payload | JSONB | Verified event payload |
| signature_verified | BOOLEAN | Signature verification result |
| processing_status | VARCHAR(30) | Processing status |
| received_at | TIMESTAMPTZ | Received time |
| processed_at | TIMESTAMPTZ | Processed time |

## 9.4 refunds

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Payment identifier |
| provider_refund_id | VARCHAR(150) | Provider refund identifier |
| refund_amount | NUMERIC(12,2) | Refund amount |
| refund_reason | TEXT | Refund reason |
| refund_status | VARCHAR(30) | Refund status |
| approved_by | UUID | Administrator identifier |
| created_at | TIMESTAMPTZ | Creation time |
| updated_at | TIMESTAMPTZ | Last update |

## 9.5 payment_idempotency_records

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| idempotency_key | VARCHAR(255) | Unique idempotency key |
| operation_type | VARCHAR(50) | Operation type |
| request_hash | VARCHAR(128) | Request fingerprint |
| response_data | JSONB | Stored response reference/data |
| created_at | TIMESTAMPTZ | Creation time |
| expires_at | TIMESTAMPTZ | Retention expiry |

## 9.6 payment_reconciliations

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| reconciliation_type | VARCHAR(50) | Reconciliation type |
| reconciliation_status | VARCHAR(30) | Execution status |
| started_at | TIMESTAMPTZ | Start time |
| completed_at | TIMESTAMPTZ | Completion time |
| summary | JSONB | Reconciliation summary |

## 9.7 payment_audit_logs

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Payment identifier |
| action | VARCHAR(100) | Action performed |
| old_status | VARCHAR(30) | Previous status |
| new_status | VARCHAR(30) | New status |
| actor_id | UUID | Actor identifier |
| metadata | JSONB | Safe audit metadata |
| created_at | TIMESTAMPTZ | Event time |

# 10. Pricing Database – pricing_db

Proposed tables:

- `price_rules`
- `product_prices`
- `tax_rules`
- `shipping_rules`

These tables manage pricing configuration, GST rules and shipping charges.

The final ownership of product price and tax configuration must be aligned with the approved pricing requirements.

# 11. Promotion Database – promotion_db

Proposed tables:

- `coupons`
- `coupon_rules`
- `coupon_redemptions`

These tables manage coupon configuration, eligibility rules and customer redemption history.

# 12. Review Database – review_db

Proposed tables:

- `product_reviews`
- `review_images`
- `review_moderation_history`

These tables manage product ratings, customer feedback and moderation records.

# 13. Return Database – return_db

Proposed tables:

- `return_requests`
- `return_items`
- `return_status_history`

These tables manage customer return requests and return lifecycle history.

Refund financial records remain owned by Payment Service. Return Service coordinates the business request and calls Payment Service through its API when a refund is approved.

# 14. Notification Database – notification_db

Proposed tables:

- `notifications`
- `notification_templates`
- `notification_delivery_attempts`

These tables manage notification content references, delivery attempts and delivery status.

# 15. Important Database Design Notes

1. Cross-service identifiers are logical references, not cross-database foreign keys.
2. Service-owned tables must be migrated by their owning service.
3. Product and price ownership must not be duplicated.
4. Order items should retain purchase-time snapshots.
5. Payment records must never contain card numbers, CVV, PIN or OTP.
6. Provider payloads must be minimized and sanitized before persistence.
7. All monetary calculations must use precise decimal types.
8. Unique constraints and idempotency rules must protect critical operations.
9. Table structures must be reviewed against the approved user stories before implementation.

**Document Status:** Draft for Review  
**Approval:** Pending