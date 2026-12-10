# System Architecture Overview

**Document ID:** EC-SA-001\
**Project ID:** EC-001\
**Project Name:** E-Commerce Backend API -- Online Shopping Management
System\
**Version:** 1.1 -- Revised Draft for Review\
**Business Model:** Single Vendor\
**Architecture Style:** Microservices Architecture\
**Backend Framework:** FastAPI\
**Validation Framework:** Pydantic v2\
**Database:** PostgreSQL\
**API Version:** v1\
**Currency:** INR\
**Status:** Revised Draft for Review\
**Supersedes:** Version 1.0 -- Draft for Review

------------------------------------------------------------------------

## 1. Introduction

### 1.1 Purpose

This document describes the high-level system architecture of the
E-Commerce Backend API. It defines the architecture style, logical
system components, service responsibilities, technology
responsibilities, communication patterns, data ownership, application
layers, security principles, external integrations, and local execution
approach.

Detailed API contracts, database schemas, service-level designs,
deployment configurations, and test cases shall be maintained in their
respective design documents.

### 1.2 Project Overview

The project is a single-vendor e-commerce system. One company owns and
manages the catalog, categories, inventory, pricing, orders, payments,
customer services, and administrative operations.

Customers can register and authenticate, manage profiles and addresses,
browse and search products, manage carts and wishlists, apply eligible
promotions, place orders, make test payments, track orders, request
eligible cancellations and returns, and submit product reviews.

Administrators and authorized staff can manage catalog data, inventory,
promotions, orders, returns, refunds, and operational information
through a Django-based Admin Portal.

### 1.3 Architecture Objectives

The architecture shall:

-   Use independently structured and deployable business services.
-   Establish clear service responsibilities and data ownership.
-   Expose versioned REST APIs through a common API Gateway.
-   Prevent direct cross-service database access.
-   Secure customer, administrator, and service-to-service operations.
-   Support reliable order, inventory, and payment workflows.
-   Support automated unit, API, integration, and workflow testing.
-   Support Docker-based local execution.
-   Support Jenkins-based build and test automation.
-   Keep external provider integrations isolated from core business
    rules.

### 1.4 Scope Boundary

The initial delivery target is a complete local-development
demonstration review by 31 December 2026. Production
hosting, live payment processing, production-scale availability, and
production operations are outside this milestone.

------------------------------------------------------------------------

## 2. Architecture Style and Principles

### 2.1 Selected Architecture

The application shall use Microservices Architecture. Business
capabilities shall be separated into services with explicit
responsibilities, APIs, and data ownership.

A monorepo shall be used to manage the codebase. A monorepo does not
make the application a monolith: services remain independently
structured and have their own configuration, tests, API boundaries, and
data ownership.

### 2.2 Architecture Benefits

The selected style supports:

-   Independent service development and release.
-   Clear business capability boundaries.
-   Service-level scaling opportunities.
-   Fault containment between services.
-   Independent data ownership.
-   Flexibility to evolve service implementations.

### 2.3 Architecture Trade-offs

The project must account for:

-   Network failures and latency.
-   Distributed business workflows and compensation.
-   Service discovery and configuration.
-   Independent database migrations and backups.
-   Authentication and authorization across service boundaries.
-   Distributed logging and request tracing.
-   Local orchestration and deployment complexity.
-   Integration and end-to-end testing complexity.

### 2.4 Architecture Principles

-   Domain-oriented service boundaries.
-   Single responsibility and high cohesion.
-   Loose coupling through documented APIs.
-   Database ownership per service.
-   No direct cross-service database queries or writes.
-   API-first design and versioned contracts.
-   Secure communication and least privilege.
-   Idempotency for operations that may be retried or delivered more
    than once.
-   Explicit timeouts and error handling for remote calls.
-   Configuration through environment variables or managed
    configuration.
-   Independent service tests and migrations.
-   No shared business tables across services.

------------------------------------------------------------------------

## 3. Technology Stack and Responsibilities

### 3.1 Programming Language and Frameworks

-   **Python:** Primary backend programming language.
-   **FastAPI:** REST APIs for the API Gateway and business
    microservices.
-   **Django:** Internal administration portal.
-   **Django REST Framework:** API functionality within the Django
    application where required.
-   **Pydantic v2:** Request/response validation, serialization, and
    settings validation.

### 3.2 Data Layer

-   **PostgreSQL:** Relational database engine.
-   **SQLAlchemy 2.x:** ORM mapping, query construction, and database
    operations in FastAPI services.
-   **Psycopg 3:** PostgreSQL driver.
-   **Alembic:** Independent schema migration management for each
    database-owning service.

### 3.3 Infrastructure and Engineering

-   **Docker:** Containerization of applications and supporting
    components.
-   **Docker Compose:** Local development orchestration.
-   **Git and GitHub:** Source control, pull requests, reviews, and
    documentation.
-   **Jenkins:** Agreed build, quality-check, test, and image-build
    automation.
-   **Pytest:** Unit, API, integration, and workflow tests.
-   **Postman:** Manual API and workflow validation.
-   **Ruff:** Linting and formatting.
-   **MyPy:** Static type checking where adopted.

### 3.4 External Integrations

Initial integration targets:

-   Razorpay Standard Checkout in Test Mode, or a controlled payment
    mock if sandbox setup blocks the local demonstration.
-   Email test service.
-   Shipping simulator or a selected shipping provider; final provider
    selection remains open.

External-provider SDKs and request/response handling shall be isolated
behind service-level integration modules. Provider-specific details
shall not be spread through core business logic.

------------------------------------------------------------------------

## 4. High-Level System Components

### 4.1 Client Layer

The client layer contains:

-   Customer-facing client application.
-   Django-based internal Admin Portal.

Customer requests shall enter through the API Gateway. The Admin Portal
shall call protected backend APIs through the Gateway. The client
application technology is outside the backend scope of this document.

### 4.2 API Gateway Layer

A FastAPI-based API Gateway shall provide the common entry point for
client-facing and administrative API requests.

Responsibilities:

-   Route requests to the appropriate service.
-   Apply API version routing.
-   Enforce common request policies.
-   Validate or enforce access-token requirements at the edge.
-   Apply rate limiting where configured.
-   Propagate correlation/request identifiers.
-   Apply request-size and timeout policies.
-   Forward service responses using consistent gateway-level error
    handling.

The Gateway shall not implement catalog, cart, order, payment,
inventory, or other domain business rules. Each receiving service
remains responsible for authorization of its own business operations and
resources. Gateway authentication checks do not replace service-level
authorization.

### 4.3 Business Microservice Layer

Each business microservice shall:

-   Own its business logic and data.
-   Expose documented APIs.
-   Validate incoming requests.
-   Enforce authorization for its resources and operations.
-   Handle its own persistence and migrations.
-   Apply explicit timeouts when calling other services.
-   Maintain service-level logs, health endpoints, and tests.

### 4.4 Data Layer

PostgreSQL shall persist business data. Each database-owning service
shall own its database and control access to it. Other services must use
that service's APIs rather than connecting to its database.

### 4.5 External Integration Layer

This layer contains adapters/clients for payment, email, and shipping
providers. Provider credentials shall be configuration-driven and must
not be committed to source control.

### 4.6 Infrastructure Layer

The local infrastructure includes Docker, Docker Compose, PostgreSQL,
environment configuration, health checks, structured logging, and
Jenkins for agreed CI tasks.

------------------------------------------------------------------------

## 5. Service Catalogue and Responsibilities

The API Gateway is an infrastructure entry point, not a business-domain
service. The Django Admin Portal is an administrative client
application, not an owner of core business data.

### 5.1 Authentication Service

Owns identity credentials and authentication lifecycle data.

Responsibilities:

-   Customer registration and login.
-   Password hashing and password recovery.
-   Access-token and refresh-token lifecycle.
-   Logout/token revocation strategy.
-   Authentication credential validation.
-   Identity and role/permission claims or references.

The service shall not become the owner of customer profile and
delivery-address data; those belong to the User Service.

### 5.2 User Service

Responsibilities:

-   Customer profiles and profile updates.
-   Customer account information and status.
-   Delivery addresses.
-   Customer-facing account data.

Authentication credentials remain owned by the Authentication Service.

### 5.3 Catalog Service

Responsibilities:

-   Product creation, updates, publication, and details.
-   Product SKU and catalog attributes.
-   Product search, filtering, sorting, and listing.
-   Category creation and management.

Categories are part of the catalog domain in the initial design; a
separate Category Service is not required unless a future domain need
justifies it.

### 5.4 Inventory Service

Responsibilities:

-   Stock availability.
-   Stock adjustments.
-   Inventory reservations and reservation expiry.
-   Reservation release and stock commitment.
-   Stock movement history.
-   Low-stock information.

Inventory Service is the authority for available and reserved
quantities.

### 5.5 Cart Service

Responsibilities:

-   Cart creation and retrieval.
-   Adding, updating, and removing cart items.
-   Cart item quantity validation.
-   Cart ownership and lifecycle.

The cart is not the authority for final product price or stock
availability. Checkout must revalidate those values with their owning
services.

### 5.6 Wishlist Service

Responsibilities:

-   Creating and retrieving customer wishlists.
-   Adding and removing wishlist products.

Wishlist functionality is independent of cart and order persistence.

### 5.7 Pricing Service

Responsibilities:

-   Base pricing and pricing configuration.
-   Tax/GST calculations.
-   Shipping charge calculation or application of shipping quotes.
-   Checkout price breakdown and totals.

The service shall return a traceable price breakdown. The final tax and
shipping business rules must be defined in the pricing
requirements/design.

### 5.8 Promotion Service

Responsibilities:

-   Coupon creation and management.
-   Coupon validation and eligibility.
-   Discount calculation rules.
-   Usage limits and usage tracking.

Promotion Service owns coupon rules and usage records. Pricing/checkout
orchestration shall use its validated discount result when calculating
totals. The exact reservation/consumption point for a coupon shall be
defined in the checkout workflow design.

### 5.9 Order Service

Responsibilities:

-   Checkout orchestration.
-   Order creation and order item snapshots.
-   Order history and order details.
-   Order status lifecycle.
-   Cancellation eligibility and cancellation requests.
-   Order tracking/status information.

Order Service owns the order lifecycle. It coordinates with Cart,
Catalog, Pricing, Promotion, Inventory, and Payment services through
APIs. It does not directly access their databases.

### 5.10 Payment Service

Responsibilities:

-   Payment initiation.
-   Razorpay Test Mode or controlled mock integration.
-   Payment verification.
-   Webhook signature verification and event processing.
-   Payment attempts and payment status.
-   Refund execution through the selected provider/mock.
-   Payment reconciliation and audit records.

Payment Service is the authority for payment and refund transaction
states. Order Service is the authority for order states. The two states
must remain separate and be coordinated through defined APIs and
workflows.

### 5.11 Return Service

Responsibilities:

-   Return requests.
-   Return eligibility evaluation using order information.
-   Return approval and rejection.
-   Return status tracking.
-   Coordination of approved returns with Order and Payment services.

Return Service owns the return case and its workflow. Payment Service
owns the actual refund transaction and provider interaction.

### 5.12 Review Service

Responsibilities:

-   Product reviews and ratings.
-   Review moderation.
-   Rating summaries.

Rules for verified purchases, duplicate reviews, and moderation
permissions shall be defined in the detailed requirements/API design.

### 5.13 Notification Service

Responsibilities:

-   Notification records and delivery status.
-   Order, payment, refund, and return notification handling.
-   Email provider integration.
-   Retry and failure recording for notification delivery.

For the initial implementation, notifications may be triggered through
synchronous service calls or a persistent local worker/polling
mechanism. Critical notification work shall not rely solely on an
untracked in-memory background task.

### 5.14 Reporting Capability

The Django Admin Portal may initially display operational summaries by
calling protected service APIs. A separate Admin and Reporting
microservice is not mandatory for the initial local demonstration.

If reporting later requires independent aggregation, read models, or
reporting workloads, a dedicated reporting service/projection can be
designed. It must not bypass service data ownership.

------------------------------------------------------------------------

## 6. Application Architecture and Internal Layers

Each FastAPI microservice shall follow a consistent layered structure.
The precise folder structure may vary slightly when a service has a
justified need, but responsibilities must remain clear.

Typical request flow:

**Client → API Gateway → FastAPI Router → Dependencies → Pydantic Schema
→ Service Layer → Repository Layer → SQLAlchemy → Psycopg 3 →
Service-Owned PostgreSQL Database**

### 6.1 Router Layer

-   Defines endpoints and HTTP methods.
-   Accepts path, query, and body parameters.
-   Invokes application/service logic.
-   Maps application results to HTTP responses.

Routers should remain thin and should not contain complex business rules
or direct SQL operations.

### 6.2 Dependency Layer

-   Provides database sessions.
-   Resolves authenticated identity.
-   Enforces reusable permission dependencies.
-   Provides service clients and other reusable dependencies.

### 6.3 Pydantic Schema Layer

-   Defines request and response contracts.
-   Validates input.
-   Serializes output.
-   Separates API schemas from persistence models.

### 6.4 Service Layer

-   Implements business rules.
-   Coordinates repositories.
-   Validates business conditions.
-   Coordinates remote service calls.
-   Controls local transaction boundaries.

### 6.5 Repository Layer

-   Encapsulates persistence queries.
-   Creates, retrieves, updates, and deletes records where allowed.
-   Does not access another service's database.

### 6.6 Model Layer

-   Defines SQLAlchemy persistence models.
-   Defines local entity relationships.
-   Defines database constraints and indexes.

### 6.7 Core/Infrastructure Layer

-   Configuration and settings.
-   Security helpers.
-   Logging and correlation IDs.
-   Exception mapping.
-   Database session management.
-   HTTP client configuration.
-   Service-level constants.

------------------------------------------------------------------------

## 7. Service Communication

### 7.1 Initial Communication Decision

The initial implementation shall use synchronous HTTP REST communication
between services. A message broker is not part of the initial mandatory
stack.

HTTPX may be used for outbound service calls.

### 7.2 Communication Rules

-   Services shall communicate only through documented APIs.
-   Service URLs shall be externalized through configuration.
-   Every outbound call shall have explicit connection and response
    timeouts.
-   Responses shall be validated against expected contracts.
-   Errors shall be mapped to explicit service-level outcomes.
-   Retries shall be limited to transient failures and used only when
    the operation is safe to retry.
-   Non-idempotent operations shall use idempotency keys or equivalent
    deduplication.
-   Correlation IDs shall be propagated across service calls.
-   Internal service endpoints shall require authenticated service
    identity.
-   Avoid long chains of synchronous calls where possible.

### 7.3 Initial Communication Relationships

-   Order Service coordinates with Cart, Catalog, Pricing, Promotion,
    Inventory, and Payment services.
-   Cart Service may call Catalog for product status/summary as needed;
    final checkout validation remains authoritative at checkout.
-   Inventory Service owns stock reservation and release.
-   Payment Service communicates with Razorpay or the controlled mock.
-   Return Service coordinates with Order and Payment services.
-   Notification Service integrates with the email test provider.
-   Django Admin Portal communicates with backend services through the
    API Gateway.

The exact endpoint-level contracts and call sequence shall be documented
in the API Contract and workflow design documents.

### 7.4 Failure Handling

For remote calls:

-   Set explicit timeouts.
-   Distinguish validation/business errors from network and provider
    errors.
-   Do not retry validation or authorization failures.
-   Retry only transient failures when idempotency makes the retry safe.
-   Record failed or uncertain operations for reconciliation.
-   Avoid silently converting downstream failures into successful
    business operations.

### 7.5 No Message Broker Initially

RabbitMQ/Kafka is not required for the initial implementation. Where
durable asynchronous processing is required, use persisted work/event
records and a controlled worker/polling process rather than relying only
on in-memory background execution.

Future adoption of a message broker requires an architecture change
review, including event ownership, delivery guarantees, retries,
dead-letter handling, and idempotent consumers.

------------------------------------------------------------------------

## 8. Database Architecture and Data Ownership

### 8.1 Database-per-Service Principle

Each database-owning microservice shall own and control its business
data. A service is the sole authority for writes to its owned data.

Other services shall retrieve required information through the owning
service's API. No service may directly query or update another service's
tables.

### 8.2 Local PostgreSQL Deployment

For local development, one PostgreSQL server/container may host multiple
separate logical databases, with service-specific users/credentials and
privileges. Each service shall connect only to its own database.

This is a local infrastructure optimization and does not combine service
ownership. Separate PostgreSQL server instances may be considered for
later environments where isolation, scale, availability, or operational
requirements justify them.

### 8.3 Logical Database Allocation

-   Authentication Service: credentials, refresh/revocation records,
    authentication audit data.
-   User Service: customer profiles and addresses.
-   Catalog Service: products and categories.
-   Inventory Service: stock, reservations, and stock movement records.
-   Cart Service: carts and cart items.
-   Wishlist Service: wishlist records.
-   Pricing Service: pricing and tax configuration.
-   Promotion Service: coupons and usage records.
-   Order Service: orders, order items, and order status history.
-   Payment Service: payments, attempts, refunds, provider events, and
    reconciliation records.
-   Return Service: return requests and return workflow records.
-   Review Service: reviews and ratings.
-   Notification Service: notification records and delivery attempts.

The Admin Portal shall not own or directly modify core business tables.
Reporting projections, if introduced, must be explicitly designed as
read models with defined data sources and refresh behavior.

### 8.4 Database Access and Migrations

-   Use service-specific database credentials with least privilege.
-   Manage migrations independently with Alembic for each FastAPI
    service database.
-   Do not share SQLAlchemy models across service ownership boundaries.
-   Use local transactions for changes within one service database.
-   Use API workflows and compensation for business operations spanning
    services.
-   Define indexes, constraints, retention, and backup expectations in
    the detailed database design.

------------------------------------------------------------------------

## 9. Django Administration Portal

Django shall provide the internal administration portal.

Communication flow:

**Django Admin Portal → API Gateway → Authorized Backend Microservice →
Service-Owned Database**

Django responsibilities:

-   Administration screens and navigation.
-   Administrator portal authentication/session handling.
-   API client integration.
-   Displaying backend service responses.
-   Administrative workflow presentation.

Backend service responsibilities:

-   Authoritative authorization and permission checks.
-   Business rules and validation.
-   Database operations.
-   Audit records.
-   State transitions.

The Django application shall not directly connect to or modify core
microservice databases. Administrative operations shall use protected
APIs and be authorized by the receiving service.

------------------------------------------------------------------------

## 10. Order, Inventory, and Payment Workflow Architecture

### 10.1 General Principle

Order, inventory, and payment data are owned by different services. They
cannot be committed through one shared PostgreSQL transaction. The
workflow shall therefore use explicit states, idempotent operations,
persisted results, and compensating actions.

### 10.2 Initial Checkout Workflow

The detailed endpoint sequence will be defined in the checkout workflow
document. At a high level:

1.  Customer submits checkout request.
2.  Order/checkout orchestration validates cart ownership and cart
    contents.
3.  Current product status and price are revalidated with
    Catalog/Pricing services.
4.  Eligible promotion is validated with Promotion Service.
5.  Inventory Service checks and reserves requested quantities with a
    reservation expiry.
6.  Order Service creates a pending order with immutable item and price
    snapshots.
7.  Payment Service initiates the payment using Razorpay Test Mode or
    the controlled mock.
8.  Payment is verified through provider response and authenticated
    webhook processing.
9.  After confirmed payment, Order Service transitions the order to the
    appropriate confirmed/processing state.
10. Inventory reservation is committed according to the agreed stock
    lifecycle.
11. Customer receives the resulting order/payment status.

The exact order of order creation, inventory reservation, and payment
initiation must be finalized in the detailed sequence design, including
recovery for failure at every step.

### 10.3 Failure and Compensation Rules

The design shall explicitly cover:

-   **Inventory reservation fails:** Do not proceed with payment
    initiation; return an appropriate checkout error.
-   **Payment fails:** Mark the payment attempt failed and release the
    inventory reservation when safe.
-   **Payment outcome is uncertain:** Keep the order/payment in a
    pending or reviewable state; verify with the provider or reconcile
    before retrying or releasing stock.
-   **Payment succeeds but order update fails:** Persist the verified
    payment result; retry/reconcile the order update idempotently. Do
    not create a second payment.
-   **Duplicate webhook:** Deduplicate using provider event/payment
    identifiers and process the event idempotently.
-   **Reservation expires:** Apply an explicit expiry policy and
    reconcile against payment status before releasing stock where
    necessary.
-   **Cancellation after payment:** Order Service validates cancellation
    eligibility; Payment Service handles refund execution; Inventory
    Service handles stock disposition according to the approved
    cancellation policy.
-   **Refund pending or failed:** Keep refund state separate from
    order/return state and provide retry/reconciliation handling.

### 10.4 State Ownership

-   Order Service owns order status.
-   Inventory Service owns stock and reservation status.
-   Payment Service owns payment and refund status.
-   Return Service owns return request status.

No service shall unilaterally write another service's state.

------------------------------------------------------------------------

## 11. Payment Architecture

### 11.1 Initial Integration

Use Razorpay Standard Checkout in Test Mode, or a controlled payment
mock if the sandbox is unavailable for the local demonstration.

Currency: INR.

The application shall use only provider test credentials and test
payment details. Real customer card numbers, CVVs, PINs, and OTPs shall
never be stored by the application.

### 11.2 Payment Responsibilities

Payment Service shall manage:

-   Payment initiation.
-   Provider order/reference mapping.
-   Payment attempts and status.
-   Signature verification.
-   Provider webhook authentication and processing.
-   Duplicate event handling.
-   Refund initiation and status.
-   Reconciliation and audit records.

### 11.3 Payment Rules

-   Backend-verified status is authoritative; a client-side success
    redirect is not proof of payment.
-   Verify provider signatures using the provider's documented
    procedure.
-   Authenticate webhook requests and persist event identifiers before
    acknowledging successful processing where applicable.
-   Handle duplicate and out-of-order events safely.
-   Use idempotency for payment initiation and refund operations.
-   Keep payment status separate from order status.
-   Reconcile uncertain or delayed outcomes.
-   Never store sensitive card authentication data.

Detailed provider configuration, webhook contracts, state transitions,
and test scenarios shall be defined in the Payment Design document.

------------------------------------------------------------------------

## 12. Security Architecture

The system shall implement the following security controls:

-   JWT-based authentication with a documented access-token and
    refresh-token lifecycle.
-   Secure password hashing using an appropriate password-hashing
    algorithm.
-   Role-based access control and permission checks.
-   Resource ownership checks for customer-specific data.
-   Service-level authorization in addition to Gateway checks.
-   Authenticated service-to-service communication.
-   Service-specific database credentials and least privilege.
-   Pydantic request validation and safe response serialization.
-   Parameterized SQL through SQLAlchemy.
-   Environment-based secrets; no credentials in source control.
-   Explicit CORS policy for known client origins.
-   Rate limiting at the appropriate edge/service boundaries.
-   Webhook signature verification.
-   Audit logging for sensitive administrative and financial actions.
-   Safe error responses that do not expose secrets or internal stack
    traces.
-   Correlation IDs for request traceability.

Detailed token claims, role/permission matrix, service identity
mechanism, secret rotation, and security test cases shall be defined in
the Security Design document.

------------------------------------------------------------------------

## 13. Local Deployment Architecture

The initial application shall run locally using Docker Compose.

The local environment is expected to include:

-   FastAPI API Gateway.
-   Required FastAPI business microservices.
-   Django Admin Portal.
-   PostgreSQL server/container hosting separate service databases,
    unless local resource or isolation requirements justify multiple
    instances.
-   Email test integration.
-   Razorpay Test Mode or controlled payment mock integration.
-   Health/readiness checks.
-   Structured logs and correlation IDs.
-   Jenkins pipeline execution in the agreed development setup.

Docker Compose shall define service configuration, networks, health
checks, environment variables, and startup dependencies. Application
readiness must not be inferred solely from container startup.

Production hosting and live payment processing are deferred until after
project-lead review and explicit approval.

------------------------------------------------------------------------

## 14. Architecture Constraints and Decisions

The following decisions define the initial architecture baseline:

1.  Single-vendor e-commerce business model.
2.  Microservices Architecture; no monolithic target architecture.
3.  Monorepo source-code organization.
4.  FastAPI for API Gateway and business microservices.
5.  Pydantic v2 for validation and settings.
6.  PostgreSQL as the relational database.
7.  Database ownership per service; no direct cross-service database
    access.
8.  One local PostgreSQL server may host separate logical service
    databases for local development.
9.  SQLAlchemy 2.x, Psycopg 3, and Alembic for FastAPI service
    persistence.
10. Django-based Admin Portal using protected APIs only.
11. Synchronous HTTP REST for initial service communication.
12. No message broker in the initial implementation.
13. Razorpay Test Mode or controlled payment mock; no real card data
    storage.
14. INR currency.
15. API prefix `/api/v1/`.
16. Docker and Docker Compose for local execution.
17. Jenkins for agreed CI/build/test automation.
18. Pytest and Postman for automated and manual testing.

Any change to these approved decisions shall be reviewed for impact on
service boundaries, data ownership, security, testing, and delivery
scope before implementation.

------------------------------------------------------------------------

## 15. Future Architectural Considerations

The following are not mandatory initial delivery components. They may be
evaluated when a concrete requirement exists:

-   RabbitMQ or another message broker.
-   Redis for caching, rate limiting, or temporary data.
-   Nginx or another reverse proxy.
-   Centralized logging.
-   Distributed tracing and OpenTelemetry.
-   Prometheus and Grafana.
-   Cloud deployment and production orchestration.
-   Production payment processing.
-   Dedicated background worker infrastructure.
-   Search engine integration.
-   Object storage.
-   Dedicated reporting/read-model service.

Adoption requires an architecture decision record documenting the
problem, options, trade-offs, operational impact, and approval.

------------------------------------------------------------------------

## 16. Related Architecture Documents

The following documents shall provide implementation-level detail:

-   Service Catalogue and Dependency Matrix.
-   High-Level Architecture Diagram.
-   Service Interaction and Sequence Diagrams.
-   Database Architecture and ER Diagrams.
-   API Specifications and Inter-Service Contracts.
-   Low-Level Design for each service.
-   Authentication and Security Design.
-   Checkout, Payment, Cancellation, Return, and Refund Workflow Design.
-   Testing Strategy and Test Cases.
-   Docker Compose and Local Deployment Design.
-   CI/CD Pipeline Design.
-   Logging and Observability Design.

This overview shall remain consistent with the approved Project Vision,
SRS, Epics, User Stories, and Acceptance Criteria.

------------------------------------------------------------------------

## 17. Document Acceptance Criteria

This document is ready for approval when:

-   The architecture style and principles are reviewed.
-   Major components and service responsibilities are clear.
-   Service boundaries and ownership are understood.
-   Gateway, Django Portal, and FastAPI responsibilities are clear.
-   Database-per-service ownership and local PostgreSQL arrangement are
    agreed.
-   Communication patterns and failure-handling principles are
    documented.
-   Order, inventory, payment, cancellation, and refund ownership are
    clear.
-   Security responsibilities are identified.
-   Local deployment scope is defined.
-   Initial constraints and future considerations are reviewed.
-   Related detailed design documents are identified.
-   Open decisions are resolved or explicitly recorded for follow-up.

------------------------------------------------------------------------

## 18. Document Status and Revision History

**Document ID:** EC-SA-001\
**Document Name:** System Architecture Overview\
**Version:** 1.1\
**Status:** Revised Draft for Review\
**Approval Status:** Pending user review and approval

### Revision History

  -----------------------------------------------------------------------
  Version                             Description
  ----------------------------------- -----------------------------------
  1.0                                 Initial system architecture draft.

  1.1                                 Clarified service boundaries,
                                      logical database ownership and
                                      local PostgreSQL deployment,
                                      Gateway versus service
                                      authorization, synchronous
                                      communication failure handling,
                                      durable background processing,
                                      order/inventory/payment
                                      consistency, payment/refund
                                      ownership, reporting scope, and
                                      local demo constraints.
  -----------------------------------------------------------------------

**Note:** This document defines the proposed high-level architecture.
Detailed service APIs, database schemas, state machines, event/work
records, security flows, and deployment configurations shall be defined
in their respective documents. This revised draft is not finalized until
reviewed and approved.
