# PROJECT SCOPE
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-PS-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Draft – Pending Review |

---

## 1. Purpose

This document defines the boundaries of the E-Commerce Backend API project.

It describes the features, modules, business capabilities, technical work and deliverables included in the initial project, as well as activities excluded from the agreed delivery.

## 2. Project Scope Statement

The project will design, implement and validate a single-vendor e-commerce backend application using Python, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Psycopg 3 and Django.

The application will provide customer shopping functionality, administrative business operations, secure APIs, reliable database transactions, automated testing and a repeatable local execution environment.

The initial delivery will conclude with local validation, demonstration and project-lead review.

## 3. In-Scope Functional Modules

| Epic | Functional Module | Scope |
|---|---|---|
| EPIC-01 | Authentication and Authorization | Registration, login, JWT, refresh, logout, password recovery and permissions |
| EPIC-02 | User and Address Management | Customer profiles, delivery addresses and account status |
| EPIC-03 | Product Management | Products, variants, SKUs, images, prices and availability |
| EPIC-04 | Category Management | Category creation, hierarchy, status and product association |
| EPIC-05 | Inventory Management | Stock, reservations, adjustments, movements and reports |
| EPIC-06 | Shopping Cart Management | Active cart, cart lines, quantity, pricing and checkout validation |
| EPIC-07 | Wishlist Management | Add, remove, view and move products to cart |
| EPIC-08 | Order Management | Checkout, order creation, status, history, cancellation and tracking |
| EPIC-09 | Payment Management | Payment attempts, provider integration, webhooks, refunds and reconciliation |
| EPIC-10 | Coupon and Discount Management | Coupon creation, validation, limits and redemption |
| EPIC-11 | Product Reviews and Ratings | Review submission, rating, moderation and verified purchases |
| EPIC-12 | Admin Dashboard and Reporting | Customer, catalog, inventory, order, payment and business reports |
| EPIC-13 | Pricing, Tax and Shipping | Pricing calculations, GST, shipping and final payable amount |
| EPIC-14 | Returns and Refunds | Return requests, approvals, inspection and refund coordination |
| EPIC-15 | Notification Management | Registration, password, order, payment, shipping and refund notifications |
| EPIC-16 | Application Architecture and Database Foundation | Project structure, configuration, database, migrations, logging and health checks |
| EPIC-17 | Quality Assurance and Performance | Unit, API, integration, security, concurrency and performance tests |
| EPIC-18 | Deployment and DevOps | Docker, Jenkins, source control, local deployment, backup and operational preparation |

The approved User Stories and their acceptance criteria provide the detailed implementation scope.

## 4. In-Scope Technical Work

### 4.1 Backend

- FastAPI application setup.
- API versioning.
- Dependency injection.
- Pydantic request and response schemas.
- Service and repository layers.
- Standard error handling.
- Authentication and authorization.
- Structured logging.

### 4.2 Database

- PostgreSQL database.
- SQLAlchemy models.
- Psycopg 3 connectivity.
- Alembic migrations.
- Foreign-key relationships.
- Database constraints.
- Indexes.
- Transactions and concurrency controls.
- Seed data and test data scripts.

### 4.3 Administration

- Django administration application.
- Staff access.
- Protected communication with FastAPI.
- Administrative customer, catalog, inventory and order workflows.
- Reporting and audit visibility according to approved requirements.

### 4.4 Integrations

- One payment provider, selected during detailed integration planning.
- Payment sandbox for development and validation.
- Email notification integration.
- Shipping integration or simulator.
- Local file storage initially for product images, with external storage deferred unless required.

### 4.5 Quality Assurance

- Unit tests.
- API tests.
- Database integration tests.
- Authentication tests.
- Transaction tests.
- Concurrency tests.
- Payment workflow tests.
- Regression tests.
- Performance testing.
- Static analysis and security checks.

### 4.6 Local DevOps

- Dockerfiles.
- Docker Compose.
- Local PostgreSQL service.
- Persistent local database volume.
- Jenkins build and test workflow.
- GitHub source control.
- Local application execution documentation.

## 5. Out-of-Scope Items

The following are excluded from the initial scope:

1. Multi-vendor marketplace.
2. Seller registration and onboarding.
3. Seller dashboards.
4. Seller commissions and settlements.
5. Split orders across sellers.
6. Native Android and iOS applications.
7. Microservices architecture.
8. Production hosting and public production release before lead approval.
9. Production payment processing using live credentials.
10. Multi-warehouse inventory management unless explicitly approved.
11. International multi-currency operations unless added through change control.

## 6. System Boundaries

### Customer

Customers interact with FastAPI APIs to manage their accounts and shopping activities.

### FastAPI

FastAPI owns core business rules, API processing, authorization and database operations.

### Django

Django provides the internal administration interface and consumes protected FastAPI APIs.

### PostgreSQL

PostgreSQL stores customer, catalog, inventory, cart, order, payment and related business records.

### External Services

External services may include payment, email and shipping providers.

Their use will initially be limited to approved development and sandbox workflows.

## 7. Scope Boundaries Between Epics

- EPIC-03 owns product catalog and variant data.
- EPIC-05 owns inventory quantities, reservations and stock movements.
- EPIC-06 owns cart data and checkout validation before order creation.
- EPIC-08 owns the order lifecycle.
- EPIC-09 owns payment attempts, provider transactions and financial refund execution.
- EPIC-10 owns coupon rules and redemption.
- EPIC-13 owns pricing, tax and shipping calculations.
- EPIC-14 owns return eligibility, approval and inspection workflows.
- EPIC-15 owns notification delivery.
- EPIC-12 owns administrative dashboards and reporting.

These ownership boundaries should be reflected in the architecture and service design.

## 8. Scope Change Management

Any request to add, remove or modify approved requirements must be documented as a Change Request.

Each change must include:

- Change Request ID.
- Description.
- Business reason.
- Affected Epic and User Stories.
- Technical impact.
- Database impact.
- Testing impact.
- Timeline impact.
- Approval decision.

No approved User Story should be silently modified.

## 9. Scope Acceptance

The scope will be accepted when:

- All included requirements are mapped to approved stories.
- Excluded functionality is documented.
- Dependencies are identified.
- Acceptance criteria are testable.
- The agreed local delivery target is met.
- The project lead has reviewed the delivery.

**Document Status:** Draft – Pending Review