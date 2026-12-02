# Database Schema Design Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-DBS-001  
**Version:** 1.0  
**Status:** Draft for Review  

---

# 1. Introduction

## 1.1 Purpose

This document defines the proposed PostgreSQL schema organization for the E-Commerce Backend API.

It describes database names, schema names, table organization, naming conventions, data types, key relationships and schema management.

## 1.2 Scope

This document covers:

- PostgreSQL database organization.
- Service-level schema ownership.
- Table naming conventions.
- Column naming conventions.
- Primary and foreign key conventions.
- Data type standards.
- Timestamp standards.
- Monetary data standards.
- JSONB usage.
- Schema migration management.

# 2. Database Organization

The project uses separate PostgreSQL instances for database-owning services.

Each service owns its database and its schema changes.

Proposed database organization:

| Service | PostgreSQL Database |
|---|---|
| Authentication Service | auth_db |
| User Service | user_db |
| Catalog Service | catalog_db |
| Inventory Service | inventory_db |
| Cart Service | cart_db |
| Wishlist Service | wishlist_db |
| Order Service | order_db |
| Payment Service | payment_db |
| Pricing Service | pricing_db |
| Promotion Service | promotion_db |
| Review Service | review_db |
| Return Service | return_db |
| Notification Service | notification_db |

The API Gateway does not require a separate business database by default.

# 3. Schema Organization

For the initial implementation, each service database will use the PostgreSQL `public` schema unless a specific requirement justifies additional schemas.

Example:

```text
auth_db
└── public
    ├── users_credentials
    ├── roles
    ├── user_roles
    ├── refresh_tokens
    └── authentication_sessions
```

Another example:

```text
order_db
└── public
    ├── orders
    ├── order_items
    └── order_status_history
```

Using the default `public` schema keeps the initial service databases straightforward. Additional schemas can be introduced later if there is a clear operational or security requirement.

# 4. Naming Conventions

## 4.1 Database Names

Database names must use lowercase snake_case.

Examples:

- `auth_db`
- `user_db`
- `catalog_db`
- `inventory_db`
- `order_db`
- `payment_db`

## 4.2 Table Names

Table names must:

- Use lowercase letters.
- Use snake_case.
- Use descriptive names.
- Prefer plural names consistently.

Examples:

- `customer_profiles`
- `customer_addresses`
- `products`
- `product_images`
- `orders`
- `order_items`
- `payment_attempts`

## 4.3 Column Names

Column names must use lowercase snake_case.

Examples:

- `first_name`
- `last_name`
- `created_at`
- `updated_at`
- `order_status`
- `payment_status`

## 4.4 Constraint Names

Recommended formats:

- Primary key: `pk_<table_name>`
- Foreign key: `fk_<table_name>_<referenced_table>`
- Unique constraint: `uq_<table_name>_<column>`
- Check constraint: `ck_<table_name>_<description>`
- Index: `ix_<table_name>_<column>`

Examples:

- `pk_orders`
- `fk_order_items_orders`
- `uq_products_sku`
- `ck_cart_items_quantity_positive`
- `ix_orders_customer_id`

## 4.5 Index Names

Indexes should use descriptive names.

Examples:

- `ix_products_category_id`
- `ix_orders_customer_id`
- `ix_payments_order_id`
- `uq_products_sku`

# 5. Primary Key Standards

UUID is the proposed primary key strategy for business tables.

Example:

```sql
CREATE TABLE customer_profiles (
    id UUID PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

UUIDs provide globally unique identifiers that are useful across independently owned microservice databases.

The UUID generation method must be standardized across application code and database migrations.

# 6. Foreign Key Standards

Foreign keys should enforce relationships within the same service database.

Example:

```sql
CREATE TABLE customer_addresses (
    id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    address_line_1 VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,

    CONSTRAINT fk_customer_addresses_customer_profiles
        FOREIGN KEY (customer_id)
        REFERENCES customer_profiles(id)
);
```

Cross-service identifiers must not use cross-database foreign keys.

For example, `orders.customer_id` is a logical reference to User Service. Order Service validates customer information through the authorized service API or an agreed workflow.

# 7. Data Type Standards

| Data Category | PostgreSQL Data Type | Example |
|---|---|---|
| Primary identifier | UUID | `id UUID` |
| Short text | VARCHAR(n) | `name VARCHAR(150)` |
| Long text | TEXT | `description TEXT` |
| Whole number | INTEGER | `quantity INTEGER` |
| Large whole number | BIGINT | `total_count BIGINT` |
| Monetary value | NUMERIC(12,2) | `amount NUMERIC(12,2)` |
| Percentage or rate | NUMERIC(7,4) | `tax_rate NUMERIC(7,4)` |
| Boolean | BOOLEAN | `is_active BOOLEAN` |
| Date | DATE | `date_of_birth DATE` |
| Timestamp | TIMESTAMPTZ | `created_at TIMESTAMPTZ` |
| IP address | INET | `ip_address INET` |
| Structured JSON | JSONB | `payload JSONB` |
| Currency code | CHAR(3) | `currency CHAR(3)` |

# 8. Monetary Data Standards

All monetary amounts must use PostgreSQL `NUMERIC` types.

Floating-point types such as `REAL` and `DOUBLE PRECISION` must not be used for financial calculations.

Proposed standard:

```sql
amount NUMERIC(12,2) NOT NULL
```

Currency:

```sql
currency CHAR(3) NOT NULL DEFAULT 'INR'
```

Payment provider requests must use the provider's required minor-unit representation. For INR, this means converting the validated rupee amount into paise when creating the provider request.

# 9. Timestamp Standards

The application must use timezone-aware timestamps.

Recommended columns:

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
```

The application must define a consistent UTC storage and display policy.

The `updated_at` field must be maintained by application logic or an explicitly standardized database mechanism.

# 10. Status Column Standards

Status values must use a consistent set of allowed values.

Possible approaches:

- PostgreSQL ENUM types.
- VARCHAR columns with CHECK constraints.
- Reference tables.

For the initial project, VARCHAR with CHECK constraints or carefully managed PostgreSQL ENUM types can be used.

Example:

```sql
order_status VARCHAR(40) NOT NULL
```

The allowed order statuses must match the approved Order Management Epic. This document does not authorize changing the existing order lifecycle.

# 11. JSONB Usage

JSONB may be used for structured data that does not require a fixed relational structure.

Possible examples:

- Verified and sanitized provider event payloads.
- Order address snapshots.
- Safe audit metadata.
- Reconciliation summaries.

JSONB must not replace relational columns when the data requires strong constraints, frequent filtering or relational joins.

Sensitive provider data must be excluded or sanitized before persistence.

# 12. Database Migration Management

Alembic will manage database schema versions.

Each database-owning service must maintain its own migration configuration and migration history.

Proposed service structure:

```text
services/
└── order_service/
    ├── app/
    │   ├── models/
    │   ├── repositories/
    │   ├── services/
    │   └── database/
    ├── alembic/
    │   └── versions/
    ├── alembic.ini
    └── requirements.txt
```

Migration naming should be descriptive.

Example:

```text
001_create_orders_table.py
002_create_order_items_table.py
003_add_order_status_index.py
```

Actual Alembic revision identifiers are generated by Alembic; the filenames may include descriptive labels.

# 13. Schema Versioning Rules

1. Every database schema change must have a migration.
2. Migrations must be committed to Git.
3. Migrations must be reviewed before execution.
4. Production migrations must be planned and tested separately.
5. Destructive changes require a data migration and recovery plan.
6. Each service must manage its own schema version.
7. Application releases must remain compatible with their database migration sequence.

# 14. Conclusion

This schema design establishes consistent database naming, data types, identifiers, timestamps, constraints and migration practices.

It provides a standard foundation for implementing the service-owned PostgreSQL databases.

**Document Status:** Draft for Review  
**Approval:** Pending