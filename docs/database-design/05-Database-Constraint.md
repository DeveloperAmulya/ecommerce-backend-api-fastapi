# Database Constraints Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-DBC-001  
**Version:** 1.0  
**Status:** Draft for Review  

---

# 1. Introduction

## 1.1 Purpose

This document defines the database constraints required to maintain data integrity and consistency in the E-Commerce Backend API.

Database constraints prevent invalid data from being stored and protect important business rules at the database level.

## 1.2 Scope

This document covers:

- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- NOT NULL constraints.
- CHECK constraints.
- DEFAULT constraints.
- Referential actions.
- Composite constraints.
- Business validation considerations.
- Constraint naming conventions.

# 2. Objectives

The constraint strategy aims to:

1. Prevent duplicate records.
2. Prevent invalid values.
3. Maintain referential integrity within each service database.
4. Protect financial data consistency.
5. Prevent invalid product quantities.
6. Prevent invalid stock quantities.
7. Maintain valid order and payment records.
8. Enforce required business fields.
9. Protect critical transactional operations.
10. Reduce reliance on application-only validation.

# 3. Primary Key Constraints

A primary key uniquely identifies each row.

Every business table must have a primary key.

Proposed standard:

```sql
id UUID PRIMARY KEY
```

Example:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);
```

Rules:

- Primary key values must be unique.
- Primary key values cannot be NULL.
- A table must have one primary key constraint.
- Primary keys should remain stable throughout the record lifecycle.

# 4. Foreign Key Constraints

Foreign keys maintain relationships between tables within the same service database.

Example:

```sql
CREATE TABLE order_items (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL,

    CONSTRAINT fk_order_items_orders
        FOREIGN KEY (order_id)
        REFERENCES orders(id)
);
```

Rules:

1. The referenced record must exist.
2. A foreign key cannot reference a missing parent record.
3. Foreign keys should be indexed when query patterns or referential actions justify it.
4. Referential actions must be explicitly selected.
5. Cross-service identifiers must not be implemented as cross-database foreign keys.

## 4.1 Referential Actions

Possible actions:

- `ON DELETE RESTRICT`
- `ON DELETE CASCADE`
- `ON DELETE SET NULL`
- `ON UPDATE CASCADE`

Recommended considerations:

| Relationship | Suggested Approach |
|---|---|
| Orders → Order Items | CASCADE may be suitable for controlled dependent cleanup, but financial/order records should normally be retained |
| Customers → Addresses | CASCADE only if permanent deletion is permitted by retention policy |
| Products → Product Images | CASCADE may be suitable for dependent image metadata |
| Payments → Refunds | RESTRICT or retention-oriented handling |
| Carts → Cart Items | CASCADE may be suitable |
| Wishlists → Wishlist Items | CASCADE may be suitable |

The final choice must account for audit, financial retention and soft-delete requirements. Never cascade-delete records that must be retained for financial or audit purposes.

# 5. UNIQUE Constraints

Unique constraints prevent duplicate values.

Examples:

## 5.1 Product SKU

```sql
ALTER TABLE products
ADD CONSTRAINT uq_products_sku UNIQUE (sku);
```

## 5.2 Product Slug

```sql
ALTER TABLE products
ADD CONSTRAINT uq_products_slug UNIQUE (slug);
```

## 5.3 Order Number

```sql
ALTER TABLE orders
ADD CONSTRAINT uq_orders_order_number UNIQUE (order_number);
```

## 5.4 Coupon Code

```sql
ALTER TABLE coupons
ADD CONSTRAINT uq_coupons_code UNIQUE (code);
```

## 5.5 Payment Provider Event

```sql
ALTER TABLE payment_provider_events
ADD CONSTRAINT uq_payment_provider_events_event_id
UNIQUE (provider_event_id);
```

## 5.6 Composite Uniqueness

A composite unique constraint prevents duplicate combinations.

Example:

```sql
ALTER TABLE cart_items
ADD CONSTRAINT uq_cart_items_cart_product
UNIQUE (cart_id, product_id);
```

This prevents the same product from being stored more than once in the same cart.

The application can instead increment the existing item's quantity.

# 6. NOT NULL Constraints

NOT NULL ensures that a required column cannot contain NULL.

Examples:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    sku VARCHAR(100) NOT NULL,
    name VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Proposed required fields:

| Table | Required Columns |
|---|---|
| products | id, sku, name, is_active |
| categories | id, name, slug |
| carts | id, customer_id, cart_status |
| cart_items | id, cart_id, product_id, quantity |
| orders | id, order_number, customer_id, order_status, total_amount, currency |
| order_items | id, order_id, product_id, quantity, unit_price |
| payments | id, order_id, amount, currency, payment_status |
| refunds | id, payment_id, refund_amount, refund_status |

Optional fields should allow NULL only when the business requirement permits it.

# 7. CHECK Constraints

CHECK constraints validate values against defined conditions.

## 7.1 Positive Product Price

```sql
ALTER TABLE products
ADD CONSTRAINT ck_products_base_price_nonnegative
CHECK (base_price >= 0);
```

## 7.2 Positive Cart Quantity

```sql
ALTER TABLE cart_items
ADD CONSTRAINT ck_cart_items_quantity_positive
CHECK (quantity > 0);
```

## 7.3 Positive Order Item Quantity

```sql
ALTER TABLE order_items
ADD CONSTRAINT ck_order_items_quantity_positive
CHECK (quantity > 0);
```

## 7.4 Non-Negative Order Amounts

```sql
ALTER TABLE orders
ADD CONSTRAINT ck_orders_total_amount_nonnegative
CHECK (total_amount >= 0);
```

Additional checks should validate the subtotal, tax, shipping and discount fields individually.

## 7.5 Payment Amount

```sql
ALTER TABLE payments
ADD CONSTRAINT ck_payments_amount_positive
CHECK (amount > 0);
```

## 7.6 Refund Amount

```sql
ALTER TABLE refunds
ADD CONSTRAINT ck_refunds_amount_positive
CHECK (refund_amount > 0);
```

A CHECK constraint on an individual refund row cannot ensure that the sum of all refunds does not exceed the captured payment amount. That rule requires transactional application logic and concurrency-safe database operations.

## 7.7 Product Rating

```sql
ALTER TABLE product_reviews
ADD CONSTRAINT ck_product_reviews_rating_range
CHECK (rating BETWEEN 1 AND 5);
```

## 7.8 Stock Quantities

```sql
ALTER TABLE inventory_items
ADD CONSTRAINT ck_inventory_available_quantity_nonnegative
CHECK (available_quantity >= 0);

ALTER TABLE inventory_items
ADD CONSTRAINT ck_inventory_reserved_quantity_nonnegative
CHECK (reserved_quantity >= 0);
```

If the business rule requires reserved stock not to exceed total stock, that rule should be represented through an appropriate model and transaction-safe stock update logic. Do not assume `available_quantity + reserved_quantity` is always sufficient without defining total-stock ownership.

# 8. DEFAULT Constraints

DEFAULT values are used when an INSERT statement does not provide a value for a column.

Examples:

```sql
is_active BOOLEAN NOT NULL DEFAULT TRUE
```

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
```

```sql
currency CHAR(3) NOT NULL DEFAULT 'INR'
```

```sql
available_quantity INTEGER NOT NULL DEFAULT 0
```

Default values must reflect approved business requirements.

# 9. Composite Constraints

Composite constraints apply rules across multiple columns.

Examples:

## 9.1 Cart Item Uniqueness

```sql
UNIQUE (cart_id, product_id)
```

## 9.2 Wishlist Item Uniqueness

```sql
UNIQUE (wishlist_id, product_id)
```

## 9.3 User Role Uniqueness

```sql
UNIQUE (user_id, role_id)
```

## 9.4 Payment Attempt Number

```sql
UNIQUE (payment_id, attempt_number)
```

## 9.5 Notification Template Uniqueness

```sql
UNIQUE (template_name, channel)
```

# 10. Status Constraints

Status columns must accept only approved values.

Example:

```sql
ALTER TABLE payments
ADD CONSTRAINT ck_payments_status
CHECK (
    payment_status IN (
        'INITIATED',
        'PENDING',
        'AUTHORIZED',
        'CAPTURED',
        'FAILED',
        'CANCELLED',
        'EXPIRED',
        'UNKNOWN'
    )
);
```

Refund status:

```sql
ALTER TABLE refunds
ADD CONSTRAINT ck_refunds_status
CHECK (
    refund_status IN (
        'PENDING',
        'PROCESSING',
        'SUCCEEDED',
        'FAILED',
        'UNKNOWN',
        'CANCELLED'
    )
);
```

Order status values must match the approved Order Management Epic. The payment status list must match the finalized payment rules.

Status transition rules cannot be fully enforced by a simple CHECK constraint. They require service-level transition validation and transactional updates.

# 11. Service-Level Constraint Requirements

## 11.1 Authentication Database

- Email must be unique according to the approved normalization policy.
- Password hash must be required.
- Role names must be unique.
- A user-role combination must not be duplicated.
- Refresh token hashes must be unique.
- Expiry timestamps must be valid.

## 11.2 User Database

- Customer profile must have a valid identifier.
- Authentication user reference must be unique if one profile per auth user is required.
- Address customer identifier must be required.
- Required address fields must not be NULL.
- Only one default address per customer should be allowed if that is the approved rule.

## 11.3 Catalog Database

- SKU must be unique.
- Product slug must be unique.
- Category slug must be unique.
- Product name must be required.
- Product price must not be negative if stored in Catalog.
- Product image must reference an existing product.
- Category parent reference must be valid.

## 11.4 Inventory Database

- Product identifier must be unique in inventory_items if one centralized stock record per product is intended.
- Available quantity must not be negative.
- Reserved quantity must not be negative.
- Reservation quantity must be positive.
- Reservation status must use approved values.

## 11.5 Cart Database

- Cart customer reference must be required.
- Cart item quantity must be positive.
- A product should appear only once per cart.
- Cart item must reference an existing cart.

## 11.6 Wishlist Database

- Wishlist customer reference must be required.
- Wishlist item must reference an existing wishlist.
- A product should not be duplicated within the same wishlist.

## 11.7 Order Database

- Order number must be unique.
- Customer identifier must be required.
- Monetary values must be non-negative where applicable.
- Order item quantity must be positive.
- Order item must reference an existing order.
- Currency must be required.
- Order status must use approved values.

## 11.8 Payment Database

- Payment amount must be positive.
- Currency must be required.
- Provider event identifier must be unique.
- Payment attempt sequence must be unique within a payment.
- Idempotency key must be unique within its defined scope.
- Refund amount must be positive.
- Refund totals must not exceed the eligible captured amount.
- Only one captured payment may be applied to an order under the finalized payment rules.
- Payment state transitions must follow approved business rules.

Some payment rules require transaction-safe service logic and cannot be guaranteed by simple row-level constraints alone.

## 11.9 Pricing Database

- Price amounts must be non-negative.
- Tax rates must be within the approved range.
- Effective dates must be valid.
- Shipping thresholds and amounts must be non-negative.

## 11.10 Promotion Database

- Coupon codes must be unique under the agreed case-normalization policy.
- Discount values must be valid for the discount type.
- Validity end time must be later than validity start time.
- Redemption quantities must follow the approved limits.

## 11.11 Review Database

- Rating must be between 1 and 5.
- Review content must follow the approved length rules.
- Duplicate review restrictions must follow the approved user story.
- Review status must use approved values.

## 11.12 Return Database

- Return request must reference an order identifier.
- Return quantity must be positive.
- Return status must use approved values.
- Returned quantity must not exceed the eligible purchased quantity under the approved return policy.

## 11.13 Notification Database

- Notification recipient and channel must be required.
- Delivery attempt number must be valid.
- Notification status must use approved values.
- Template name and channel should be unique together.

# 12. Cross-Service Data Integrity

Because the system uses separate PostgreSQL instances:

- Cross-service foreign keys are not used.
- Each service validates its own data.
- Other services use authenticated APIs to verify referenced records.
- Critical operations must be idempotent.
- Cross-service workflows must define failure and compensation behavior.
- Data consistency must be managed through explicit service coordination.

Example:

When an Order Service creates an order, it must validate the relevant customer, product, pricing and inventory information through the appropriate service workflows.

# 13. Application Validation and Database Validation

Validation must exist at appropriate layers.

| Layer | Responsibility |
|---|---|
| API / Pydantic | Validate request format and field types |
| Service layer | Validate business rules and workflows |
| Database constraints | Enforce persistent data integrity |
| Integration tests | Verify interactions and failure handling |

Application validation does not replace database constraints.

Database constraints do not replace complete business workflow validation.

# 14. Constraint Naming Standards

Use the following naming conventions:

| Constraint | Naming Convention | Example |
|---|---|---|
| Primary Key | pk_table | pk_products |
| Foreign Key | fk_table_reference | fk_order_items_orders |
| Unique | uq_table_column | uq_products_sku |
| Check | ck_table_rule | ck_cart_items_quantity_positive |
| Default | df_table_column | df_products_is_active |

PostgreSQL does not expose DEFAULT constraints in the same way as some other relational database systems; the `df_` name is a documentation convention, not a requirement to create a separately named PostgreSQL constraint.

# 15. Constraint Testing

The QA team must verify:

1. Duplicate primary keys are rejected.
2. Duplicate unique values are rejected.
3. NULL values are rejected in required columns.
4. Invalid foreign keys are rejected.
5. Negative quantities are rejected.
6. Invalid monetary values are rejected.
7. Invalid status values are rejected.
8. Duplicate cart items are rejected.
9. Duplicate wishlist items are rejected.
10. Invalid payment and refund records are rejected.
11. Referential actions behave as designed.
12. Concurrent operations preserve critical business invariants.

# 16. Implementation Guidelines

1. Constraints must be defined in SQLAlchemy models where appropriate.
2. Alembic migrations must create and modify constraints.
3. Constraint names must follow the naming standards.
4. Constraint changes must be reviewed.
5. Destructive constraint changes require impact analysis.
6. Database tests must verify the actual PostgreSQL behavior.
7. Critical financial and inventory rules must be tested under concurrent requests.

# 17. Conclusion

This document establishes the proposed database constraint standards for the E-Commerce Backend API.

It ensures that invalid data is rejected at the database level and that important business rules are supported by appropriate application and transaction logic.

**Document Status:** Draft for Review  
**Approval:** Pending