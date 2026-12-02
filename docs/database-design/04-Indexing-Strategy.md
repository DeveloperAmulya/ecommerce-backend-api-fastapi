# Database Indexing Strategy

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-DBI-001  
**Version:** 1.0  
**Status:** Draft for Review  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the database indexing strategy for the E-Commerce Backend API.

Indexes will be designed to improve query performance for frequently accessed data, filtering, sorting, joins and transactional operations.

## 1.2 Scope

This document covers:

- PostgreSQL indexing fundamentals.
- Index selection guidelines.
- Primary key and unique indexes.
- Single-column indexes.
- Composite indexes.
- Partial indexes.
- Foreign key indexing considerations.
- Service-level indexing recommendations.
- Index maintenance.
- Query performance analysis.

# 2. Indexing Objectives

The indexing strategy aims to:

1. Reduce unnecessary full table scans.
2. Improve frequently executed SELECT queries.
3. Improve join performance.
4. Support filtering and sorting.
5. Improve customer order retrieval.
6. Improve product catalog search and filtering.
7. Support payment lookup and reconciliation.
8. Maintain efficient inventory operations.
9. Avoid unnecessary indexes that increase write overhead.
10. Support predictable query performance as data grows.

# 3. PostgreSQL Index Types

## 3.1 B-Tree Index

B-Tree is the default PostgreSQL index type.

It is suitable for:

- Equality comparisons.
- Range comparisons.
- Sorting.
- Greater-than and less-than operations.
- Frequently queried identifiers.

Example:

```sql
CREATE INDEX ix_products_category_id
ON products(category_id);
```

## 3.2 Unique Index

Unique indexes prevent duplicate values and support efficient lookups.

Example:

```sql
CREATE UNIQUE INDEX uq_products_sku
ON products(sku);
```

A table-level UNIQUE constraint is often preferable when the uniqueness rule is part of the data model. PostgreSQL creates a supporting unique index for that constraint.

## 3.3 Composite Index

A composite index contains multiple columns.

It is useful when queries frequently filter using the same combination of columns.

Example:

```sql
CREATE INDEX ix_orders_customer_created_at
ON orders(customer_id, created_at DESC);
```

This can support queries that filter by customer and sort by order creation time.

Column order must reflect actual query patterns.

## 3.4 Partial Index

A partial index indexes only rows that satisfy a condition.

Example:

```sql
CREATE INDEX ix_products_active
ON products(category_id)
WHERE is_active = TRUE;
```

Partial indexes can reduce index size when queries consistently target a subset of rows.

## 3.5 GIN Index

GIN indexes are suitable for certain multi-valued and JSONB search operations.

Example:

```sql
CREATE INDEX ix_payment_provider_events_payload
ON payment_provider_events
USING GIN (payload);
```

A JSONB index should only be created when actual query requirements justify it.

## 3.6 BRIN Index

BRIN indexes can be useful for very large tables where indexed values correlate with physical row order, such as append-heavy timestamp data.

They should be introduced only after measuring the table size and query pattern.

# 4. Indexing Principles

1. Primary keys should be defined for all tables.
2. Unique business identifiers should have unique constraints.
3. Frequently filtered columns should be evaluated for indexing.
4. Frequently joined foreign key columns should be evaluated for indexing.
5. Composite indexes should match real query patterns.
6. Avoid indexing every column.
7. Avoid duplicate or redundant indexes.
8. Consider write overhead before adding indexes.
9. Review query execution plans before optimizing.
10. Measure index effectiveness after implementation.

# 5. Primary Key and Unique Indexes

PostgreSQL automatically creates an index for primary key and unique constraints.

Examples:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    sku VARCHAR(100) NOT NULL UNIQUE
);
```

This provides:

- A primary key index on `id`.
- A unique index on `sku`.

Do not create duplicate indexes on the same columns without a specific reason.

# 6. Proposed Service-Level Indexes

The following indexes are initial candidates. They must be validated using actual application queries and representative data.

## 6.1 Authentication Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| users_credentials | email | UNIQUE | Login lookup |
| users_credentials | user_id | B-Tree | Find credential by user |
| user_roles | user_id, role_id | UNIQUE composite | Prevent duplicate role assignment |
| user_roles | role_id | B-Tree | Find users by role |
| refresh_tokens | user_id | B-Tree | Find user tokens |
| refresh_tokens | expires_at | B-Tree | Token expiry cleanup |
| authentication_sessions | user_id | B-Tree | Session lookup |

## 6.2 User Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| customer_profiles | auth_user_id | UNIQUE | Find profile by auth identifier |
| customer_addresses | customer_id | B-Tree | Retrieve customer addresses |
| customer_addresses | customer_id, is_default | Partial / composite candidate | Find default address |

The default-address rule may require a partial unique index if the business rule allows only one default address per customer.

## 6.3 Catalog Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| products | sku | UNIQUE | SKU lookup |
| products | slug | UNIQUE | Product URL lookup |
| products | category_id | B-Tree | Filter by category |
| products | category_id, is_active | Composite | Active products by category |
| products | created_at | B-Tree | Newest product sorting |
| categories | slug | UNIQUE | Category lookup |
| categories | parent_category_id | B-Tree | Hierarchical category lookup |
| product_images | product_id | B-Tree | Retrieve product images |

Text search requirements may later justify PostgreSQL full-text search or trigram indexes. These should be selected after defining the product search behavior.

## 6.4 Inventory Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| inventory_items | product_id | UNIQUE | Product stock lookup |
| stock_reservations | order_id | B-Tree | Find order reservations |
| stock_reservations | product_id | B-Tree | Find reservations by product |
| stock_reservations | reservation_status, expires_at | Composite | Find expiring reservations |
| stock_movements | product_id, created_at | Composite | Stock movement history |

## 6.5 Cart Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| carts | customer_id | B-Tree | Customer cart lookup |
| cart_items | cart_id, product_id | UNIQUE composite | Prevent duplicate product entries in a cart |
| cart_items | product_id | B-Tree | Product reference lookup |

## 6.6 Wishlist Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| wishlists | customer_id | B-Tree | Customer wishlist lookup |
| wishlist_items | wishlist_id, product_id | UNIQUE composite | Prevent duplicate wishlist products |
| wishlist_items | product_id | B-Tree | Product reference lookup |

## 6.7 Order Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| orders | order_number | UNIQUE | Order number lookup |
| orders | customer_id | B-Tree | Customer order history |
| orders | order_status | B-Tree candidate | Status filtering |
| orders | customer_id, created_at DESC | Composite | Customer order history sorting |
| orders | created_at | B-Tree | Date-based reporting |
| order_items | order_id | B-Tree | Retrieve order items |
| order_items | product_id | B-Tree | Product order history |
| order_status_history | order_id, created_at | Composite | Order status history |

The order status index should be retained only if measured queries benefit from it.

## 6.8 Payment Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| payments | order_id | B-Tree | Payment lookup by order |
| payments | provider_order_id | UNIQUE where applicable | Provider order lookup |
| payments | provider_payment_id | UNIQUE where applicable | Provider payment lookup |
| payments | payment_status, created_at | Composite | Unresolved payment searches |
| payment_attempts | payment_id, attempt_number | UNIQUE composite | Unique attempt sequence |
| payment_provider_events | provider_event_id | UNIQUE | Webhook deduplication |
| refunds | payment_id | B-Tree | Payment refund lookup |
| refunds | provider_refund_id | UNIQUE where present | Provider refund lookup |
| payment_idempotency_records | idempotency_key | UNIQUE | Prevent duplicate operations |
| payment_reconciliation_items | reconciliation_id | B-Tree | Reconciliation item lookup |
| payment_audit_logs | payment_id, created_at | Composite | Payment audit history |

For nullable provider identifiers, uniqueness must be designed carefully. A partial unique index can be used where appropriate.

## 6.9 Pricing Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| product_prices | product_id | B-Tree | Product price lookup |
| product_prices | product_id, effective_from | Composite | Effective price lookup |
| tax_rules | tax_code | UNIQUE | Tax code lookup |
| shipping_rules | is_active | B-Tree candidate | Active shipping rules |

## 6.10 Promotion Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| coupons | code | UNIQUE | Coupon lookup |
| coupons | is_active, valid_from, valid_until | Composite candidate | Coupon eligibility |
| coupon_redemptions | coupon_id, customer_id | Composite | Customer redemption lookup |
| coupon_redemptions | order_id | UNIQUE where business rules permit | Prevent duplicate redemption for an order |

## 6.11 Review Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| product_reviews | product_id, review_status | Composite | Product reviews |
| product_reviews | customer_id | B-Tree | Customer reviews |
| product_reviews | product_id, customer_id | UNIQUE if one-review-per-customer rule applies | Duplicate review prevention |
| review_images | review_id | B-Tree | Review image lookup |

## 6.12 Return Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| return_requests | order_id | B-Tree | Order return lookup |
| return_requests | customer_id, requested_at DESC | Composite | Customer return history |
| return_requests | return_status | B-Tree candidate | Return status filtering |
| return_items | return_request_id | B-Tree | Return item lookup |
| return_status_history | return_request_id, created_at | Composite | Return history |

## 6.13 Notification Database

| Table | Column(s) | Index Type | Purpose |
|---|---|---|---|
| notifications | recipient_id, created_at DESC | Composite | Recipient notification history |
| notifications | notification_status, created_at | Composite | Pending notification lookup |
| notification_delivery_attempts | notification_id | B-Tree | Delivery attempt lookup |
| notification_templates | template_name, channel | UNIQUE composite | Template lookup |

# 7. Foreign Key Indexing

PostgreSQL automatically creates indexes for primary key and unique constraints.

However, PostgreSQL does not automatically create an index on the referencing side of every foreign key.

Therefore, foreign key columns should be evaluated for indexing.

Examples:

- `order_items.order_id`
- `customer_addresses.customer_id`
- `product_images.product_id`
- `cart_items.cart_id`
- `payment_attempts.payment_id`

Indexing decisions should be based on joins, deletion/update operations and actual query workloads.

# 8. Composite Index Design

Composite index column order is important.

Example:

```sql
CREATE INDEX ix_orders_customer_created_at
ON orders(customer_id, created_at DESC);
```

This is useful for a query such as:

```sql
SELECT *
FROM orders
WHERE customer_id = '00000000-0000-0000-0000-000000000001'
ORDER BY created_at DESC
LIMIT 20;
```

The index begins with `customer_id` because that is the equality filter.

# 9. Indexes and Write Performance

Indexes improve many read operations but introduce costs:

- Additional disk storage.
- Additional INSERT processing.
- Additional UPDATE processing.
- Additional DELETE processing.
- Index maintenance overhead.

Only indexes that provide measurable query benefits should be retained.

# 10. Query Performance Analysis

PostgreSQL provides `EXPLAIN` and `EXPLAIN ANALYZE` for query analysis.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = '00000000-0000-0000-0000-000000000001'
ORDER BY created_at DESC;
```

Important plan information:

- Sequential Scan.
- Index Scan.
- Index Only Scan.
- Bitmap Index Scan.
- Nested Loop.
- Hash Join.
- Sort.
- Actual execution time.
- Estimated and actual row counts.

An index scan is not always faster than a sequential scan. PostgreSQL's planner chooses plans based on estimated costs.

# 11. Index Maintenance

The database maintenance process should include:

1. Monitor slow queries.
2. Review query plans.
3. Identify unused and duplicate indexes.
4. Monitor index size.
5. Run appropriate PostgreSQL maintenance.
6. Review index effectiveness after large data changes.
7. Avoid unnecessary index creation during application development.

# 12. Index Implementation Guidelines

1. Create indexes through Alembic migrations.
2. Use descriptive index names.
3. Review indexes during code review.
4. Test indexes using representative data.
5. Measure query performance before and after indexing.
6. Consider concurrent index creation for appropriate production migrations.
7. Do not assume every proposed index must be implemented.

# 13. Conclusion

This strategy establishes an initial indexing plan for all database-owning services.

The final indexes must be selected based on actual API query patterns, representative datasets and PostgreSQL execution plans.

**Document Status:** Draft for Review  
**Approval:** Pending