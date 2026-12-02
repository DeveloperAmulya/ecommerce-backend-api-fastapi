# Entity Relationship Diagram (ERD) Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-ERD-001  
**Version:** 1.0  
**Status:** Draft for Review  

---

# 1. Introduction

## 1.1 Purpose

This document defines the Entity Relationship Diagrams for the E-Commerce Backend API.

The diagrams represent the relationships between the main database entities and their ownership across microservices.

## 1.2 ERD Design Approach

The project uses a microservices architecture with separate PostgreSQL instances for database-owning services.

Therefore, the ERD is divided into service-level diagrams.

A single physical ERD with foreign keys across every microservice database is not used.

Within a service database, normal relational relationships can be enforced using foreign keys.

Across services, identifiers are maintained as logical references and resolved through APIs.

# 2. ERD Notation

| Symbol | Meaning |
|---|---|
| PK | Primary Key |
| FK | Foreign Key |
| UK | Unique Key |
| 1 | One record |
| 0..* | Zero or many records |
| 1..* | One or many records |

# 3. Authentication Service ERD

Main entities:

- users_credentials
- roles
- user_roles
- refresh_tokens
- authentication_sessions

```mermaid
erDiagram
    USERS_CREDENTIALS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned_to
    USERS_CREDENTIALS ||--o{ REFRESH_TOKENS : owns
    USERS_CREDENTIALS ||--o{ AUTHENTICATION_SESSIONS : creates

    USERS_CREDENTIALS {
        uuid id PK
        uuid user_id
        varchar email UK
        varchar password_hash
        boolean is_active
        boolean is_verified
    }

    ROLES {
        uuid id PK
        varchar name UK
        text description
    }

    USER_ROLES {
        uuid id PK
        uuid user_id FK
        uuid role_id FK
    }

    REFRESH_TOKENS {
        uuid id PK
        uuid user_id FK
        varchar token_hash
        timestamptz expires_at
        timestamptz revoked_at
    }

    AUTHENTICATION_SESSIONS {
        uuid id PK
        uuid user_id FK
        varchar session_status
        timestamptz expires_at
    }
```

# 4. User Service ERD

Main entities:

- customer_profiles
- customer_addresses

```mermaid
erDiagram
    CUSTOMER_PROFILES ||--o{ CUSTOMER_ADDRESSES : has

    CUSTOMER_PROFILES {
        uuid id PK
        uuid auth_user_id
        varchar first_name
        varchar last_name
        varchar phone_number
        varchar profile_status
    }

    CUSTOMER_ADDRESSES {
        uuid id PK
        uuid customer_id FK
        varchar address_line_1
        varchar city
        varchar state
        varchar postal_code
        varchar country
        boolean is_default
    }
```

`auth_user_id` is a logical reference to Authentication Service, not a cross-database foreign key.

# 5. Catalog Service ERD

Main entities:

- categories
- products
- product_images

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : contains
    CATEGORIES o|--o{ CATEGORIES : parent_of
    PRODUCTS ||--o{ PRODUCT_IMAGES : has

    CATEGORIES {
        uuid id PK
        uuid parent_category_id FK
        varchar name
        varchar slug UK
        boolean is_active
    }

    PRODUCTS {
        uuid id PK
        uuid category_id FK
        varchar sku UK
        varchar name
        varchar slug UK
        numeric base_price
        boolean is_active
    }

    PRODUCT_IMAGES {
        uuid id PK
        uuid product_id FK
        text image_url
        boolean is_primary
        integer display_order
    }
```

# 6. Inventory Service ERD

Main entities:

- inventory_items
- stock_reservations
- stock_movements

```mermaid
erDiagram
    INVENTORY_ITEMS ||--o{ STOCK_RESERVATIONS : reserved_in
    INVENTORY_ITEMS ||--o{ STOCK_MOVEMENTS : records

    INVENTORY_ITEMS {
        uuid id PK
        uuid product_id
        integer available_quantity
        integer reserved_quantity
        integer reorder_level
    }

    STOCK_RESERVATIONS {
        uuid id PK
        uuid order_id
        uuid product_id
        integer quantity
        varchar reservation_status
        timestamptz expires_at
    }

    STOCK_MOVEMENTS {
        uuid id PK
        uuid product_id
        varchar movement_type
        integer quantity
        uuid reference_id
        text reason
    }
```

`product_id` and `order_id` are logical references to Catalog and Order Services.

# 7. Cart Service ERD

Main entities:

- carts
- cart_items

```mermaid
erDiagram
    CARTS ||--o{ CART_ITEMS : contains

    CARTS {
        uuid id PK
        uuid customer_id
        varchar cart_status
        timestamptz created_at
        timestamptz updated_at
    }

    CART_ITEMS {
        uuid id PK
        uuid cart_id FK
        uuid product_id
        integer quantity
        timestamptz added_at
    }
```

`customer_id` and `product_id` are logical references to other services.

# 8. Wishlist Service ERD

Main entities:

- wishlists
- wishlist_items

```mermaid
erDiagram
    WISHLISTS ||--o{ WISHLIST_ITEMS : contains

    WISHLISTS {
        uuid id PK
        uuid customer_id
        varchar name
        timestamptz created_at
    }

    WISHLIST_ITEMS {
        uuid id PK
        uuid wishlist_id FK
        uuid product_id
        timestamptz added_at
    }
```

# 9. Order Service ERD

Main entities:

- orders
- order_items
- order_status_history

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_STATUS_HISTORY : tracks

    ORDERS {
        uuid id PK
        varchar order_number UK
        uuid customer_id
        varchar order_status
        numeric subtotal
        numeric discount_amount
        numeric tax_amount
        numeric shipping_amount
        numeric total_amount
        char currency
        jsonb shipping_address_snapshot
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id
        varchar product_name_snapshot
        varchar sku_snapshot
        integer quantity
        numeric unit_price
        numeric tax_amount
        numeric discount_amount
        numeric line_total
    }

    ORDER_STATUS_HISTORY {
        uuid id PK
        uuid order_id FK
        varchar previous_status
        varchar new_status
        uuid changed_by
        text reason
    }
```

# 10. Payment Service ERD

Main entities:

- payments
- payment_attempts
- payment_provider_events
- refunds
- payment_idempotency_records
- payment_reconciliations
- payment_audit_logs

```mermaid
erDiagram
    PAYMENTS ||--o{ PAYMENT_ATTEMPTS : has
    PAYMENTS ||--o{ REFUNDS : refunded_by
    PAYMENTS ||--o{ PAYMENT_AUDIT_LOGS : audited_by
    PAYMENT_RECONCILIATIONS ||--o{ PAYMENT_RECONCILIATION_ITEMS : contains

    PAYMENTS {
        uuid id PK
        uuid order_id
        uuid customer_id
        varchar provider
        varchar provider_order_id
        varchar provider_payment_id
        numeric amount
        char currency
        varchar payment_status
    }

    PAYMENT_ATTEMPTS {
        uuid id PK
        uuid payment_id FK
        integer attempt_number
        varchar provider_payment_id
        numeric amount
        varchar attempt_status
    }

    PAYMENT_PROVIDER_EVENTS {
        uuid id PK
        varchar provider_event_id UK
        varchar event_type
        jsonb payload
        boolean signature_verified
        varchar processing_status
    }

    REFUNDS {
        uuid id PK
        uuid payment_id FK
        varchar provider_refund_id
        numeric refund_amount
        varchar refund_status
    }

    PAYMENT_IDEMPOTENCY_RECORDS {
        uuid id PK
        varchar idempotency_key UK
        varchar operation_type
        varchar request_hash
        timestamptz expires_at
    }

    PAYMENT_RECONCILIATIONS {
        uuid id PK
        varchar reconciliation_type
        varchar reconciliation_status
        timestamptz started_at
        timestamptz completed_at
    }

    PAYMENT_RECONCILIATION_ITEMS {
        uuid id PK
        uuid reconciliation_id FK
        uuid payment_id
        varchar result_status
    }

    PAYMENT_AUDIT_LOGS {
        uuid id PK
        uuid payment_id FK
        varchar action
        varchar old_status
        varchar new_status
    }
```

The reconciliation item table is an additional proposed detail to support individual reconciliation results. Its exact structure should be validated during Payment Service design.

# 11. Pricing Service ERD

Proposed entities:

- price_rules
- product_prices
- tax_rules
- shipping_rules

```mermaid
erDiagram
    PRICE_RULES ||--o{ PRODUCT_PRICES : defines

    PRICE_RULES {
        uuid id PK
        varchar rule_name
        boolean is_active
    }

    PRODUCT_PRICES {
        uuid id PK
        uuid product_id
        uuid price_rule_id FK
        numeric amount
        char currency
        timestamptz effective_from
        timestamptz effective_to
    }

    TAX_RULES {
        uuid id PK
        varchar tax_code
        numeric tax_rate
        boolean is_active
    }

    SHIPPING_RULES {
        uuid id PK
        varchar rule_name
        numeric shipping_amount
        numeric free_shipping_threshold
        boolean is_active
    }
```

The relationship between pricing rules and tax/shipping configuration is a logical design proposal and requires detailed validation.

# 12. Promotion Service ERD

```mermaid
erDiagram
    COUPONS ||--o{ COUPON_REDEMPTIONS : redeemed_in

    COUPONS {
        uuid id PK
        varchar code UK
        varchar discount_type
        numeric discount_value
        timestamptz valid_from
        timestamptz valid_until
        boolean is_active
    }

    COUPON_RULES {
        uuid id PK
        uuid coupon_id
        numeric minimum_order_amount
        integer usage_limit
    }

    COUPON_REDEMPTIONS {
        uuid id PK
        uuid coupon_id FK
        uuid customer_id
        uuid order_id
        numeric discount_amount
        timestamptz redeemed_at
    }
```

# 13. Review Service ERD

```mermaid
erDiagram
    PRODUCT_REVIEWS ||--o{ REVIEW_IMAGES : has
    PRODUCT_REVIEWS ||--o{ REVIEW_MODERATION_HISTORY : tracks

    PRODUCT_REVIEWS {
        uuid id PK
        uuid customer_id
        uuid product_id
        uuid order_id
        integer rating
        text review_text
        varchar review_status
    }

    REVIEW_IMAGES {
        uuid id PK
        uuid review_id FK
        text image_url
    }

    REVIEW_MODERATION_HISTORY {
        uuid id PK
        uuid review_id FK
        varchar previous_status
        varchar new_status
        uuid moderated_by
    }
```

# 14. Return Service ERD

```mermaid
erDiagram
    RETURN_REQUESTS ||--|{ RETURN_ITEMS : contains
    RETURN_REQUESTS ||--o{ RETURN_STATUS_HISTORY : tracks

    RETURN_REQUESTS {
        uuid id PK
        uuid order_id
        uuid customer_id
        varchar return_status
        text return_reason
        timestamptz requested_at
    }

    RETURN_ITEMS {
        uuid id PK
        uuid return_request_id FK
        uuid order_item_id
        integer quantity
        text item_condition
    }

    RETURN_STATUS_HISTORY {
        uuid id PK
        uuid return_request_id FK
        varchar previous_status
        varchar new_status
        uuid changed_by
    }
```

Return records coordinate with Order and Payment Services through APIs. Refund financial records are owned by Payment Service.

# 15. Notification Service ERD

```mermaid
erDiagram
    NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERY_ATTEMPTS : has

    NOTIFICATIONS {
        uuid id PK
        uuid recipient_id
        varchar notification_type
        varchar channel
        varchar notification_status
        jsonb payload
        timestamptz created_at
    }

    NOTIFICATION_TEMPLATES {
        uuid id PK
        varchar template_name
        varchar channel
        text template_content
        boolean is_active
    }

    NOTIFICATION_DELIVERY_ATTEMPTS {
        uuid id PK
        uuid notification_id FK
        integer attempt_number
        varchar delivery_status
        text failure_reason
        timestamptz attempted_at
    }
```

# 16. Cross-Service Logical Relationships

The following relationships are logical references and must not be implemented as cross-database foreign keys:

| Source Service | Source Entity | Reference | Target Service |
|---|---|---|---|
| User | customer_profiles | auth_user_id | Authentication |
| Cart | carts | customer_id | User |
| Cart | cart_items | product_id | Catalog |
| Wishlist | wishlist_items | product_id | Catalog |
| Inventory | inventory_items | product_id | Catalog |
| Inventory | stock_reservations | order_id | Order |
| Order | orders | customer_id | User |
| Order | order_items | product_id | Catalog |
| Payment | payments | order_id | Order |
| Return | return_requests | order_id | Order |
| Review | product_reviews | product_id | Catalog |
| Promotion | coupon_redemptions | order_id | Order |

# 17. Important Notes

1. These diagrams are proposed logical designs.
2. Actual physical relationships must be confirmed against final table definitions.
3. Primary keys and foreign keys are enforced within their owning databases.
4. Cross-service identifiers are validated through API calls or controlled business workflows.
5. Some table relationships may change during detailed design.
6. No diagram implies that the corresponding service has already been implemented.

# 18. Conclusion

The ERD document provides a service-oriented view of the database structure.

It establishes the main entities, their relationships and the separation of data ownership across microservices.

**Document Status:** Draft for Review  
**Approval:** Pending