# Component Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-CAD-001  
**Version:** 1.1 – Revised Draft for Review  
**Status:** Revised Draft for Review  
**Architecture Style:** Microservices Architecture  
**Business Model:** Single Vendor  
**API Version:** `/api/v1/`  
**Currency:** INR  
**Architecture Baseline:** EC-SA-001 v1.1 – Finalized  
**HLD Baseline:** EC-HLD-001 v1.1 – Revised Draft for Review

---

## 1. Introduction

### 1.1 Purpose

This document defines the component-level architecture of the E-Commerce Backend API. It identifies the major system components, their responsibilities, internal elements, data ownership, communication relationships, external integrations, and constraints.

It is subordinate to the finalized System Architecture Overview (EC-SA-001 v1.1) and shall remain consistent with the HLD and LLD.

### 1.2 Scope

This document covers:

- Customer and administrative client interfaces.
- FastAPI API Gateway.
- Thirteen business microservices.
- Django Admin Portal.
- Service-owned logical PostgreSQL databases.
- Inter-service HTTP clients and durable workers.
- Payment, email, and shipping integrations.
- Security, logging, health checks, and local deployment components.

### 1.3 Architecture Rules

- The API Gateway is an infrastructure component, not a business-domain service.
- The Django Admin Portal is an administrative client, not a core business data owner.
- Catalog Service owns both products and categories; there is no separate Category Service initially.
- Reporting is initially an Admin Portal capability using protected service APIs; there is no mandatory Reporting Service.
- Each database-owning service owns its data and migrations.
- Services communicate through APIs; no direct cross-service database access is permitted.
- Initial service communication is synchronous HTTP; no mandatory message broker.
- Critical background work uses persisted work/event records and controlled workers or polling where required.
- Each service authorizes its own operations and resources.

---

## 2. Technology Stack

| Area | Technology | Component responsibility |
|---|---|---|
| Language | Python | Backend implementation |
| Business APIs | FastAPI | Service APIs |
| Gateway | FastAPI | Routing and common edge policies |
| Validation | Pydantic v2 | Request/response contracts |
| Admin Portal | Django | Internal administration UI |
| Admin API support | Django REST Framework | Django-side API support where required |
| Database | PostgreSQL | Service-owned relational persistence |
| ORM | SQLAlchemy 2.x | Service database access |
| Driver | Psycopg 3 | PostgreSQL connectivity |
| Migrations | Alembic | Independent service migrations |
| Service HTTP client | HTTPX | Outbound REST calls |
| Testing | Pytest | Unit, API, integration, and workflow tests |
| API testing | Postman | Manual API validation |
| Code quality | Ruff | Linting and formatting |
| Containers | Docker | Application packaging |
| Local orchestration | Docker Compose | Local environment |
| CI | Jenkins | Build and test automation |
| Version control | Git/GitHub | Monorepo source control |

### 2.1 External Integrations

- Razorpay Standard Checkout in Test Mode or a controlled payment mock.
- Email test provider.
- Shipping simulator or selected provider; final selection remains open.

Provider SDKs and credentials shall be isolated behind the owning service's integration adapter.

---

## 3. System Component Overview

The system contains these logical layers:

1. Client Layer.
2. API Gateway Layer.
3. Business Microservice Layer.
4. Data Layer.
5. External Integration Layer.
6. Infrastructure and Operations Layer.

### 3.1 Client Layer

Components:

- Customer-facing client application.
- Django Admin Portal.
- API testing client used during development and validation.

Customer-facing client technology is outside this backend component document.

### 3.2 API Gateway Component

**Technology:** FastAPI.

Responsibilities:

- Receive customer and administrative API requests.
- Route versioned requests to the correct service.
- Apply configured edge authentication/token checks.
- Apply common request policies, CORS, and rate limits where configured.
- Enforce request-size and timeout policies.
- Propagate correlation IDs.
- Relay service responses and handle gateway-level errors.

Restrictions:

- No domain business logic.
- No direct database access.
- No replacement for service-level authorization.
- No authoritative order, inventory, payment, or refund state changes.

### 3.3 Business Microservice Layer

Each service owns its domain logic, API contracts, persistence, migrations, authorization rules, and service-level tests.

### 3.4 Data Layer

PostgreSQL is used for persistence. For local development, one PostgreSQL server/container may host separate logical databases. Each database-owning service uses its own credentials and privileges.

### 3.5 External Integration Layer

Contains provider adapters owned by the relevant business service. Payment integration belongs to Payment Service; email delivery belongs to Notification Service; shipping quote/calculation responsibility is coordinated through Pricing Service and the selected integration approach.

### 3.6 Infrastructure and Operations Layer

Contains Docker Compose, environment configuration, health/readiness checks, structured logs, correlation propagation, test configuration, and Jenkins CI.

---

## 4. Business Service Components

The initial architecture contains thirteen business services.

### 4.1 Authentication Service

**Owns:** credentials, refresh/revocation records, authentication audit data.

**Responsibilities:**

- Customer registration and login.
- Password hashing and verification.
- Access-token and refresh-token lifecycle.
- Logout and token revocation.
- Password recovery.
- Authentication identity and role/permission claims or references.

**Main components:**

- Authentication API Router.
- Authentication Application Service.
- Password Security Component.
- Token Issuer/Validator.
- Token Repository.
- Authentication Audit Repository.

**Dependencies and interactions:**

- Receives requests through API Gateway.
- Coordinates with User Service through its API when profile provisioning is required by registration.
- Does not own customer profile or address records.

### 4.2 User Service

**Owns:** customer profiles, account information, delivery addresses.

**Responsibilities:**

- Profile retrieval and updates.
- Customer account information/status.
- Address creation, update, deletion, and default-address management.

**Main components:**

- User API Router.
- User Application Service.
- Profile Repository.
- Address Repository.

**Dependencies and interactions:**

- Receives requests through API Gateway.
- Provides profile/address data to authorized services through APIs.
- Uses Authentication Service identity references; does not own credentials or password operations.

### 4.3 Catalog Service

**Owns:** products, categories, product attributes/specifications, publication state, product image metadata.

**Responsibilities:**

- Product creation, update, retrieval, listing, and publication.
- Product search, filtering, and sorting.
- Category creation, updates, hierarchy, and status.
- Product-category associations.
- Product descriptive and image metadata.

**Main components:**

- Product API Router.
- Category API Router.
- Catalog Application Service.
- Product Repository.
- Category Repository.
- Search/Filter Component.

**Dependencies and interactions:**

- Receives requests through API Gateway.
- Exposes product/category information to Cart, Order, Wishlist, Review, and other authorized consumers through APIs.
- Does not own stock quantities, payment prices/transactions, or review records.

**Boundary decision:** Category is a capability inside Catalog Service. No separate Category Service or Category database shall be created initially.

### 4.4 Inventory Service

**Owns:** stock quantities, reservations, stock movements, adjustments, reservation expiry state.

**Responsibilities:**

- Stock availability.
- Stock adjustments.
- Reservation creation, expiry, release, and commitment.
- Inventory movement history.
- Low-stock information.

**Main components:**

- Inventory API Router.
- Inventory Application Service.
- Reservation Manager.
- Stock Repository.
- Reservation Repository.
- Movement Repository.
- Expiry Worker/Poller.

**Dependencies and interactions:**

- Receives requests through API Gateway.
- Receives reservation/release/commit requests from Order Service.
- May provide stock availability to authorized consumers.
- Coordinates with Return Service through APIs for approved stock disposition where required.

**Rules:** Inventory Service is the only authority permitted to modify stock and reservation records. Operations must be concurrency-safe and idempotent.

### 4.5 Cart Service

**Owns:** carts, cart items, cart lifecycle.

**Responsibilities:**

- Cart creation and retrieval.
- Add/update/remove cart items.
- Cart ownership and quantity validation.
- Checkout preparation.

**Main components:**

- Cart API Router.
- Cart Application Service.
- Cart Repository.
- Cart Item Repository.
- Catalog Client.

**Dependencies and interactions:**

- Uses Catalog API for product status/details where needed.
- Exposes cart information to Order Service for checkout.
- Does not own authoritative product prices, promotions, or inventory quantities.

### 4.6 Wishlist Service

**Owns:** wishlists and wishlist items.

**Responsibilities:**

- Create/retrieve wishlist.
- Add/remove product references.
- Prevent duplicate wishlist entries.

**Main components:**

- Wishlist API Router.
- Wishlist Application Service.
- Wishlist Repository.
- Wishlist Item Repository.
- Catalog Client.

**Dependencies and interactions:**

- Uses Catalog API for product references/details when required.
- Does not duplicate Catalog persistence.

### 4.7 Pricing Service

**Owns:** pricing configuration, tax/GST configuration, shipping charge configuration and calculation rules.

**Responsibilities:**

- Item subtotal calculation.
- Tax calculation.
- Shipping charge calculation/application.
- Checkout price breakdown and totals.
- Applying a validated promotion result supplied by Promotion Service.

**Main components:**

- Pricing API Router.
- Pricing Application Service.
- Tax Calculator.
- Shipping Calculator.
- Pricing Repository.

**Dependencies and interactions:**

- May retrieve product pricing inputs from Catalog API if pricing is not supplied by an approved trusted source.
- Receives validated promotion information from checkout orchestration.
- Returns a traceable price breakdown to Order Service.

### 4.8 Promotion Service

**Owns:** coupon definitions, discount rules, eligibility, usage limits, usage records.

**Responsibilities:**

- Coupon creation/update/activation.
- Coupon validation and eligibility.
- Discount calculation.
- Usage limit and expiry validation.
- Coupon usage recording.

**Main components:**

- Promotion API Router.
- Promotion Application Service.
- Coupon Validator.
- Discount Calculator.
- Promotion Repository.
- Usage Repository.

**Dependencies and interactions:**

- Exposes validation/discount APIs to checkout orchestration.
- Uses customer/order/cart context supplied through APIs for eligibility.
- Owns coupon rules and usage records; does not own orders or cart persistence.

### 4.9 Order Service

**Owns:** orders, order items, order status history, order address/price snapshots, checkout workflow state.

**Responsibilities:**

- Checkout coordination.
- Order creation and retrieval.
- Order history.
- Order state transitions.
- Cancellation eligibility and requests.
- Order item and total snapshots.

**Main components:**

- Order API Router.
- Checkout Coordinator.
- Order Application Service.
- Order Repository.
- Order Item Repository.
- Order State Manager.
- Workflow Repository.

**Dependencies and interactions:**

- Cart Service: retrieve and validate cart contents.
- Catalog Service: revalidate product status and details.
- Pricing Service: calculate authoritative checkout totals.
- Promotion Service: validate coupon/discount.
- Inventory Service: reserve, release, or commit stock.
- Payment Service: initiate and verify payment outcomes through APIs.
- User Service: retrieve customer/address information where required.
- Notification Service: request customer notifications.

**Rules:** Order Service owns order lifecycle and persisted checkout orchestration state. It does not write to other services' databases.

### 4.10 Payment Service

**Owns:** payments, payment attempts, provider events, refunds, idempotency records, reconciliation records, payment audit data.

**Responsibilities:**

- Payment initiation.
- Provider order/reference mapping.
- Payment verification.
- Webhook signature verification and processing.
- Payment state management.
- Refund initiation and status.
- Reconciliation of uncertain/delayed outcomes.

**Main components:**

- Payment API Router.
- Payment Application Service.
- Provider Adapter.
- Payment Repository.
- Webhook Handler.
- Refund Manager.
- Reconciliation Worker.
- Provider Event Repository.

**Dependencies and integrations:**

- Order Service through authenticated APIs.
- Razorpay Test Mode or controlled payment mock.
- Notification Service for payment/refund notification requests where required.

**Rules:**

- Backend-verified provider state is authoritative.
- Verify signatures and provider references.
- Deduplicate provider events.
- Use idempotency for payment/refund operations.
- Keep payment/refund states separate from order states.
- Never store real card numbers, CVVs, PINs, or OTPs.

Existing payment attempt limits, payment window, capture behavior, and refund-approval rules shall be confirmed against approved requirements before implementation constants are set.

### 4.11 Return Service

**Owns:** return cases, return items, eligibility decisions, approvals/rejections, return status history.

**Responsibilities:**

- Return request creation.
- Eligibility evaluation using Order Service data.
- Return approval/rejection.
- Return status tracking.
- Coordination with Payment Service for approved refunds.
- Coordination with Inventory Service for approved stock disposition where applicable.

**Main components:**

- Return API Router.
- Return Application Service.
- Eligibility Evaluator.
- Return Repository.
- Return Item Repository.
- Approval Manager.

**Dependencies and interactions:**

- Order Service: order/item details and cancellation/return eligibility context.
- Payment Service: refund initiation/status through API.
- Inventory Service: stock disposition through API.
- Notification Service: return status notification.

**Rules:** Return Service owns return workflow state. Payment Service owns refund transaction state. Order Service owns order state.

### 4.12 Review Service

**Owns:** product reviews, ratings, moderation records.

**Responsibilities:**

- Review submission/update/listing.
- Review moderation.
- Rating aggregation.
- Verified-purchase checks through Order Service API where required.

**Main components:**

- Review API Router.
- Review Application Service.
- Review Repository.
- Moderation Manager.
- Rating Aggregator.

**Dependencies and interactions:**

- Catalog Service for product reference validation.
- Order Service for purchase verification where required.
- User Service identity references for author ownership.

### 4.13 Notification Service

**Owns:** notification records, templates, delivery status, delivery attempts.

**Responsibilities:**

- Accept notification requests.
- Select/render templates.
- Send email through the selected email test provider.
- Track delivery status and failures.
- Retry eligible failures with bounded policy.

**Main components:**

- Notification API Router.
- Notification Application Service.
- Template Manager.
- Email Adapter.
- Notification Repository.
- Delivery Worker/Poller.

**Dependencies and integrations:**

- Called by Order, Payment, Return, and other authorized services.
- Integrates with the selected email test provider.
- Uses persisted work records for durable processing where required.

**Rules:** Do not rely solely on untracked in-memory background tasks for critical notifications. A message broker is not mandatory initially.

---

## 5. API Gateway Component and Route Ownership

The Gateway exposes versioned routes and forwards them to the service that owns the business capability.

| Route prefix (proposed) | Owning service |
|---|---|
| `/api/v1/auth/` | Authentication |
| `/api/v1/users/` | User |
| `/api/v1/products/`, `/api/v1/categories/` | Catalog |
| `/api/v1/inventory/` | Inventory |
| `/api/v1/cart/` | Cart |
| `/api/v1/wishlist/` | Wishlist |
| `/api/v1/pricing/` | Pricing |
| `/api/v1/coupons/` | Promotion |
| `/api/v1/orders/` | Order |
| `/api/v1/payments/` | Payment |
| `/api/v1/returns/` | Return |
| `/api/v1/reviews/` | Review |
| `/api/v1/notifications/` | Notification |

Exact endpoints and administrative route exposure shall be defined in the API specification. A generic `/admin/` route shall not imply a separate Admin business service.

---

## 6. Django Admin Portal Component

### 6.1 Technology and Role

The internal Admin Portal is implemented using Django (and Django REST Framework where required for portal-side API functionality). It is an administrative client, not a core business data owner.

### 6.2 Portal Components

- Administrator login/session interface.
- Admin dashboard.
- Product/category management screens.
- Inventory management screens.
- Order management screens.
- Payment monitoring screens.
- Refund approval interface where authorized.
- Coupon/promotion management screens.
- Review moderation screens.
- Return management screens.
- Reporting views.
- Protected Backend API Client.

### 6.3 Communication

**Django Admin Portal → API Gateway → Authorized Business Service → Service-Owned Database**

Django shall not directly connect to or modify core service databases. Business rules, authorization, and state transitions remain in the owning backend services.

### 6.4 Security

- Backend services validate administrator identity/permissions for each sensitive operation.
- Sensitive operations require appropriate permissions.
- Portal session authentication does not replace backend authorization.
- Administrative actions shall be auditable by the owning service.

---

## 7. Reporting Capability

### 7.1 Initial Design

Reporting is initially implemented as a capability within the Django Admin Portal. It retrieves operational summaries by calling protected APIs of the owning services.

### 7.2 Example Reporting Views

- Sales/order summary.
- Revenue/payment summary.
- Product performance.
- Inventory summary.
- Customer summary.
- Refund/return summary.
- Coupon usage summary.

### 7.3 Constraints

- No mandatory Reporting microservice or reporting database in the initial implementation.
- No direct cross-service database queries.
- API aggregation must account for partial service availability and response latency.
- Any future reporting projection/read model requires an explicit design defining source data, ownership, refresh, and consistency behavior.

---

## 8. Database Component Architecture

### 8.1 Logical Database Allocation

| Service | Logical database ownership |
|---|---|
| Authentication | Credentials, refresh/revocation, authentication audit |
| User | Profiles, addresses |
| Catalog | Products, categories, attributes, image metadata |
| Inventory | Stock, reservations, movements, adjustments |
| Cart | Carts, cart items |
| Wishlist | Wishlists, wishlist items |
| Pricing | Pricing, tax, shipping configuration |
| Promotion | Coupons, discount rules, usage records |
| Order | Orders, items, order state history, snapshots, checkout workflow |
| Payment | Payments, attempts, provider events, refunds, idempotency, reconciliation |
| Return | Return cases, items, approvals, return state history |
| Review | Reviews, ratings, moderation |
| Notification | Notifications, templates, delivery state/attempts |

### 8.2 Local PostgreSQL Deployment

One PostgreSQL server/container may host the separate logical databases in the local environment. Each service uses a separate database name and least-privilege credentials. Separate server/container instances are not required for the initial local setup.

### 8.3 Database Access Flow

`API Router → Application/Service Layer → Repository Layer → SQLAlchemy 2.x → Psycopg 3 → Service-Owned Logical Database`

### 8.4 Migration and Ownership Rules

- Each service maintains its own Alembic migration history.
- A service migrates only its own database.
- No cross-service foreign keys or direct joins across service databases.
- Store external service identifiers and required immutable snapshots where appropriate.
- Never create a second authoritative owner for another service's data.
- Use local transactions and database constraints within the service boundary.

---

## 9. Standard Internal Service Components

Each FastAPI business service follows this component flow:

1. API Router.
2. Dependencies and identity/permission checks.
3. Pydantic Request/Response Schemas.
4. Application/Domain Service.
5. Repository.
6. SQLAlchemy Model.
7. Service-Owned PostgreSQL Database.

Additional technical components:

- Configuration and secrets loading.
- HTTP clients for other services.
- Provider adapters where applicable.
- Structured logging and correlation middleware.
- Exception handlers.
- Health/readiness endpoints.
- Alembic migration configuration.
- Unit/API/integration tests.
- Persisted worker/poller components where durable background processing is needed.

Shared code may provide technical utilities, but must not share domain repositories, business rules, or database models across service boundaries.

---

## 10. Inter-Service Communication Architecture

### 10.1 Initial Communication

Synchronous HTTP REST APIs using HTTPX for outbound calls. No mandatory RabbitMQ/Kafka broker in the initial implementation.

### 10.2 Communication Rules

- Use documented APIs and configured service URLs.
- Authenticate internal service calls.
- Apply explicit connection/read/total timeouts.
- Propagate correlation IDs.
- Validate response contracts.
- Use idempotency/deduplication for state-changing operations.
- Retry only transient failures and only when safe.
- Treat timeout after a state-changing request as an uncertain outcome until verified.
- Do not silently report success when a downstream service failed.

### 10.3 High-Level Relationships

- Order → Cart, Catalog, User, Pricing, Promotion, Inventory, Payment, Notification.
- Cart → Catalog as required for product status/details.
- Wishlist → Catalog as required for product status/details.
- Review → Catalog and Order APIs as required for product/purchase validation.
- Return → Order, Payment, Inventory, Notification APIs.
- Payment → external payment provider and Order API for verified outcome coordination.
- Notification ← authorized requests from business services; Notification → email provider.
- Django Admin Portal → Gateway → authorized business services.

These are logical interaction relationships. Detailed call direction, payloads, and endpoint contracts belong in API and sequence design documents. Avoid circular synchronous call chains; the service that owns a workflow coordinates it.

### 10.4 Durable Work Without a Broker

Critical asynchronous work uses persisted work/event records and controlled workers/polling with bounded retries, idempotency, and recoverable states. In-memory background tasks alone are not sufficient for critical payment, refund, reservation-expiry, reconciliation, or notification work.

---

## 11. Checkout Component Interaction

### 11.1 High-Level Flow

1. Customer submits checkout through the API Gateway.
2. Order Service retrieves and validates the customer's cart through Cart Service.
3. Order Service revalidates product status/details through Catalog Service.
4. Pricing Service calculates current subtotal, tax, shipping, and total.
5. Promotion Service validates eligible coupon/discount rules.
6. Inventory Service validates and reserves stock with an expiry.
7. Order Service persists a pending order, item/price/address snapshots, and workflow state.
8. Payment Service initiates payment through Razorpay Test Mode or the controlled mock.
9. Provider payment result is verified by Payment Service.
10. Payment Service persists payment state and sends an idempotent verified result to Order Service.
11. Order Service updates order state.
12. Inventory Service commits or releases the reservation according to the approved workflow.
13. Notification Service processes the relevant notification using persisted work.

The exact order of pending-order creation, stock reservation, and payment initiation shall be finalized in the checkout sequence design.

### 11.2 Failure Handling

- Stock reservation failure prevents payment initiation.
- Payment failure is recorded and reservation release occurs only when safe.
- Uncertain payment result remains pending/reconcilable.
- Payment success followed by order update failure is recovered idempotently.
- Duplicate/out-of-order webhooks are deduplicated and state-checked.
- Reservation expiry checks payment status where necessary before release.
- Cancellation after payment coordinates Order, Payment, and Inventory APIs.
- Pending/failed refunds remain visible for reconciliation.
- Late successful payments and additional captures follow the approved automatic-refund policies.

---

## 12. Return and Refund Component Interaction

1. Customer submits a return request.
2. Return Service obtains order/item information from Order Service.
3. Return Service evaluates eligibility and persists the return case.
4. Authorized staff approve or reject the return.
5. For an approved refund, Return Service requests Payment Service to initiate the refund.
6. Payment Service owns the provider refund operation and refund transaction state.
7. Return Service updates its own workflow based on the result.
8. Inventory Service is called for approved stock disposition where applicable.
9. Notification Service sends the appropriate update.

Return status, order status, and refund status remain separate state machines owned by Return, Order, and Payment Services respectively.

---

## 13. External Integration Components

### 13.1 Payment Provider

Payment Service owns the Razorpay Standard Checkout Test Mode or controlled mock adapter.

Responsibilities:

- Provider order/reference creation.
- Payment signature verification.
- Provider payment status verification.
- Webhook signature verification and event handling.
- Refund initiation and status retrieval.
- Idempotency and reconciliation.

Only provider test details are used for the local demo. Real card numbers, CVVs, PINs, and OTPs are never stored.

### 13.2 Email Provider

Notification Service owns the email adapter, template rendering, delivery records, and bounded retry handling. Provider selection remains open.

### 13.3 Shipping Provider or Simulator

Pricing Service owns the shipping calculation/application of shipping quotes. A simulator/provider may be integrated through an adapter; final provider selection remains open. A separate Shipping microservice is not required by the approved architecture.

### 13.4 Product Image/File Storage

Catalog Service owns product image metadata. Initial storage approach and any future object-storage integration shall be documented separately. File storage must not create cross-service database ownership.

---

## 14. Security Components

### 14.1 Authentication

Authentication Service owns credentials and token lifecycle. Use secure password hashing and a documented JWT access/refresh strategy.

### 14.2 Authorization

- Role/permission checks.
- Customer resource ownership validation.
- Administrator permission checks.
- Service-to-service identity validation.
- Authorization within the service that owns the resource/state.

### 14.3 API Security

- Pydantic request validation.
- Explicit CORS.
- Configured rate limiting.
- Request-size limits.
- Safe error responses.
- Secrets outside source control.
- Parameterized SQL/ORM operations.
- HTTPS for production environments.

### 14.4 Payment Security

- Verify provider payment and webhook signatures.
- Validate provider reference, amount, and currency.
- Deduplicate webhook events.
- Use idempotency for payment/refund operations.
- Never store sensitive card authentication data.
- Maintain audit records without logging secrets.

---

## 15. Logging, Health, and Observability Components

### 15.1 Structured Logging

Each service logs timestamp, service name, level, operation, correlation ID, error category, and relevant non-sensitive workflow identifiers.

### 15.2 Correlation

Gateway establishes or propagates a correlation ID. Internal HTTP calls forward it. Logs must not include passwords, tokens, provider secrets, or card data.

### 15.3 Health and Readiness

Services expose health/readiness checks. Readiness should reflect required dependencies where appropriate and should not be inferred solely from container startup.

### 15.4 Initial Observability Scope

The local demo requires service health visibility, structured logs, correlation propagation, and visibility into payment/checkout recovery. Centralized logging and distributed tracing platforms are future implementation choices, not mandatory components in this document.

---

## 16. Deployment Component Architecture

### 16.1 Local Containers

Docker Compose manages:

- FastAPI API Gateway.
- Required FastAPI business services.
- Django Admin Portal.
- PostgreSQL server/container with separate logical service databases.
- Supporting test integrations where needed.
- Environment configuration, networks, volumes, and health checks.

### 16.2 PostgreSQL Local Layout

One PostgreSQL server/container can host multiple separate logical databases, with a separate user/credential and privileges for each service. Separate PostgreSQL containers/instances are not required for the initial local setup.

### 16.3 Jenkins CI

Initial stages may include source checkout, dependency installation, Ruff checks, unit tests, integration/contract tests where configured, Docker build validation, and test result reporting.

Production deployment is outside the initial local-demo milestone.

---

## 17. Component Dependency and Ownership Rules

- API Gateway routes and applies edge policies; it does not own business logic.
- Each business service owns its domain logic and data.
- Each database-owning service owns its logical database and migration history.
- No direct cross-service database access.
- Catalog owns both products and categories.
- Authentication owns credentials; User owns profiles and addresses.
- Inventory owns stock and reservations.
- Order owns order lifecycle and checkout workflow state.
- Payment owns payment and refund transaction state.
- Return owns return cases and return workflow state.
- Pricing owns pricing/tax/shipping calculations and configuration.
- Promotion owns coupon/discount rules and usage records.
- Notification owns notification records and delivery tracking.
- Django Admin Portal accesses backend capabilities through protected APIs.
- Reporting initially aggregates through protected APIs; it is not a separate mandatory service.
- External provider integration is isolated behind the responsible service's adapter.
- Shared technical utilities must not create hidden cross-service business or database dependencies.

---

## 18. Architecture Constraints and Future Considerations

### 18.1 Initial Constraints

- Single-vendor business model.
- Microservices in a monorepo.
- FastAPI business services and Gateway.
- Pydantic v2.
- PostgreSQL with service-level logical database ownership.
- Local one-server/multiple-database PostgreSQL approach.
- SQLAlchemy 2.x, Psycopg 3, Alembic.
- Synchronous HTTP REST communication.
- No mandatory message broker initially.
- Persisted work records and controlled workers/polling for durable background processing.
- Django Admin Portal through protected APIs only.
- Razorpay Test Mode or controlled payment mock; INR.
- No storage of real card numbers, CVVs, PINs, or OTPs.
- Docker Compose local execution and Jenkins CI.
- Initial delivery is local demo and project-lead review.

### 18.2 Future Options

Potential later enhancements include message broker adoption, centralized logging, distributed tracing, cloud deployment, production payment integration, object storage, caching, search infrastructure, advanced analytics/read models, backup/recovery automation, and independent database servers where justified. These are not initial delivery commitments and require separate review.

---

## 19. Component Architecture Acceptance Criteria

This document is ready for approval when:

- All major components are identified.
- All thirteen business services have clear responsibilities and ownership.
- Catalog includes Category; no separate Category Service is implied.
- Reporting is correctly scoped as an initial Admin Portal capability.
- API Gateway and Django Admin Portal are distinguished from business services.
- Database ownership and local PostgreSQL deployment are correct.
- Service communication, durable work, and failure handling align with EC-SA-001.
- Checkout, payment, return, refund, and inventory state ownership is clear.
- Security and external integration responsibilities are documented.
- Deployment and observability scope match the local-demo boundary.
- The component design does not alter approved SRS/Epics/User Stories.

---

## 20. Document Status and Revision History

**Document ID:** EC-CAD-001  
**Document Name:** Component Architecture Document  
**Version:** 1.1  
**Status:** Revised Draft for Review  
**Architecture Baseline:** EC-SA-001 v1.1 – Finalized  
**HLD Baseline:** EC-HLD-001 v1.1 – Revised Draft for Review  
**Approval Status:** Pending User Review and Approval

| Version | Status | Description |
|---|---|---|
| 1.0 | Draft for Review | Initial component architecture draft |
| 1.1 | Revised Draft for Review | Aligned component catalogue, removed separate Category and mandatory Reporting services, corrected data ownership, local database deployment, API Gateway/Admin Portal roles, communication, durable work, and distributed workflow responsibilities |

**Change Control:** Any change affecting approved business requirements, user stories, acceptance criteria, payment rules, or architecture decisions must be reviewed and explicitly approved before implementation.

**Note:** This document remains a draft until reviewed and explicitly approved.
