# Database Architecture Overview

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Document ID:** EC-DBA-001
**Version:** 1.1
**Status:** Revised Draft for Review
**Architecture Style:** Microservices
**Primary Database:** PostgreSQL

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the database architecture for the E-Commerce Backend API.

It describes how application data is stored, managed, secured, accessed and maintained across the microservices.

The architecture supports a single-vendor e-commerce platform with product management, customer management, inventory, shopping cart, wishlist, order processing, payments, coupons, reviews, returns and administrative operations.

## 1.2 Scope

This document covers:

* Database architecture and design principles.
* Database ownership across microservices.
* PostgreSQL deployment and logical database strategy.
* Database communication patterns.
* Data consistency and transaction management.
* Database security.
* Database migration management.
* Database performance considerations.
* Backup and recovery considerations.

Detailed table definitions, columns, constraints and indexes will be documented separately during detailed database design.

## 1.3 Architecture Decisions

The following decisions are established for the initial project design:

| Component                   | Selected Technology / Approach        |
| --------------------------- | ------------------------------------- |
| Architecture                | Microservices                         |
| Database                    | PostgreSQL                            |
| Local database deployment   | One PostgreSQL server/container       |
| Database isolation          | 13 separate logical databases         |
| Database ownership          | One logical database per microservice |
| Database credentials        | Service-specific credentials          |
| ORM                         | SQLAlchemy 2.x                        |
| Database driver             | Psycopg 3                             |
| Migration tool              | Alembic                               |
| Backend framework           | FastAPI                               |
| Data validation             | Pydantic v2                           |
| Inter-service communication | Synchronous HTTP                      |
| Message broker              | Not included initially                |
| Containerization            | Docker and Docker Compose             |

Each service owns its logical database and is responsible for its schema, migrations and transactions. Sharing a PostgreSQL server does not mean sharing database ownership.

---

# 2. Database Architecture Objectives

The database architecture must achieve the following objectives:

1. Maintain independent data ownership for each microservice.
2. Prevent direct database access between microservices.
3. Maintain data integrity through appropriate constraints.
4. Support reliable order and payment processing.
5. Support inventory consistency during checkout.
6. Provide efficient data retrieval through appropriate indexes.
7. Support database migrations and schema versioning.
8. Protect customer, authentication and payment-related information.
9. Support future scalability and maintainability.
10. Provide reliable database backup and recovery procedures.

---

# 3. Overall Database Architecture

The application follows the database-per-service approach.

Each of the 13 microservices owns a separate logical PostgreSQL database.

For the initial local-development environment, all 13 logical databases are hosted within one PostgreSQL server/container.

Each service:

* Connects only to its own logical database.
* Uses its own database credentials.
* Manages its own database schema.
* Maintains its own Alembic migration history.
* Performs transactions only within its own database.

Other services access its business data through authorized service APIs, not through direct database connections.

## 3.1 High-Level Database Flow

Client requests are received by the API Gateway and routed to the appropriate backend service.

The service processes the request and accesses its own database through its repository and ORM layers.

**Application flow:**

Client → API Gateway → FastAPI Service → Service Layer → Repository Layer → SQLAlchemy 2.x → Psycopg 3 → Service-Owned PostgreSQL Database

## 3.2 Database Architecture Diagram

```mermaid
flowchart TB
    Client["Customer / Admin Client"]
    Gateway["FastAPI API Gateway"]

    Client --> Gateway

    subgraph Services["13 Business Microservices"]
        Auth["Authentication Service"]
        User["User Service"]
        Catalog["Catalog Service"]
        Inventory["Inventory Service"]
        Cart["Cart Service"]
        Wishlist["Wishlist Service"]
        Order["Order Service"]
        Payment["Payment Service"]
        Pricing["Pricing Service"]
        Promotion["Promotion Service"]
        Review["Review Service"]
        Return["Return Service"]
        Notification["Notification Service"]
    end

    Gateway --> Auth
    Gateway --> User
    Gateway --> Catalog
    Gateway --> Inventory
    Gateway --> Cart
    Gateway --> Wishlist
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Pricing
    Gateway --> Promotion
    Gateway --> Review
    Gateway --> Return
    Gateway --> Notification

    subgraph PostgreSQL["One PostgreSQL Server / Container"]
        AuthDB[("auth_db")]
        UserDB[("user_db")]
        CatalogDB[("catalog_db")]
        InventoryDB[("inventory_db")]
        CartDB[("cart_db")]
        WishlistDB[("wishlist_db")]
        OrderDB[("order_db")]
        PaymentDB[("payment_db")]
        PricingDB[("pricing_db")]
        PromotionDB[("promotion_db")]
        ReviewDB[("review_db")]
        ReturnDB[("return_db")]
        NotificationDB[("notification_db")]
    end

    Auth --> AuthDB
    User --> UserDB
    Catalog --> CatalogDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Order --> OrderDB
    Payment --> PaymentDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Review --> ReviewDB
    Return --> ReturnDB
    Notification --> NotificationDB
```

This diagram represents logical database ownership. It does not represent 13 separate PostgreSQL server instances.

---

# 4. Database Ownership

Each microservice is responsible for its own database operations.

Responsibilities include:

* Creating and maintaining its tables.
* Managing its database schema.
* Applying database migrations.
* Enforcing local data constraints.
* Managing database transactions.
* Maintaining indexes.
* Managing database access permissions.
* Providing APIs for other services to access its business capabilities.

## 4.1 Service and Database Mapping

| Microservice   | Logical Database | Main Data                                                   |
| -------------- | ---------------- | ----------------------------------------------------------- |
| Authentication | auth_db          | Credentials, roles, refresh tokens, authentication sessions |
| User           | user_db          | Customer profiles, addresses                                |
| Catalog        | catalog_db       | Products, categories, product images                        |
| Inventory      | inventory_db     | Stock, reservations, stock movements                        |
| Cart           | cart_db          | Shopping carts, cart items                                  |
| Wishlist       | wishlist_db      | Wishlists, wishlist items                                   |
| Order          | order_db         | Orders, order items, order status history                   |
| Payment        | payment_db       | Payments, attempts, provider events, refunds                |
| Pricing        | pricing_db       | Price configuration, tax and shipping rules                 |
| Promotion      | promotion_db     | Coupons, discount rules, redemptions                        |
| Review         | review_db        | Product reviews and ratings                                 |
| Return         | return_db        | Return requests, return items                               |
| Notification   | notification_db  | Notification records and delivery history                   |

**Important ownership boundaries:**

* Authentication Service owns credentials and authentication tokens.
* User Service owns customer profiles and addresses.
* Catalog Service owns products and categories.
* Inventory Service owns stock and stock reservations.
* Order Service owns order lifecycle and order records.
* Payment Service owns payment transactions and refund transactions.
* Return Service owns the return workflow.
* Notification Service owns notification records and delivery history.

The API Gateway is infrastructure and does not require a separate business database by default.

The Django Admin Portal accesses business information through protected service APIs. It must not directly access service databases.

---

# 5. PostgreSQL Deployment Strategy

## 5.1 Local Development Deployment

The initial local-development environment uses:

* One PostgreSQL Docker container.
* One PostgreSQL server.
* Thirteen separate logical databases.
* Service-specific database credentials.
* Independent database migration histories.

This approach simplifies local development while maintaining database ownership boundaries between microservices.

## 5.2 Logical Database Isolation

Each microservice connects only to its assigned logical database.

Example:

| Service                | Database        |
| ---------------------- | --------------- |
| Authentication Service | auth_db         |
| User Service           | user_db         |
| Catalog Service        | catalog_db      |
| Inventory Service      | inventory_db    |
| Cart Service           | cart_db         |
| Wishlist Service       | wishlist_db     |
| Order Service          | order_db        |
| Payment Service        | payment_db      |
| Pricing Service        | pricing_db      |
| Promotion Service      | promotion_db    |
| Review Service         | review_db       |
| Return Service         | return_db       |
| Notification Service   | notification_db |

Separate service credentials and appropriate PostgreSQL permissions must be configured to prevent one service from accessing another service's database.

## 5.3 Future Scalability

If resource requirements increase, individual logical databases may be moved to separate PostgreSQL servers or managed database instances.

Such a change is a future infrastructure decision and is not required for the initial local-development demo.

---

# 6. Database Communication Strategy

## 6.1 Internal Database Access

Each service communicates only with its own database.

Examples:

* Order Service accesses order_db.
* Payment Service accesses payment_db.
* Inventory Service accesses inventory_db.
* Wishlist Service accesses wishlist_db.

A service must not query another service's database directly.

## 6.2 Inter-Service Data Access

Microservices communicate through authenticated synchronous HTTP APIs.

Example:

Order Service → Inventory Service API → Inventory Database

Order Service requests inventory operations through the Inventory Service API. It does not directly query inventory tables.

## 6.3 Cross-Service Relationships

Cross-service relationships are represented using identifiers.

Examples:

* orders.customer_id stores the customer identifier owned by User Service.
* orders.product_id stores the product identifier owned by Catalog Service.
* payments.order_id stores the order identifier owned by Order Service.
* return requests store the relevant order and order-item identifiers.

These are logical references. They are not PostgreSQL foreign keys across independent service databases.

Each service validates external identifiers through the owning service's API when business validation is required.

Foreign keys may be used within a service-owned database where appropriate.

---

# 7. Database Transaction Strategy

Each microservice manages transactions within its own logical database.

Examples:

* Cart Service manages cart updates in its database transaction.
* Order Service manages order creation and order-item insertion in its database transaction.
* Payment Service manages payment attempts and provider-event records in its database transaction.
* Inventory Service manages stock reservation and release transactions in its database transaction.
* Wishlist Service manages wishlist and wishlist-item operations in its database transaction.

A single PostgreSQL transaction cannot atomically cover multiple independent service databases.

Therefore, cross-service business workflows must use explicit coordination, idempotency and compensating actions.

For checkout, the Order Service coordinates the workflow through service APIs. Inventory and Payment remain responsible for their own transaction boundaries.

The exact order of order creation, inventory reservation and payment initiation must be defined in the detailed checkout sequence design.

---

# 8. Data Consistency Strategy

The initial system uses the following consistency mechanisms:

1. Database transactions within individual services.
2. Synchronous HTTP communication between services.
3. Idempotency for critical business operations.
4. Explicit handling of timeout and failure scenarios.
5. Payment reconciliation for unresolved payment outcomes.
6. Compensating actions when a multi-service business operation cannot complete.
7. Validation of business data through the owning service.

Because a message broker is not included initially, the architecture does not assume durable asynchronous message delivery.

Critical background processing must use persisted work records and controlled worker or polling mechanisms rather than relying only on in-memory background tasks.

---

# 9. Database Technology Stack

| Technology     | Responsibility                   |
| -------------- | -------------------------------- |
| PostgreSQL     | Relational database              |
| SQLAlchemy 2.x | ORM and database interaction     |
| Psycopg 3      | PostgreSQL database driver       |
| Alembic        | Database schema migrations       |
| Docker         | Database containerization        |
| Docker Compose | Local database orchestration     |
| Pytest         | Database and integration testing |

---

# 10. Database Security

The database architecture must follow these security principles:

1. Use separate database credentials for separate services.
2. Apply least-privilege database permissions.
3. Do not expose PostgreSQL ports publicly.
4. Store credentials in environment variables or approved secret storage.
5. Never commit passwords or secret keys to GitHub.
6. Use parameterized queries through SQLAlchemy.
7. Validate application input using Pydantic v2.
8. Restrict direct administrative database access.
9. Do not store real card numbers, CVV, PIN or OTP information.
10. Maintain appropriate audit records.
11. Avoid logging database credentials or sensitive customer information.
12. Use controlled database access for development and testing.

Database security must be enforced independently of API Gateway authentication.

---

# 11. Database Migration Strategy

Alembic manages database schema changes.

Each service maintains its own migration history and migration configuration.

## 11.1 Migration Workflow

1. Update the service's SQLAlchemy models.
2. Generate an Alembic migration.
3. Review the generated migration.
4. Apply the migration to the service's logical database.
5. Run database and integration tests.
6. Commit the migration with the corresponding application changes.

## 11.2 Migration Ownership

Each service is responsible for applying migrations only to its own logical database.

A service must not modify another service's database schema.

Migrations must be reviewed before application, especially when they involve destructive changes or data transformations.

---

# 12. Database Performance

Database performance will be maintained through:

* Appropriate indexing.
* Query optimization.
* Connection pooling.
* Pagination for large datasets.
* Avoiding unnecessary queries.
* Efficient joins within service-owned databases.
* Query execution plan analysis.
* Performance testing.

Connection-pool settings must be configured according to the expected workload and available local resources.

The SRS performance targets must be validated through testing. They must not be treated as already achieved.

---

# 13. Database Backup and Recovery

The project will define backup and recovery procedures for the PostgreSQL environment.

The procedures should cover:

* Backup of all required logical databases.
* Backup storage and organization.
* Restoration of individual logical databases.
* Data integrity validation after restoration.
* Backup retention.
* Recovery testing.

For the local-development demo, backup and restoration procedures should be tested using the project's PostgreSQL environment.

Local development backups are not a substitute for a production backup and disaster recovery strategy.

Production backup frequency, retention, point-in-time recovery and high-availability requirements remain future infrastructure decisions.

---

# 14. Assumptions and Limitations

1. The initial project uses PostgreSQL.
2. Database ownership follows the 13 microservice boundaries.
3. One PostgreSQL server/container hosts 13 separate logical databases in the local-development environment.
4. Each service uses service-specific database credentials.
5. Each service maintains its own Alembic migration history.
6. Services communicate through authenticated synchronous HTTP APIs.
7. Cross-service database foreign keys are not used.
8. No distributed transaction manager is included initially.
9. No message broker is included initially.
10. Production database hosting and high availability are future decisions.
11. Final table structures, columns, constraints and indexes will be defined through detailed database design.
12. The API Gateway and Django Admin Portal do not own separate business databases by default.

---

# 15. Conclusion

The database architecture establishes independent data ownership, controlled service communication, reliable transaction boundaries and maintainable database operations.

The initial local-development setup uses one PostgreSQL server/container with 13 separate logical databases, each owned by its respective microservice.

This architecture provides the database foundation for implementing the E-Commerce Backend API using PostgreSQL, SQLAlchemy 2.x, Psycopg 3 and Alembic.

**Document Status:** Revised Draft for Review
**Approval:** Pending User Review and Approval
