# Database Architecture Overview

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-DBA-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices  
**Primary Database:** PostgreSQL  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the database architecture for the E-Commerce Backend API.

It describes how application data will be stored, managed, secured, accessed and maintained across the different microservices.

The database architecture is designed to support a single-vendor e-commerce platform that provides product management, customer management, inventory management, shopping cart, wishlist, order processing, payments, coupons, reviews, returns and administrative operations.

## 1.2 Scope

This document covers:

- Database architecture and design principles.
- Database ownership across microservices.
- PostgreSQL database strategy.
- Database communication patterns.
- Data consistency.
- Transaction management.
- Database security.
- Database migration management.
- Database performance considerations.
- Backup and recovery considerations.

## 1.3 Architecture Decisions

The following architecture decisions are finalized for the initial project design:

| Component | Selected Technology / Approach |
|---|---|
| Architecture | Microservices |
| Database | PostgreSQL |
| Database isolation | Separate PostgreSQL instances for database-owning services |
| ORM | SQLAlchemy 2.x |
| Database driver | Psycopg 3 |
| Migration tool | Alembic |
| Backend framework | FastAPI |
| Data validation | Pydantic v2 |
| Inter-service communication | Synchronous HTTP |
| Message broker | Not included initially |
| Containerization | Docker and Docker Compose |

# 2. Database Architecture Objectives

The database architecture must achieve the following objectives:

1. Maintain independent data ownership for each database-owning microservice.
2. Avoid direct database access between microservices.
3. Maintain data integrity through appropriate constraints.
4. Support reliable order and payment processing.
5. Support inventory consistency during checkout.
6. Provide efficient data retrieval through appropriate indexes.
7. Support database migrations and schema versioning.
8. Protect customer, authentication and payment-related information.
9. Support future scalability and maintainability.
10. Provide reliable database backup and recovery procedures.

# 3. Overall Database Architecture

The application follows a database-per-service approach.

Each database-owning microservice manages its own PostgreSQL database instance.

A service can read and write its own database. Other services must access its business data through authorized APIs rather than connecting directly to its database.

## 3.1 High-Level Database Flow

Client requests are received by the API Gateway and routed to the appropriate backend service.

The service processes the request and accesses its own database through its repository and ORM layers.

Application flow:

Client → API Gateway → FastAPI Service → Service Layer → Repository Layer → SQLAlchemy → Psycopg 3 → PostgreSQL

## 3.2 Database Architecture Diagram

```mermaid
flowchart TB
    Client[Customer / Admin Client]
    Gateway[FastAPI API Gateway]

    Client --> Gateway

    Gateway --> Auth[Authentication Service]
    Gateway --> User[User Service]
    Gateway --> Catalog[Catalog Service]
    Gateway --> Inventory[Inventory Service]
    Gateway --> Cart[Cart Service]
    Gateway --> Order[Order Service]
    Gateway --> Payment[Payment Service]
    Gateway --> Pricing[Pricing Service]
    Gateway --> Promotion[Promotion Service]
    Gateway --> Review[Review Service]
    Gateway --> Return[Return Service]
    Gateway --> Notification[Notification Service]

    Auth --> AuthDB[(Authentication PostgreSQL)]
    User --> UserDB[(User PostgreSQL)]
    Catalog --> CatalogDB[(Catalog PostgreSQL)]
    Inventory --> InventoryDB[(Inventory PostgreSQL)]
    Cart --> CartDB[(Cart PostgreSQL)]
    Order --> OrderDB[(Order PostgreSQL)]
    Payment --> PaymentDB[(Payment PostgreSQL)]
    Pricing --> PricingDB[(Pricing PostgreSQL)]
    Promotion --> PromotionDB[(Promotion PostgreSQL)]
    Review --> ReviewDB[(Review PostgreSQL)]
    Return --> ReturnDB[(Return PostgreSQL)]
    Notification --> NotificationDB[(Notification PostgreSQL)]
```

This diagram represents the proposed service-to-database ownership model. Persistent storage is required only where a service owns and maintains data.

# 4. Database Ownership

Each database-owning service is responsible for:

- Creating and maintaining its tables.
- Managing its database schema.
- Applying database migrations.
- Enforcing its local data constraints.
- Managing its database transactions.
- Maintaining indexes.
- Managing database access permissions.
- Providing APIs for other services to access its business capabilities.

## 4.1 Proposed Service and Database Mapping

| Service | Database Name | Main Data |
|---|---|---|
| Authentication | auth_db | Credentials, roles, refresh tokens, authentication sessions |
| User | user_db | Customer profiles, addresses |
| Catalog | catalog_db | Products, categories, product images |
| Inventory | inventory_db | Stock, reservations, stock movements |
| Cart | cart_db | Shopping carts, cart items |
| Wishlist | wishlist_db | Wishlists, wishlist items |
| Order | order_db | Orders, order items, order status history |
| Payment | payment_db | Payments, attempts, provider events, refunds |
| Pricing | pricing_db | Price configuration, tax and shipping rules |
| Promotion | promotion_db | Coupons, discount rules, redemptions |
| Review | review_db | Product reviews and ratings |
| Return | return_db | Return requests, return items |
| Notification | notification_db | Notification records and delivery history |

The API Gateway does not require a separate business database by default. The Django Admin Portal should access business information through protected service APIs rather than directly accessing service databases.

The final decision about whether every proposed service requires its own persistent database must be validated during detailed design.

# 5. Database Communication Strategy

## 5.1 Internal Database Access

Each service communicates only with its own database.

Example:

- Order Service accesses `order_db`.
- Payment Service accesses `payment_db`.
- Inventory Service accesses `inventory_db`.

## 5.2 Inter-Service Data Access

Microservices communicate through authenticated synchronous HTTP APIs.

Example:

Order Service → Inventory Service API → Inventory Database

Order Service must not directly query inventory tables.

## 5.3 Cross-Service Relationships

Cross-service relationships are represented using identifiers.

For example:

- `orders.customer_id` references the customer identifier owned by User Service.
- `orders.product_id` references the product identifier owned by Catalog Service.
- `payments.order_id` references the order identifier owned by Order Service.

These identifiers are logical references. They are not PostgreSQL foreign keys across independent service databases.

# 6. Database Transaction Strategy

Each service manages transactions within its own database.

Examples:

- Cart Service manages cart updates in its database transaction.
- Order Service manages order creation and order item insertion in its database transaction.
- Payment Service manages payment attempt and provider event records in its database transaction.
- Inventory Service manages stock reservation and release transactions in its database transaction.

Cross-service workflows cannot rely on a single PostgreSQL transaction.

Checkout must therefore use explicit coordination, idempotency and compensating actions.

# 7. Data Consistency Strategy

The system uses:

- Database transactions within individual services.
- Synchronous HTTP communication between services.
- Idempotency for critical operations.
- Explicit handling of timeout and failure scenarios.
- Reconciliation for unresolved payment outcomes.
- Compensating actions when a multi-service business operation cannot complete.

Because no message broker is included initially, the architecture does not assume durable asynchronous message delivery.

# 8. Database Technology Stack

| Technology | Responsibility |
|---|---|
| PostgreSQL | Relational database |
| SQLAlchemy 2.x | ORM and database interaction |
| Psycopg 3 | PostgreSQL database driver |
| Alembic | Database schema migrations |
| Docker | Database containerization |
| Docker Compose | Local database orchestration |
| Pytest | Database and integration testing |

# 9. Database Security

The database architecture must follow these security principles:

1. Use separate database credentials for separate services.
2. Apply least-privilege database permissions.
3. Do not expose PostgreSQL ports publicly.
4. Store credentials in environment variables or approved secret storage.
5. Never commit passwords or secret keys to GitHub.
6. Use parameterized queries through SQLAlchemy.
7. Validate application input using Pydantic.
8. Restrict direct administrative database access.
9. Avoid storing sensitive card information.
10. Maintain appropriate audit records.

# 10. Database Migration Strategy

Alembic will manage database schema changes.

Each service that owns a database will maintain its own migration history.

Migration workflow:

1. Update SQLAlchemy models.
2. Generate an Alembic migration.
3. Review the generated migration.
4. Apply the migration locally.
5. Run database tests.
6. Commit the migration with the application changes.

# 11. Database Performance

Database performance will be maintained through:

- Appropriate indexing.
- Query optimization.
- Connection pooling.
- Pagination for large datasets.
- Avoiding unnecessary queries.
- Efficient joins within service-owned databases.
- Query execution plan analysis.
- Performance testing.

The SRS performance targets must be validated through testing; they must not be treated as already achieved.

# 12. Database Backup and Recovery

The project will define backup and recovery procedures for each database-owning service.

The procedures should cover:

- Database backup.
- Backup storage.
- Restoration.
- Data integrity validation.
- Backup retention.
- Recovery testing.

Local development backups are not a substitute for a production backup and disaster recovery strategy.

# 13. Assumptions and Limitations

1. The initial project uses PostgreSQL.
2. Database ownership follows service boundaries.
3. Each database-owning service has a separate PostgreSQL instance.
4. Services communicate through synchronous HTTP.
5. No distributed transaction manager is included initially.
6. No message broker is included initially.
7. Production database hosting and high availability are future decisions.
8. Final table structures will be approved through detailed database design.

# 14. Conclusion

The database architecture establishes independent data ownership, controlled service communication, reliable transaction boundaries and maintainable database operations.

It provides the foundation for implementing the E-Commerce Backend API using PostgreSQL, SQLAlchemy 2.x, Psycopg 3 and Alembic.

**Document Status:** Draft for Review  
**Approval:** Pending