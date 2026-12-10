# High-Level Architecture Document (HLD)

**Document ID:** EC-HLD-001  
**Project ID:** EC-001  
**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.1 – Revised Draft for Review  
**Business Model:** Single Vendor  
**Architecture Style:** Microservices Architecture  
**Backend Framework:** FastAPI  
**Validation Framework:** Pydantic v2  
**Database:** PostgreSQL  
**API Version:** v1  
**Currency:** INR  
**Status:** Revised Draft for Review  
**Architecture Baseline:** EC-SA-001, Version 1.1 – Finalized

---

## 1. Introduction

### 1.1 Purpose

This document defines the High-Level Architecture of the E-Commerce Backend API. It translates the approved System Architecture Overview (EC-SA-001 v1.1) into a high-level view of system components, service boundaries, communication, data ownership, major workflows, security, integrations, deployment, and operational considerations.

Detailed API contracts, database schemas, service-level designs, security configurations, workflow sequences, and deployment settings shall be maintained in their respective design documents.

### 1.2 Project Overview

The project is a single-vendor online shopping platform. One business owns and manages the catalog, categories, inventory, pricing, promotions, orders, payments, customer services, and administrative operations.

Customers can register and authenticate, manage profiles and delivery addresses, browse products, manage carts and wishlists, apply eligible promotions, place orders, make test payments, track orders, request eligible cancellations and returns, and submit product reviews.

Administrators and authorized staff use a Django-based Admin Portal to manage operational activities through protected backend APIs.

### 1.3 Architecture Objectives

The architecture shall:

- Separate business capabilities into independently structured services.
- Establish clear service responsibilities and ownership of business data.
- Expose versioned REST APIs through a common API Gateway.
- Prevent direct cross-service database access.
- Secure customer, administrator, and service-to-service operations.
- Support reliable order, inventory, payment, return, and refund workflows.
- Support independent service testing and integration testing.
- Support Docker-based local development.
- Support Jenkins-based build and test automation.
- Isolate external provider integrations from core business rules.

### 1.4 Scope and Delivery Boundary

The initial delivery target is a complete local-development demonstration and project-lead review by 31 December 2026.

The initial milestone includes local execution, service integration, automated testing, and demonstration readiness. Production hosting, live payment processing, production-scale availability, and production operations are outside this initial milestone and require subsequent approval.

---

## 2. Architecture Style and Principles

### 2.1 Selected Architecture

The project shall use Microservices Architecture. Business capabilities are separated into services with explicit responsibilities, APIs, and data ownership.

The codebase shall use a monorepo. A monorepo does not make the application a monolith: each service remains independently structured, configured, tested, and responsible for its own data.

### 2.2 Architecture Principles

- Domain-oriented service boundaries.
- Single responsibility and high cohesion.
- Loose coupling through documented APIs.
- Database ownership per service.
- No direct cross-service database queries or writes.
- API-first design and versioned contracts.
- Service-level authorization in addition to gateway-level checks.
- Secure service-to-service communication and least privilege.
- Idempotency for operations that may be retried or delivered more than once.
- Explicit timeouts and safe retry policies for remote calls.
- Local transactions within a service; API coordination and compensation across services.
- Configuration through environment variables or managed configuration.
- Independent service tests and migration histories.
- No shared business tables across service ownership boundaries.

### 2.3 Benefits and Trade-offs

The selected style supports independent development, clear domain ownership, fault containment, and future independent scaling.

It also introduces network latency and failure, distributed workflow complexity, independent database management, service authentication, observability requirements, and greater integration-testing and deployment effort. These costs shall be addressed through explicit contracts, timeouts, idempotency, persisted workflow state, structured logging, and automated tests.

---

## 3. Technology Stack and Responsibilities

| Area | Technology | Responsibility |
|---|---|---|
| Programming language | Python | Backend implementation |
| Business service framework | FastAPI | REST APIs for business microservices |
| API Gateway | FastAPI | Common API entry point, routing, and shared edge policies |
| Validation | Pydantic v2 | Request/response validation and serialization |
| Admin Portal | Django | Internal administration portal |
| Admin API support | Django REST Framework | API functionality within Django where required |
| Database | PostgreSQL | Relational persistence |
| ORM | SQLAlchemy 2.x | Service-owned database operations |
| PostgreSQL driver | Psycopg 3 | Database connectivity |
| Migrations | Alembic | Independent migration history per service database |
| Containers | Docker | Application and supporting-service containerization |
| Local orchestration | Docker Compose | Local development environment |
| Automated testing | Pytest | Unit, API, integration, and workflow tests |
| API validation | Postman | Manual API and workflow validation |
| Code quality | Ruff | Linting and formatting |
| CI | Jenkins | Agreed build, quality-check, test, and image-build automation |
| Version control | Git and GitHub | Monorepo and collaboration |

### 3.1 External Integrations

Initial integration targets:

- Razorpay Standard Checkout in Test Mode, or a controlled payment mock if sandbox setup blocks the local demonstration.
- Email test service.
- Shipping simulator or selected provider; final provider selection remains open.

Provider-specific SDKs, credentials, and request/response handling shall be isolated behind service-level integration modules. Provider details shall not be spread through core business logic.

---

## 4. High-Level System Architecture

The system is represented by the following logical layers:

1. Client Layer.
2. API Gateway Layer.
3. Business Microservice Layer.
4. Data Layer.
5. External Integration Layer.
6. Infrastructure and DevOps Layer.

### 4.1 Client Layer

Contains:

- Customer-facing client application.
- Django-based internal Admin Portal.

Customer API traffic shall enter through the API Gateway. The Admin Portal shall communicate with backend services through protected APIs via the Gateway. The customer-facing client technology is outside the scope of this backend HLD.

### 4.2 API Gateway Layer

A FastAPI-based API Gateway shall provide the common entry point for client-facing and administrative API requests.

Responsibilities:

- Route requests to the appropriate service.
- Apply API version routing.
- Apply common request policies.
- Enforce or validate access-token requirements at the edge.
- Apply rate limiting where configured.
- Propagate correlation/request identifiers.
- Apply request-size and timeout policies.
- Forward service responses and apply consistent gateway-level error handling.

The API Gateway is an infrastructure component, not a business-domain microservice. It shall not implement catalog, cart, order, payment, inventory, or other domain business rules. Each receiving service remains responsible for authorization of its own operations and resources. Gateway checks do not replace service-level authorization.

### 4.3 Business Microservice Layer

Each business service shall own its business logic and data, expose documented APIs, validate requests, enforce authorization, manage its own persistence and migrations, and maintain service-level logs, health endpoints, and tests.

### 4.4 Data Layer

PostgreSQL shall persist business data. Each database-owning service shall own a separate logical database and control access to it. Other services shall use the owning service's APIs rather than connecting to its database.

### 4.5 External Integration Layer

Contains adapters or clients for payment, email, and shipping providers. Provider credentials shall be supplied through environment-based configuration and shall not be committed to source control.

### 4.6 Infrastructure and DevOps Layer

The initial local infrastructure includes Docker, Docker Compose, PostgreSQL, environment configuration, health/readiness checks, structured logging, and Jenkins for agreed CI activities.

---

## 5. Service Catalogue and Responsibilities

The API Gateway is an infrastructure entry point, not a business-domain service. The Django Admin Portal is an administrative client application, not an owner of core business data. A separate Admin and Reporting microservice is not mandatory for the initial implementation.

### 5.1 Authentication Service

Owns identity credentials and authentication lifecycle data.

Responsibilities:

- Customer registration and login.
- Password hashing and password recovery.
- Access-token and refresh-token lifecycle.
- Logout and token-revocation strategy.
- Credential validation.
- Identity and role/permission claims or references.

Customer profile and delivery-address data belong to the User Service, not the Authentication Service.

### 5.2 User Service

Responsibilities:

- Customer profiles and profile updates.
- Customer account information and status.
- Delivery addresses.
- Customer-facing account data.

Authentication credentials remain owned by the Authentication Service.

### 5.3 Catalog Service

Responsibilities:

- Product creation, updates, publication, and details.
- Product SKU and catalog attributes.
- Product search, filtering, sorting, and listing.
- Category creation and management.

Categories are part of the Catalog domain in the initial design. A separate Category Service is not required unless a future domain need justifies it.

### 5.4 Inventory Service

Responsibilities:

- Stock availability.
- Stock adjustments.
- Inventory reservations and reservation expiry.
- Reservation release and stock commitment.
- Stock movement history.
- Low-stock information.

Inventory Service is the authority for available and reserved quantities.

### 5.5 Cart Service

Responsibilities:

- Cart creation and retrieval.
- Adding, updating, and removing cart items.
- Cart item quantity validation.
- Cart ownership and lifecycle.

Cart Service is not the authority for final product prices or stock availability. Checkout shall revalidate those values with their owning services.

### 5.6 Wishlist Service

Responsibilities:

- Creating and retrieving customer wishlists.
- Adding and removing wishlist products.

Wishlist functionality is independent of cart and order persistence.

### 5.7 Pricing Service

Responsibilities:

- Base pricing and pricing configuration.
- Tax/GST calculations.
- Shipping charge calculation or application of shipping quotes.
- Checkout price breakdown and totals.

The service shall return a traceable price breakdown. Detailed tax and shipping rules shall be defined in the relevant requirements and design documents.

### 5.8 Promotion Service

Responsibilities:

- Coupon creation and management.
- Coupon validation and eligibility.
- Discount calculation rules.
- Usage limits and usage tracking.

Promotion Service owns coupon rules and usage records. Checkout orchestration shall use its validated discount result when calculating totals. The exact coupon reservation/consumption point shall be defined in the checkout workflow design.

### 5.9 Order Service

Responsibilities:

- Checkout orchestration.
- Order creation and order-item snapshots.
- Order history and order details.
- Order status lifecycle.
- Cancellation eligibility and cancellation requests.
- Order tracking/status information.

Order Service owns the order lifecycle. It coordinates with Cart, Catalog, Pricing, Promotion, Inventory, and Payment services through APIs. It shall not directly access their databases.

### 5.10 Payment Service

Responsibilities:

- Payment initiation.
- Razorpay Test Mode or controlled mock integration.
- Payment verification.
- Webhook signature verification and event processing.
- Payment attempts and payment status.
- Refund execution through the selected provider/mock.
- Payment reconciliation and audit records.

Payment Service is the authority for payment and refund transaction states. Order Service is the authority for order states. These states remain separate and are coordinated through defined APIs and workflows.

### 5.11 Return Service

Responsibilities:

- Return requests.
- Return eligibility evaluation using order information.
- Return approval and rejection.
- Return status tracking.
- Coordination of approved returns with Order and Payment services.

Return Service owns the return case and workflow. Payment Service owns the actual refund transaction and provider interaction.

### 5.12 Review Service

Responsibilities:

- Product reviews and ratings.
- Review moderation.
- Rating summaries.

Rules for verified purchases, duplicate reviews, and moderation permissions shall be defined in detailed requirements and API design.

### 5.13 Notification Service

Responsibilities:

- Notification records and delivery status.
- Order, payment, refund, and return notification handling.
- Email provider integration.
- Retry and failure recording for notification delivery.

For the initial implementation, notifications may be triggered through synchronous service calls or a persistent local worker/polling mechanism. Critical notification work shall not rely solely on an untracked in-memory background task.

### 5.14 Reporting Capability

The Django Admin Portal may initially display operational summaries by calling protected service APIs. A separate Reporting microservice is not mandatory for the initial local demonstration.

If reporting later requires independent aggregation, read models, or reporting workloads, a dedicated reporting service/projection may be designed. It must not bypass service data ownership.

---

## 6. Application Architecture and Internal Layers

Each FastAPI business microservice shall follow a consistent layered structure. Folder names may vary where justified, but responsibilities shall remain clear.

Typical request flow:

**Client → API Gateway → FastAPI Router → Dependencies → Pydantic Schema → Service Layer → Repository Layer → SQLAlchemy → Psycopg 3 → Service-Owned PostgreSQL Database**

### 6.1 Router Layer

- Defines endpoints and HTTP methods.
- Accepts path, query, and body parameters.
- Invokes application/service logic.
- Maps application results to HTTP responses.
- Avoids complex business rules and direct SQL operations.

### 6.2 Dependency Layer

- Provides database sessions.
- Resolves authenticated identity.
- Enforces reusable permission dependencies.
- Provides configured service clients and reusable dependencies.

### 6.3 Pydantic Schema Layer

- Defines request and response contracts.
- Validates input.
- Serializes output.
- Separates API schemas from persistence models.

### 6.4 Service Layer

- Implements business rules.
- Coordinates repositories.
- Validates business conditions.
- Coordinates remote service calls.
- Controls local transaction boundaries.

### 6.5 Repository Layer

- Encapsulates persistence queries.
- Performs permitted operations against the service-owned database.
- Does not access another service's database.

### 6.6 Model Layer

- Defines SQLAlchemy persistence models.
- Defines relationships within the service's own data boundary.
- Defines database constraints and indexes.

### 6.7 Core and Infrastructure Layer

- Configuration and settings.
- Security helpers.
- Logging and correlation IDs.
- Exception mapping.
- Database session management.
- HTTP client configuration.
- Health/readiness endpoints.
- Service-level constants.

---

## 7. Service Communication

### 7.1 Initial Communication Decision

The initial implementation shall use synchronous HTTP REST communication between services. A message broker such as RabbitMQ or Kafka is not part of the initial mandatory architecture.

HTTPX may be used for outbound service calls.

### 7.2 Communication Rules

- Services shall communicate only through documented APIs.
- Service URLs shall be externalized through configuration.
- Every outbound call shall have explicit connection and response timeouts.
- Responses shall be validated against expected contracts.
- Errors shall be mapped to explicit service-level outcomes.
- Retries shall be limited to transient failures and used only when the operation is safe to retry.
- Non-idempotent operations shall use idempotency keys or equivalent deduplication.
- Correlation IDs shall be propagated across service calls.
- Internal service endpoints shall require authenticated service identity.
- Long chains of synchronous calls should be avoided where practical.
- A downstream failure shall not be silently treated as a successful business operation.

### 7.3 Initial Communication Relationships

- Order Service coordinates with Cart, Catalog, Pricing, Promotion, Inventory, and Payment services.
- Cart Service may call Catalog for product status or summary as needed; final checkout validation remains authoritative at checkout.
- Inventory Service owns stock reservation, release, expiry, and commitment.
- Payment Service communicates with Razorpay or the controlled mock.
- Return Service coordinates with Order and Payment services.
- Notification Service integrates with the email test provider.
- Django Admin Portal communicates with backend services through the API Gateway.

Exact endpoint-level contracts and call sequences shall be defined in API Contract and workflow design documents.

### 7.4 Failure Handling

For remote calls:

- Set explicit timeouts.
- Distinguish validation/business errors from network and provider errors.
- Do not retry validation or authorization failures.
- Retry only transient failures when idempotency makes the retry safe.
- Record failed or uncertain operations for reconciliation.
- Avoid silently converting downstream failures into successful business operations.

### 7.5 Durable Background Work Without a Broker

Where durable asynchronous processing is required, use persisted work/event records and a controlled worker or polling process. Do not rely solely on in-memory FastAPI background tasks or untracked service-local scheduled jobs for critical work.

The persisted record shall provide sufficient state to identify pending, processing, completed, and failed work, with bounded retries and operational visibility. Detailed worker ownership, locking, retry policy, and recovery behavior shall be defined in the relevant implementation design.

Future adoption of a message broker requires an architecture change review covering event ownership, delivery guarantees, retries, dead-letter handling, and idempotent consumers.

---

## 8. Database Architecture and Data Ownership

### 8.1 Database-per-Service Principle

Each database-owning microservice shall own and control its business data. A service is the sole authority for writes to its owned data.

Other services shall retrieve required information through the owning service's API. No service may directly query or update another service's tables.

### 8.2 Local PostgreSQL Deployment

For local development, one PostgreSQL server/container may host multiple separate logical databases, with service-specific users/credentials and privileges. Each service shall connect only to its own database.

This is a local infrastructure optimization and does not combine service ownership. Separate PostgreSQL server instances may be considered for later environments where isolation, scale, availability, or operational requirements justify them.

### 8.3 Logical Database Allocation

| Service | Owned data |
|---|---|
| Authentication | Credentials, refresh/revocation records, authentication audit data |
| User | Customer profiles and addresses |
| Catalog | Products, categories, product attributes, publication information |
| Inventory | Stock, reservations, movements, adjustments |
| Cart | Carts and cart items |
| Wishlist | Wishlists and wishlist items |
| Pricing | Pricing and tax configuration |
| Promotion | Coupons, discount rules, and usage records |
| Order | Orders, order items, and order status history |
| Payment | Payments, attempts, refunds, provider events, idempotency and reconciliation records |
| Return | Return requests and return workflow records |
| Review | Reviews, ratings, and moderation records |
| Notification | Notification records, delivery status, and delivery attempts |

The Admin Portal shall not own or directly modify core business tables. Reporting projections, if introduced, must be explicitly designed as read models with defined data sources and refresh behavior.

### 8.4 Database Access and Migrations

- Use service-specific database credentials with least privilege.
- Manage migrations independently with Alembic for each FastAPI service database.
- Do not share SQLAlchemy persistence models across service ownership boundaries.
- Use local transactions for changes within one service database.
- Use API workflows and compensation for business operations spanning services.
- Define indexes, constraints, retention, and backup expectations in the detailed database design.

---

## 9. Django Administration Portal

Django shall provide the internal administration portal.

Communication flow:

**Django Admin Portal → API Gateway → Authorized Backend Microservice → Service-Owned Database**

### 9.1 Django Responsibilities

- Administration screens and navigation.
- Administrator portal authentication/session handling.
- API client integration.
- Displaying backend service responses.
- Administrative workflow presentation.

### 9.2 Backend Service Responsibilities

- Authoritative authentication and authorization validation.
- Business rules and validation.
- Database operations.
- Audit records.
- State transitions.

### 9.3 Security Rules

- Backend services shall validate administrative access.
- Sensitive operations shall require appropriate permissions.
- Django shall not bypass backend authorization.
- Django shall not directly connect to or modify core service databases.
- Administrative operations shall use protected APIs and be authorized by the receiving service.

---

## 10. Order, Inventory, and Payment Workflow Architecture

### 10.1 General Principle

Order, inventory, payment, and return data are owned by different services. They cannot be committed through one shared PostgreSQL transaction. The workflow shall therefore use explicit states, idempotent operations, persisted results, and compensating actions.

### 10.2 High-Level Checkout Workflow

The detailed endpoint sequence shall be defined in the checkout workflow design. At a high level:

1. Customer submits a checkout request through the API Gateway.
2. Order Service coordinates checkout and validates cart ownership and contents through Cart Service.
3. Current product status and required product information are revalidated with Catalog Service.
4. Pricing Service calculates a traceable price breakdown using current pricing, tax, and shipping rules.
5. Promotion Service validates applicable coupon eligibility and discount rules.
6. Inventory Service validates and reserves requested quantities with a defined reservation expiry.
7. Order Service creates and persists a pending order with immutable item and price snapshots.
8. Payment Service initiates payment using Razorpay Test Mode or the controlled mock.
9. Payment is verified through backend provider verification and authenticated webhook processing.
10. After confirmed payment, Order Service transitions the order to the appropriate confirmed/processing state.
11. Inventory reservation is committed according to the defined stock lifecycle.
12. Notification Service initiates the applicable customer notification through the supported durable processing approach.

The exact ordering of pending-order creation, inventory reservation, and payment initiation shall be finalized in the detailed sequence design, including recovery behavior for failure at each step.

### 10.3 Failure and Compensation Rules

The design shall explicitly cover:

- **Inventory reservation fails:** Do not proceed with payment initiation; return an appropriate checkout error.
- **Payment fails:** Record the failed attempt and release the inventory reservation when safe.
- **Payment outcome is uncertain:** Keep the order/payment in a pending or reviewable state; verify with the provider or reconcile before retrying payment or releasing stock.
- **Payment succeeds but order update fails:** Persist the verified payment result and retry/reconcile the order update idempotently. Do not create a second payment.
- **Duplicate webhook:** Deduplicate using provider event/payment identifiers and process the event idempotently.
- **Reservation expires:** Apply an explicit expiry policy and reconcile against payment status before releasing stock where necessary.
- **Cancellation after payment:** Order Service validates cancellation eligibility; Payment Service handles refund execution; Inventory Service handles stock disposition according to the approved cancellation policy.
- **Refund pending or failed:** Keep refund state separate from order/return state and provide retry/reconciliation handling.
- **Late successful payment after order expiry:** Apply the approved automatic full-refund policy; do not reactivate the expired order.
- **Additional successful capture:** Initiate an automatic refund for the additional capture and retain an auditable record.

### 10.4 State Ownership

- Order Service owns order status.
- Inventory Service owns stock and reservation status.
- Payment Service owns payment and refund status.
- Return Service owns return request status.

No service shall unilaterally write another service's state.

---

## 11. Payment Architecture

### 11.1 Initial Integration

Use Razorpay Standard Checkout in Test Mode, or a controlled payment mock if the sandbox is unavailable for the local demonstration.

Currency: INR.

Only provider test credentials and test payment details shall be used. The application shall never store real customer card numbers, CVVs, PINs, or OTPs.

### 11.2 Payment Service Responsibilities

- Payment initiation.
- Provider order/reference mapping.
- Payment attempts and status.
- Signature verification.
- Provider webhook authentication and processing.
- Duplicate and out-of-order event handling.
- Refund initiation and status.
- Reconciliation and audit records.

### 11.3 Payment Rules

- Backend-verified status is authoritative; a client-side success redirect is not proof of payment.
- Verify provider signatures using the provider's documented procedure.
- Authenticate webhook requests and persist event identifiers before acknowledging successful processing, as appropriate to the provider contract.
- Handle duplicate and out-of-order events safely.
- Use idempotency for payment initiation and refund operations.
- Keep payment status separate from order status.
- Reconcile uncertain or delayed outcomes.
- Never store sensitive card authentication data.

Detailed provider configuration, webhook contracts, state transitions, and test scenarios shall be defined in the Payment Design document.

---

## 12. Return and Refund Architecture

Return Service owns return cases, eligibility evaluation, approval/rejection, and return status.

Order Service remains the authority for order state and provides order information through its API. Payment Service remains the authority for refund transaction state and provider interaction.

High-level return flow:

1. Customer submits a return request.
2. Return Service obtains required order information through Order Service.
3. Return Service evaluates eligibility and records the return case.
4. Authorized staff approve or reject the request.
5. For an approved refund, Return Service coordinates with Payment Service.
6. Payment Service initiates and tracks the refund with the provider or controlled mock.
7. Return Service updates its return workflow based on the returned result.
8. Notification Service sends applicable status notifications.

Return status and refund status shall remain separate. A return being approved does not mean that a refund has completed. Detailed eligibility rules, item inspection, inventory disposition, and refund policies shall be specified in the Return and Refund requirements/design.

---

## 13. Security Architecture

The system shall implement the following controls:

- JWT-based authentication with a documented access-token and refresh-token lifecycle.
- Secure password hashing using an appropriate password-hashing algorithm.
- Role-based access control and permission checks.
- Resource ownership checks for customer-specific data.
- Service-level authorization in addition to Gateway checks.
- Authenticated service-to-service communication.
- Service-specific database credentials and least privilege.
- Pydantic request validation and safe response serialization.
- Parameterized SQL through SQLAlchemy.
- Environment-based secrets; no credentials in source control.
- Explicit CORS policy for known client origins.
- Rate limiting at appropriate edge/service boundaries.
- Payment webhook signature verification.
- Idempotency for sensitive operations.
- Audit logging for sensitive administrative and financial actions.
- Safe error responses that do not expose secrets or internal stack traces.
- Correlation IDs for request traceability.

Detailed token claims, role/permission matrix, service identity mechanism, secret rotation, and security test cases shall be defined in the Security Design document.

---

## 14. External Integration Architecture

### 14.1 Payment Provider

Payment Service shall integrate with Razorpay Standard Checkout in Test Mode or a controlled mock.

Initial project configuration:

- Test Mode only.
- Currency: INR.
- Credit-card and debit-card test flows using provider test details.
- Automatic capture where supported by the agreed test configuration.
- Backend verification of captured payment before order confirmation.
- Verified webhook processing and idempotent event handling.

Real card data shall not be stored by the application.

### 14.2 Email Provider

Notification Service shall integrate with the selected email test service. Provider selection and configuration remain implementation details to be finalized.

### 14.3 Shipping Provider

Shipping charges are calculated/applied through Pricing Service using configured rules or a shipping quote. The shipping simulator/provider selection remains open. Shipping integration shall not create a separate business service unless a later architecture decision requires it.

---

## 15. Deployment Architecture

### 15.1 Local Development

Docker Compose shall manage the initial local environment, including:

- FastAPI API Gateway.
- Required FastAPI business microservices.
- Django Admin Portal.
- PostgreSQL server/container hosting separate logical databases for database-owning services.
- Supporting integration/test services as required.
- Health and readiness checks.
- Environment-based configuration.
- Structured logs and correlation IDs.

A single PostgreSQL server/container hosting separate logical databases is the approved local approach. Separate PostgreSQL server instances are not required for the initial local setup.

Application readiness shall not be inferred solely from container startup. Services shall expose suitable health/readiness checks and handle dependency unavailability safely.

### 15.2 CI Pipeline

Jenkins shall execute the agreed pipeline stages:

1. Source checkout.
2. Dependency installation.
3. Static checks and formatting validation where configured.
4. Unit tests.
5. Integration tests.
6. Docker build validation.
7. Test result reporting.

The exact pipeline and deployment automation shall be defined in the CI/CD design.

### 15.3 Initial Delivery Boundary

The initial delivery includes local development, service integration, automated testing, local demonstration, and project-lead review. Production hosting and live payment processing are deferred until after project-lead review and explicit approval.

---

## 16. Logging, Health Checks, and Observability

Each service shall maintain structured logs containing, as applicable:

- Service name.
- Request/correlation ID.
- Operation name.
- Timestamp.
- Log level.
- Error category.
- Relevant workflow reference identifiers, without exposing secrets or sensitive payment data.

The architecture shall support:

- Service health and readiness checks.
- Error visibility.
- Request correlation across service calls.
- Payment workflow tracing.
- Order and inventory workflow tracing.
- Logging of retries, uncertain outcomes, and compensation failures.

Centralized logging and distributed tracing implementation are not mandatory components of the initial baseline; they may be selected later if required by project scope. Any additional observability platform shall be documented as an implementation decision.

---

## 17. Non-Functional Architecture Considerations

### 17.1 Performance

Services shall use appropriate query optimization, database connection management, pagination, and request timeouts. Performance targets shall be defined in the non-functional requirements and validated through testing.

### 17.2 Scalability

Services shall be independently structured and deployable, allowing future independent scaling where justified. Production-scale capacity is not part of the initial local-demo acceptance boundary.

### 17.3 Reliability

Services shall handle network failures, provider failures, database failures, duplicate operations, uncertain outcomes, and compensation failures. Critical workflows shall persist sufficient state for recovery and reconciliation.

### 17.4 Maintainability

Each service shall maintain its own code structure, configuration, dependencies where appropriate, migrations, and tests. Shared libraries shall be limited to technical utilities and shall not create shared ownership of business logic or persistence models.

### 17.5 Testability

Services shall support independent unit and API tests, contract/integration tests, and end-to-end workflow tests. External integrations shall support test credentials or controlled mocks.

### 17.6 Security

Security shall be enforced at the Gateway and within each service. Sensitive operations shall be authorized by the service that owns the affected resource or state.

---

## 18. Architecture Constraints and Decisions

The following decisions are inherited from the approved System Architecture Overview EC-SA-001 v1.1 and are binding for this HLD:

- Single-vendor business model.
- Microservices architecture managed in a monorepo.
- FastAPI business services.
- Pydantic v2 validation and serialization.
- FastAPI-based API Gateway as an infrastructure entry point, not a business-domain service.
- Django Admin Portal communicating only through protected backend APIs.
- Database-per-service ownership.
- For local development, one PostgreSQL server/container may host multiple separate logical databases with service-specific credentials and privileges.
- No direct cross-service database access.
- SQLAlchemy 2.x, Psycopg 3, and independent Alembic migrations.
- Initial synchronous HTTP REST communication.
- No mandatory message broker in the initial implementation.
- Persisted work/event records and controlled worker/polling for durable background work where required.
- HTTP timeouts, safe retry rules, idempotency, correlation IDs, and authenticated internal service calls.
- Explicit workflow states and compensating actions for distributed checkout/order/inventory/payment operations.
- Authentication Service owns credentials; User Service owns profiles and addresses.
- Catalog Service owns products and categories; no separate Category Service initially.
- Order Service owns order lifecycle.
- Inventory Service owns stock and reservation lifecycle.
- Payment Service owns payment and refund transaction states.
- Return Service owns return cases and workflow.
- Reporting is initially an Admin Portal capability using protected service APIs; no mandatory dedicated Reporting microservice.
- Razorpay Test Mode or a controlled payment mock.
- INR.
- No storage of real card numbers, CVVs, PINs, or OTPs.
- Docker and Docker Compose for local development.
- Jenkins, Pytest, Git, and GitHub for agreed engineering workflows.
- Initial delivery is a local-development demonstration and project-lead review; production hosting and live payment processing are deferred.

---

## 19. Open Implementation Decisions

The following details are not fixed by the HLD and shall be finalized in the appropriate detailed design documents without contradicting EC-SA-001:

- Exact service port allocation and local service URLs.
- Service-to-service authentication mechanism and credential lifecycle.
- JWT signing algorithm, key management, claims, and refresh-token policy.
- API Gateway routing configuration and edge authentication details.
- Exact checkout state machine and endpoint sequence.
- Inventory reservation duration, expiry, and stock-commit policy.
- Coupon reservation/consumption timing.
- Payment and refund state machines and reconciliation schedule.
- Durable worker implementation, polling interval, locking, and retry limits.
- Notification templates and delivery retry policy.
- Shipping simulator/provider selection and shipping business rules.
- Reporting API aggregation and any future read-model design.
- Centralized logging and distributed tracing implementation, if needed.
- Repository-level dependency and configuration management.

These are implementation-level decisions, not permission to change the approved service ownership or architecture principles.

---

## 20. Document Acceptance Criteria

This HLD is ready for approval when:

- It aligns with the approved EC-SA-001 v1.1 architecture baseline.
- Business service boundaries and responsibilities are clear.
- API Gateway and Django Admin Portal roles are correctly distinguished from business services.
- Database ownership and local PostgreSQL deployment are accurately defined.
- Inter-service communication and no-message-broker constraints are documented.
- Durable background processing expectations are addressed.
- Checkout, order, inventory, payment, return, and refund responsibilities are clear.
- Distributed failure handling, idempotency, and compensation are addressed.
- Security boundaries and external integration responsibilities are described.
- Local deployment and initial delivery scope are documented.
- Open implementation decisions are identified without contradicting the approved baseline.

---

## 21. Document Status and Revision History

**Document ID:** EC-HLD-001  
**Document Name:** High-Level Architecture Document  
**Project ID:** EC-001  
**Version:** 1.1  
**Status:** Revised Draft for Review  
**Architecture Baseline:** EC-SA-001, Version 1.1 – Finalized  
**Approval Status:** Pending User Review and Approval

### Revision History

| Version | Status | Description |
|---|---|---|
| 1.0 | Draft for Review | Initial HLD draft |
| 1.1 | Revised Draft for Review | Aligned service boundaries, database deployment, API Gateway role, communication, durable background processing, workflow ownership, and local delivery scope with approved EC-SA-001 v1.1 |

**Note:** This document remains a draft until reviewed and explicitly approved. Detailed service APIs, database schemas, security configurations, workflow implementation, and deployment settings shall be defined in their respective documents.
