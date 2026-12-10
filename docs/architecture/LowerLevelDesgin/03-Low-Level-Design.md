# Low-Level Design Document (LLD)

**Document ID:** EC-LLD-001  
**Project ID:** EC-001  
**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.1 – Revised Draft for Review  
**Business Model:** Single Vendor  
**Architecture Style:** Microservices Architecture  
**Backend Framework:** FastAPI  
**Validation Framework:** Pydantic v2  
**Database:** PostgreSQL  
**ORM:** SQLAlchemy 2.x  
**Database Driver:** Psycopg 3  
**Migration Tool:** Alembic  
**API Version:** `/api/v1/`  
**Currency:** INR  
**Status:** Revised Draft for Review  
**Architecture Baseline:** EC-SA-001 v1.1 – Finalized  
**HLD Baseline:** EC-HLD-001 v1.1 – Revised Draft for Review

---

## 1. Introduction

### 1.1 Purpose

This document defines the implementation-level design conventions and service-level technical structure for the E-Commerce Backend API. It translates the approved System Architecture Overview (EC-SA-001 v1.1) and the HLD into practical design guidance for the monorepo, API Gateway, FastAPI services, Django Admin Portal, persistence, service communication, workflows, security, testing, and local execution.

This is a shared low-level design baseline. Exact endpoint contracts, database schemas, indexes, migrations, token claims, and detailed state machines shall be maintained in their dedicated design artifacts.

### 1.2 Scope

This LLD covers:

- Monorepo organization and standard service structure.
- FastAPI API Gateway responsibilities and routing conventions.
- Standard FastAPI service layers and Pydantic v2 standards.
- Service ownership and PostgreSQL database configuration.
- SQLAlchemy 2.x, Psycopg 3, and Alembic conventions.
- Synchronous inter-service HTTP communication using HTTPX.
- Authentication, authorization, and service identity boundaries.
- Core service-level design responsibilities.
- Checkout, inventory, payment, return, and refund coordination.
- Error handling, idempotency, logging, and durable background work.
- Testing, Docker Compose, and Jenkins CI expectations.

### 1.3 Binding Architecture Decisions

The following decisions are inherited from the finalized EC-SA-001 v1.1 and shall not be contradicted by this LLD:

- Single-vendor business model.
- Microservices architecture in a monorepo.
- FastAPI business services and FastAPI API Gateway.
- Pydantic v2 for validation and serialization.
- Django Admin Portal communicates only through protected backend APIs.
- API Gateway is infrastructure, not a business-domain service.
- Database ownership per database-owning service; no direct cross-service database access.
- One PostgreSQL server/container may host separate logical databases for local development, each with service-specific credentials and privileges.
- SQLAlchemy 2.x, Psycopg 3, and independent Alembic migration histories.
- Initial synchronous HTTP REST communication; no mandatory message broker initially.
- Explicit timeouts, safe retries, idempotency, correlation IDs, and authenticated internal calls.
- Persisted work/event records and controlled worker/polling for durable background work where required.
- Distributed workflows use explicit states, persisted results, and compensating actions.
- Authentication Service owns credentials; User Service owns profiles and addresses.
- Catalog Service owns products and categories; no separate Category Service initially.
- Order, Inventory, Payment, and Return Services each own their respective lifecycle state.
- Reporting initially uses protected service APIs through the Admin Portal; no mandatory Reporting Service.
- Razorpay Test Mode or controlled payment mock; INR; no storage of real card numbers, CVVs, PINs, or OTPs.
- Docker Compose for local development; Jenkins for agreed CI activities.
- Initial delivery is a local-development demonstration and project-lead review, not production deployment.

---

## 2. Monorepo Architecture

### 2.1 Repository Organization

The API Gateway, business services, Django Admin Portal, infrastructure configuration, automated tests, scripts, and documentation shall be maintained in one Git repository.

A monorepo is a repository organization choice. It does not merge service business logic or database ownership.

### 2.2 Proposed Repository Structure

```text
ecommerce-backend-api-fastapi/
├── api_gateway/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── clients/
│   │   └── config/
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── services/
│   ├── auth_service/
│   ├── user_service/
│   ├── catalog_service/
│   ├── inventory_service/
│   ├── cart_service/
│   ├── wishlist_service/
│   ├── pricing_service/
│   ├── promotion_service/
│   ├── order_service/
│   ├── payment_service/
│   ├── return_service/
│   ├── review_service/
│   └── notification_service/
├── admin_portal/
│   ├── manage.py
│   ├── config/
│   ├── apps/
│   ├── templates/
│   └── requirements.txt
├── infrastructure/
│   ├── docker/
│   ├── jenkins/
│   ├── database/
│   └── scripts/
├── tests/
│   ├── integration/
│   ├── contract/
│   └── end_to_end/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── database-design/
│   ├── api-documentation/
│   ├── security/
│   ├── testing/
│   ├── deployment/
│   └── project-management/
├── scripts/
├── .env.example
├── docker-compose.yml
├── .gitignore
├── README.md
└── LICENSE
```

There shall be no `category_service` or mandatory `admin_reporting_service` in the initial service structure. Category functionality belongs to Catalog Service. Reporting is initially an Admin Portal capability using protected service APIs.

### 2.3 Standard FastAPI Service Structure

```text
<service_name>/
├── app/
│   ├── main.py
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   └── logging.py
│   ├── database/
│   │   ├── session.py
│   │   └── base.py
│   ├── models/
│   ├── schemas/
│   ├── repositories/
│   ├── services/
│   ├── clients/
│   └── dependencies/
├── alembic/
├── tests/
│   ├── unit/
│   ├── api/
│   └── integration/
├── alembic.ini
├── requirements.txt
├── Dockerfile
└── README.md
```

A service may add components such as `workers/`, `integrations/`, or `state_machines/` when justified. Shared technical utilities must not become shared business logic or shared persistence models.

---

## 3. API Gateway Low-Level Design

### 3.1 Purpose and Technology

The FastAPI API Gateway is the common API entry point for customer-facing and administrative API traffic.

Technology: Python, FastAPI, Pydantic v2, HTTPX, and environment-based configuration.

### 3.2 Responsibilities

- Route versioned requests to the appropriate business service.
- Apply common edge policies such as request-size limits and configured rate limits.
- Validate or enforce token requirements at the edge where configured.
- Apply CORS policy for approved client origins.
- Propagate correlation/request identifiers.
- Apply explicit upstream connection and response timeouts.
- Forward approved headers and return service responses.
- Apply gateway-level error handling without leaking internal service details.
- Expose gateway health/readiness endpoints.

### 3.3 Proposed Routing Conventions

| Public route prefix | Destination |
|---|---|
| `/api/v1/auth/` | Authentication Service |
| `/api/v1/users/` | User Service |
| `/api/v1/products/` | Catalog Service |
| `/api/v1/categories/` | Catalog Service |
| `/api/v1/inventory/` | Inventory Service |
| `/api/v1/cart/` | Cart Service |
| `/api/v1/wishlist/` | Wishlist Service |
| `/api/v1/pricing/` | Pricing Service |
| `/api/v1/coupons/` | Promotion Service |
| `/api/v1/orders/` | Order Service |
| `/api/v1/payments/` | Payment Service |
| `/api/v1/returns/` | Return Service |
| `/api/v1/reviews/` | Review Service |
| `/api/v1/notifications/` | Notification Service |

These are route-prefix conventions, not finalized endpoint contracts. Exact paths, methods, request schemas, and response schemas shall be defined in the API specification.

### 3.4 Request Flow

1. Client sends a request to the Gateway.
2. Gateway resolves the route and applies configured edge policies.
3. Gateway forwards the request to the destination service with the correlation identifier and approved identity context.
4. Destination service independently validates authentication and authorization for its resource and operation.
5. Destination service performs its business operation.
6. Gateway relays the response and applies gateway-level error mapping where required.

### 3.5 Restrictions

The Gateway shall not implement domain business rules, calculate authoritative order totals, modify inventory, process payment state, or directly access service databases. Gateway authentication checks do not replace service-level authorization.

### 3.6 Failure Handling

Use explicit connection and response timeouts. Do not retry non-idempotent operations automatically. Do not convert an unavailable downstream service into a successful business result. Preserve correlation IDs and avoid exposing internal hostnames, stack traces, or secrets.

---

## 4. Standard FastAPI Service Architecture

### 4.1 Application Entry Point

`main.py` shall create the FastAPI application, load configuration, register routers and middleware, register exception handlers, expose health/readiness endpoints, and manage application resources through the application lifespan where appropriate.

### 4.2 API Router Layer

- Defines HTTP routes and methods.
- Accepts path, query, and body parameters.
- Uses Pydantic request/response schemas.
- Invokes service-layer operations.
- Maps results and known exceptions to HTTP responses.
- Does not contain complex business rules or direct database queries.

### 4.3 Dependency Layer

Provides database sessions, authenticated identity, permission checks, configured HTTP clients, and reusable dependencies. Dependencies shall not bypass service-level authorization.

### 4.4 Pydantic Schema Layer

Defines API request and response contracts, validates input structure and constraints, and serializes output. API schemas shall remain separate from SQLAlchemy persistence models.

### 4.5 Service Layer

Implements business rules, coordinates repositories, validates business conditions, manages local transaction boundaries, invokes other services through configured clients, and raises meaningful domain/application exceptions.

### 4.6 Repository Layer

Encapsulates queries and persistence operations against the service-owned database. Repositories do not implement business policy and never query another service's database.

### 4.7 Model Layer

Defines SQLAlchemy 2.x persistence entities, relationships within the service boundary, constraints, and indexes.

### 4.8 Client and Integration Layer

Contains typed/configured HTTP clients for other services and provider adapters. Clients apply timeouts, authenticated service identity, correlation propagation, response validation, and explicit error handling.

### 4.9 Core and Infrastructure Layer

Contains service configuration, security utilities, exception definitions, structured logging, database session management, and technical constants.

---

## 5. Pydantic v2 Design Standards

### 5.1 Request and Response Schemas

Each operation shall use purpose-specific schemas, for example:

- `CustomerRegistrationRequest`
- `LoginRequest`
- `ProductCreateRequest`
- `CartItemCreateRequest`
- `CheckoutRequest`
- `PaymentInitiateRequest`
- `RefundInitiateRequest`
- `OrderResponse`
- `PaymentResponse`

### 5.2 Naming Conventions

Use clear suffixes such as `Create`, `Update`, `Response`, `ListResponse`, and `Internal` where applicable. Do not expose internal-only schemas as public API contracts.

### 5.3 Validation Rules

Validate required fields, types, string lengths, numeric bounds, email formats, enum values, and field-level constraints. Return structured validation errors without exposing internal details.

### 5.4 Business Validation

Pydantic validates structure and input constraints. Domain services validate business eligibility and current state. For example, a positive quantity is a schema-level constraint; available stock is determined by Inventory Service.

### 5.5 Persistence Model Separation

SQLAlchemy models represent persistence. Pydantic schemas represent API and validation contracts. Do not reuse one as the other.

---

## 6. Database Design and Ownership

### 6.1 Database-per-Service

Each database-owning service controls its own logical database, schema, credentials, migrations, and writes. Other services must call the owning service's API.

### 6.2 Local PostgreSQL Configuration

For local development, one PostgreSQL server/container may host multiple separate logical databases. Each service receives its own database name and restricted credentials/privileges. This does not merge service ownership. Separate PostgreSQL server instances may be considered in later environments if isolation or operational requirements justify them.

### 6.3 Logical Database Allocation

| Service | Owned data |
|---|---|
| Authentication | Credentials, refresh/revocation records, authentication audit data |
| User | Customer profiles and addresses |
| Catalog | Products, categories, product attributes and image metadata |
| Inventory | Stock, reservations, movements and adjustments |
| Cart | Carts and cart items |
| Wishlist | Wishlists and wishlist items |
| Pricing | Pricing, tax and shipping configuration |
| Promotion | Coupons, discount rules and usage records |
| Order | Orders, order items, status history and required snapshots |
| Payment | Payments, attempts, provider events, refunds, idempotency and reconciliation records |
| Return | Return cases, items, approvals and return status history |
| Review | Reviews, ratings and moderation records |
| Notification | Notification records, templates, delivery status and attempts |

The Django Admin Portal does not own core business tables. No mandatory Reporting database/service is required initially.

### 6.4 SQLAlchemy and Psycopg

Each service maintains its own SQLAlchemy engine/session configuration. Use SQLAlchemy 2.x patterns and Psycopg 3 through the appropriate PostgreSQL dialect. Sessions must be scoped and closed safely.

### 6.5 Alembic

Each database-owning service maintains an independent Alembic migration history. A service's migrations may modify only its own database.

### 6.6 Database Rules

- No direct cross-service database access.
- No shared business tables or authoritative persistence models.
- Use local transactions within a service boundary.
- Use constraints and indexes appropriate to the owned data.
- Use safe parameterized SQL/ORM operations.
- Supply credentials through environment configuration or an approved secrets mechanism.
- Define backup and recovery procedures in later operational design.

---

## 7. Inter-Service Communication Design

### 7.1 Initial Method

Services communicate through synchronous HTTP REST APIs. HTTPX may be used for outbound calls. RabbitMQ/Kafka is not part of the mandatory initial implementation.

### 7.2 Required Client Behavior

- Use configured service base URLs.
- Set explicit connection, read, and total timeouts.
- Authenticate internal calls using the approved service identity mechanism.
- Propagate correlation IDs.
- Validate remote response contracts.
- Distinguish business errors from network/provider failures.
- Retry only transient failures and only when safe.
- Use idempotency keys or deduplication for retryable state-changing operations.
- Avoid long synchronous call chains where practical.

### 7.3 Communication Ownership

Order Service coordinates checkout by calling Cart, Catalog, Pricing, Promotion, Inventory, and Payment APIs. Return Service calls Order and Payment APIs and coordinates with Inventory where approved return disposition requires it. Payment Service integrates with the provider and communicates verified outcomes to Order Service through its API. Notification Service owns delivery records and email integration. Django Admin Portal calls protected APIs through the Gateway.

No service may call another service's repository or database.

### 7.4 Durable Background Work

Critical asynchronous work shall be represented by persisted work/event records and processed by a controlled worker or polling process. Do not rely solely on untracked in-memory FastAPI background tasks for payment reconciliation, refund follow-up, reservation expiry, or other critical operations.

A durable work record should support pending, processing, completed, and failed states, bounded retries, idempotent processing, and operational visibility. Exact worker implementation and locking strategy shall be defined in the relevant service design.

### 7.5 Failure Handling

A downstream failure shall produce an explicit error or pending state. Do not assume a timeout means the remote operation did not happen. Verify uncertain financial or inventory outcomes before retrying or compensating.

---

## 8. Authentication and Authorization Design

### 8.1 Authentication Ownership

Authentication Service owns credentials, password hashing, access/refresh token lifecycle, logout/revocation behavior, and authentication audit records.

User Service owns customer profile and address data. Authentication identifiers may be stored as references in User Service; credentials shall not be duplicated there.

### 8.2 JWT Requests

Protected requests carry the access token using the `Authorization: Bearer` header. Token signing algorithm, key management, claims, expiration, refresh rotation, and revocation details shall be specified in the Security Design.

### 8.3 Authorization

Every receiving service shall enforce the permissions and resource ownership rules relevant to its operations. The Gateway may perform common token checks, but services shall not blindly trust client-supplied identity or role headers.

### 8.4 Service-to-Service Identity

Internal calls shall use an authenticated service identity mechanism. Credential format, issuance, rotation, and validation remain detailed security-design decisions. Internal calls shall not be trusted solely because they originate from a private network.

---

## 9. Service-Level Low-Level Design

### 9.1 Authentication Service

**Owns:** credentials, refresh/revocation records, authentication audit data.

**Operations:** registration/authentication endpoints, login, password recovery, token issuance/refresh/revocation, logout, credential verification.

**Internal components:** Authentication Router, Authentication Application Service, Password Hasher, Token Issuer/Validator, Token Repository, Authentication Audit Repository.

**Rules:** never store plaintext passwords; hash using an appropriate password-hashing algorithm; do not own customer profile/address records. Registration coordination with User Service shall use its API and an explicit failure/recovery policy; no shared database transaction is assumed.

### 9.2 User Service

**Owns:** customer profiles, customer account information, delivery addresses.

**Operations:** profile retrieval/update, address create/update/delete, default-address management, account status operations where authorized.

**Internal components:** User Router, Profile Service, Address Service, User Repository, Address Repository.

**Rules:** reference the Authentication Service identity; do not store credentials or validate passwords. Customer-specific resources require ownership checks.

### 9.3 Catalog Service

**Owns:** products, categories, product attributes/specifications, publication state, product image metadata.

**Operations:** product and category administration, product listing/search/filtering, product detail retrieval, product activation/deactivation.

**Internal components:** Product Router, Category Router, Catalog Application Service, Product Repository, Category Repository, Search/Filter component.

**Rules:** category functionality is part of Catalog Service. Catalog Service does not own stock quantities, payment prices/transactions, or reviews. It may expose product identifiers and descriptive information for other services.

### 9.4 Inventory Service

**Owns:** stock quantities, reservations, movements, adjustments, reservation expiry state.

**Operations:** availability lookup, stock adjustment, reservation, reservation release, reservation commitment, movement history, low-stock query.

**Internal components:** Inventory Router, Inventory Application Service, Reservation Manager, Stock Repository, Reservation Repository, Movement Repository, Expiry Worker.

**Rules:** stock shall not become negative; reservation/adjustment operations shall be concurrency-safe; reservation requests shall be idempotent; only Inventory Service modifies stock records. Expiry must account for uncertain payment outcomes before releasing stock.

### 9.5 Cart Service

**Owns:** carts, cart items, cart lifecycle.

**Operations:** create/retrieve cart, add/update/remove items, clear or mark cart after successful checkout according to the approved workflow.

**Internal components:** Cart Router, Cart Application Service, Cart Repository, Cart Item Repository, Catalog Client.

**Rules:** Cart Service is not the authority for final price or stock. Checkout revalidates current product status, price, promotion eligibility, and stock with the owning services.

### 9.6 Wishlist Service

**Owns:** wishlists and wishlist items.

**Operations:** create/retrieve wishlist, add/remove product references, prevent duplicate entries.

**Internal components:** Wishlist Router, Wishlist Application Service, Wishlist Repository, Wishlist Item Repository, Catalog Client.

**Rules:** product references are identifiers; no product catalog tables are copied into Wishlist database as authoritative data.

### 9.7 Pricing Service

**Owns:** base pricing configuration, tax/GST configuration, shipping charge configuration and calculation rules.

**Operations:** calculate item subtotals, tax, shipping, discounts supplied by Promotion Service, and checkout total breakdown.

**Internal components:** Pricing Router, Pricing Application Service, Tax Calculator, Shipping Calculator, Pricing Repository.

**Rules:** return a traceable breakdown and currency. The backend calculation is authoritative; client totals are never trusted. Exact tax rates and shipping rules come from approved business configuration.

### 9.8 Promotion Service

**Owns:** coupon definitions, discount rules, eligibility constraints, usage limits and usage records.

**Operations:** create/update/deactivate coupon, validate coupon, calculate discount result, record/consume usage according to approved checkout policy.

**Internal components:** Promotion Router, Promotion Application Service, Coupon Validator, Discount Calculator, Promotion Repository, Usage Repository.

**Rules:** Order/checkout orchestration consumes the service's validated result. Coupon reservation/consumption timing must be finalized in checkout design; do not assume a cross-service transaction.

### 9.9 Order Service

**Owns:** orders, order items, order status history, order address and price snapshots, persisted checkout workflow state.

**Operations:** checkout orchestration, order creation/retrieval/history, order status transitions, cancellation request/eligibility.

**Internal components:** Order Router, Checkout Coordinator, Order Application Service, Order Repository, Order Item Repository, Order State Manager, Workflow Repository.

**Rules:** Order Service is the authority for order lifecycle. It must not directly update Inventory or Payment databases. It coordinates through APIs and persists enough workflow state for recovery.

**Order status examples:** `PENDING_PAYMENT`, `CONFIRMED`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`. Return and refund statuses remain owned by Return and Payment Services respectively. Exact order transitions must be checked against approved requirements/user stories before implementation.

### 9.10 Payment Service

**Owns:** payment attempts, payment records/status, provider references/events, refund records/status, idempotency and reconciliation data.

**Operations:** payment initiation, provider order/reference creation, signature and provider-state verification, webhook processing, refund initiation/status, reconciliation.

**Internal components:** Payment Router, Payment Application Service, Provider Adapter, Payment Repository, Webhook Handler, Refund Manager, Reconciliation Worker, Provider Event Repository.

**Rules:** Razorpay Standard Checkout Test Mode or controlled mock; INR; backend verification is authoritative; verify provider signatures/webhooks; deduplicate provider events; make initiation/refund operations idempotent; never store real card numbers, CVVs, PINs, or OTPs. Payment Service owns payment/refund state; Order Service owns order state.

Existing business-specific rules in the source draft (such as attempt limits, payment completion window, capture behavior, and administrator approval for customer-requested refunds) must be checked against the locked SRS/Epics before being treated as implementation constants. Do not change an approved requirement in this LLD.

### 9.11 Return Service

**Owns:** return cases, return items, eligibility decisions, approval/rejection, return status history.

**Operations:** submit return request, retrieve return history, evaluate eligibility using Order Service data, approve/reject, coordinate approved refund with Payment Service, coordinate inventory disposition where applicable.

**Internal components:** Return Router, Return Application Service, Eligibility Evaluator, Return Repository, Return Item Repository, Approval Manager.

**Rules:** Return Service owns the return workflow. It does not own order state or refund transaction state. A return approval does not mean a refund has completed. Return window and eligibility rules must follow approved business requirements.

### 9.12 Review Service

**Owns:** product reviews, ratings, moderation records.

**Operations:** submit/update/list reviews, moderation, rating summary, verified-purchase checks through Order Service APIs where required.

**Internal components:** Review Router, Review Application Service, Review Repository, Moderation Manager, Rating Aggregator.

**Rules:** review eligibility and moderation must follow approved requirements. Review Service does not directly query Order or Catalog databases.

### 9.13 Notification Service

**Owns:** notification records, templates, delivery status and delivery attempts.

**Operations:** accept notification requests, select templates, send through email test integration, record outcomes, retry eligible failures.

**Internal components:** Notification Router, Notification Application Service, Template Manager, Email Adapter, Notification Repository, Delivery Worker.

**Rules:** critical notification work must be persisted before it is treated as durably accepted. Use bounded retries and idempotent delivery handling where possible. No message broker is mandatory initially.

---

## 10. Checkout and Distributed Workflow Design

### 10.1 Distributed Transaction Constraint

Checkout spans multiple independently owned databases. A single cross-service PostgreSQL transaction is not available and shall not be simulated through direct database access.

### 10.2 High-Level Checkout Sequence

1. Customer submits checkout through the Gateway.
2. Order Service validates cart ownership and retrieves cart data from Cart Service.
3. Order Service revalidates product status/details with Catalog Service.
4. Pricing Service calculates current subtotal, tax, shipping, and total.
5. Promotion Service validates applicable coupon and returns a discount result.
6. Inventory Service reserves required quantities with an expiry.
7. Order Service persists a pending order, item/price/address snapshots, and workflow state.
8. Payment Service initiates payment using Test Mode or the controlled mock.
9. Provider verification/webhook confirms the authoritative payment result.
10. Payment Service persists payment state and communicates the verified result to Order Service idempotently.
11. Order Service advances its order state.
12. Inventory Service commits or releases the reservation according to the approved workflow.
13. Notification Service processes the relevant notification through persisted work.

The precise ordering of pending-order creation, reservation, and payment initiation shall be finalized in the sequence design with failure recovery at every boundary.

### 10.3 Required Failure Scenarios

- Reservation failure prevents payment initiation.
- Payment initiation failure follows the approved failure path and releases stock only when safe.
- Uncertain payment outcome remains pending/reconcilable; do not blindly retry or release inventory.
- Payment success followed by Order Service failure is recovered through persisted payment state and idempotent order update.
- Duplicate/out-of-order webhook events are deduplicated and state-checked.
- Reservation expiry checks payment state before release where needed.
- Cancellation after payment coordinates Order, Payment, and Inventory APIs.
- Pending/failed refunds remain visible and reconcilable.
- Late successful payment after order expiry follows the approved automatic-refund policy.
- Additional successful capture follows the approved duplicate-capture refund policy.

### 10.4 State Ownership

- Order Service: order status and checkout workflow.
- Inventory Service: stock and reservation status.
- Payment Service: payment and refund transaction status.
- Return Service: return request status.

No service directly writes another service's state.

---

## 11. Payment and Webhook Processing Design

### 11.1 Provider Configuration

Use Razorpay Standard Checkout in Test Mode or a controlled payment mock if sandbox availability prevents the local demonstration. Currency is INR. Use provider test details only.

### 11.2 Payment Verification

A client redirect or client-provided success flag is not proof of payment. Payment Service shall verify signatures and authoritative provider payment state, including amount, currency, provider reference, and captured status as required by the provider contract.

### 11.3 Webhook Handling

- Read the raw request body required by the provider's signature procedure.
- Verify the webhook signature before processing.
- Identify and persist the provider event identifier.
- Deduplicate repeated events.
- Validate payment/provider references and permitted state transitions.
- Persist processing outcome.
- Acknowledge according to the provider's webhook contract.
- Handle out-of-order events safely and reconcile uncertain results.

### 11.4 Refund Processing

Payment Service validates refundable balance, initiates the provider/mock refund, persists provider references and refund state, and reconciles pending/failed outcomes. Administrator approval requirements must match the approved business requirements.

### 11.5 Sensitive Data

Never store real card numbers, CVVs, PINs, OTPs, or equivalent sensitive card-authentication data. Keep provider secrets outside source control and out of logs.

---

## 12. API Design Standards

### 12.1 Versioning

Public API routes use `/api/v1/`. The Gateway routes versioned requests to the owning service.

### 12.2 HTTP Methods

- `GET`: retrieve resources.
- `POST`: create resources or initiate operations.
- `PUT`: replace resources where appropriate.
- `PATCH`: partially update resources.
- `DELETE`: remove resources where permitted.

### 12.3 Contracts

Each service maintains its own request/response schemas and OpenAPI documentation. The API contract document shall define exact endpoints, methods, authorization, request/response fields, status codes, and error codes.

### 12.4 Error Responses

A common error envelope may be adopted after API contract review. Do not assume the draft examples are final. Errors shall be safe, stable, and must not expose stack traces, secrets, SQL, or internal hostnames.

---

## 13. Error Handling, Idempotency, and Recovery

### 13.1 Error Categories

Services shall distinguish validation, authentication, authorization, business-rule, not-found/conflict, database, downstream-service, external-provider, timeout, and unexpected internal errors.

### 13.2 Idempotency

Use idempotency or deduplication for operations such as inventory reservation/release, payment initiation, refund initiation, webhook processing, order confirmation, and reconciliation. Idempotency scope, key storage, expiry, and response replay behavior shall be defined per API.

### 13.3 Retry Policy

Retry only transient failures. Do not retry validation, authorization, or deterministic business failures. A timeout after a state-changing request is an uncertain result; query/reconcile using the operation's idempotency reference before retrying.

### 13.4 Compensation

Compensating actions must be explicit, persisted, idempotent, and owned by the service responsible for the affected state. Compensation failure must remain observable and recoverable.

---

## 14. Logging and Observability

Each service shall emit structured logs with timestamp, service name, log level, operation, correlation ID, error category, and relevant non-sensitive workflow references.

Do not log passwords, tokens, provider secrets, card data, or unnecessary personal information.

Initial observability requirements:

- Health and readiness endpoints.
- Database connectivity visibility.
- Correlation IDs propagated through service calls.
- Order/checkout workflow traceability.
- Payment, refund, and reconciliation visibility.
- Worker retry/failure visibility.

A centralized logging or distributed tracing platform is optional for the initial local demo and requires a separate implementation decision.

---

## 15. Testing Design

### 15.1 Unit Tests

Test domain rules, calculations, state transitions, validators, and service methods independently.

### 15.2 API Tests

Test request validation, response schemas, status codes, authentication, authorization, resource ownership, and error behavior.

### 15.3 Database Integration Tests

Test each service against its own isolated test database, including migrations, constraints, transaction behavior, and repository operations.

### 15.4 Contract and Service Integration Tests

Validate HTTP request/response contracts, timeouts, error mapping, authentication, and idempotency across service boundaries.

### 15.5 End-to-End Tests

Cover registration/login, product browsing, cart operations, checkout, reservation, successful/failed/uncertain payment, order state, cancellation, return, refund, and administrative operations according to approved requirements.

### 15.6 External Integration Tests

Use provider sandbox credentials or controlled mocks. Tests shall not depend on real payment credentials or production data.

---

## 16. Docker and Local Execution Design

### 16.1 Containerization

The API Gateway, deployable FastAPI services, and Django Admin Portal shall have appropriate container execution configurations.

### 16.2 PostgreSQL

The initial local environment may use one PostgreSQL container/server hosting separate logical databases for each database-owning service. Each service shall have its own database name, user, and restricted privileges. Separate PostgreSQL containers are not required for the initial local setup.

### 16.3 Docker Compose

Docker Compose shall define required application services, PostgreSQL, networks, volumes, environment configuration, health checks, and dependency startup behavior.

Application readiness shall be determined through health/readiness checks, not container start order alone.

### 16.4 Local Developer Operations

Developers shall be able to start the environment, apply each service's migrations, run individual service tests, access API documentation, run the Admin Portal, and inspect structured logs.

---

## 17. Jenkins CI Design

The initial Jenkins pipeline may include:

1. Source checkout.
2. Dependency installation.
3. Ruff lint/format validation.
4. Unit tests.
5. Service/database integration tests where configured.
6. Contract tests where configured.
7. Docker build validation.
8. Test result reporting.

Production deployment is outside the initial local-demo milestone.

---

## 18. Open Implementation Decisions

The following details require their respective design decisions and shall not contradict EC-SA-001:

- Exact service ports and local URLs.
- Exact API endpoint contracts and common error envelope.
- Service-to-service authentication mechanism and credential lifecycle.
- JWT algorithm, key management, claims, refresh and revocation policy.
- Exact checkout sequence and state machine.
- Inventory reservation duration and expiry recovery.
- Coupon reservation/consumption timing.
- Payment/refund state machine and reconciliation schedule.
- Durable worker implementation, locking, retry limits, and monitoring.
- Notification templates and retry policy.
- Shipping simulator/provider selection.
- Exact database schemas, indexes, and retention policies.
- Centralized logging/tracing implementation if required.

---

## 19. Acceptance Criteria

This LLD is ready for approval when:

- It aligns with EC-SA-001 v1.1 and the reviewed HLD.
- Monorepo and service structures are clear.
- API Gateway responsibilities and restrictions are clear.
- All 13 business services have correct ownership.
- Category is within Catalog Service; Reporting is not a mandatory service.
- Database-per-service ownership and local PostgreSQL hosting are clear.
- SQLAlchemy, Psycopg, and independent Alembic histories are defined.
- Synchronous HTTP, timeouts, safe retries, idempotency, and service authentication are addressed.
- Durable background work is not based solely on in-memory tasks.
- Checkout, payment, inventory, returns, and refunds have explicit state ownership and failure handling.
- Security, testing, logging, and local execution conventions are documented.
- Open implementation decisions are identified without changing approved requirements.

---

## 20. Document Status and Revision History

**Document ID:** EC-LLD-001  
**Document Name:** Low-Level Design Document  
**Version:** 1.1  
**Status:** Revised Draft for Review  
**Architecture Baseline:** EC-SA-001 v1.1 – Finalized  
**HLD Baseline:** EC-HLD-001 v1.1 – Revised Draft for Review  
**Approval Status:** Pending User Review and Approval

| Version | Status | Description |
|---|---|---|
| 1.0 | Draft for Review | Initial LLD draft |
| 1.1 | Revised Draft for Review | Aligned service boundaries, local database deployment, durable work processing, API Gateway/security boundaries, service-level ownership, and distributed workflow recovery with EC-SA-001 v1.1 |

**Note:** This document remains a draft until reviewed and explicitly approved. It does not authorize changes to approved SRS, Epics, User Stories, or Acceptance Criteria.
