# High-Level Architecture Document (HLD)

**Document ID:** EC-HLD-001  
**Project ID:** EC-001  
**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.0 – Draft for Review  
**Business Model:** Single Vendor  
**Architecture Style:** Microservices Architecture  
**Backend Framework:** FastAPI  
**Validation Framework:** Pydantic v2  
**Database:** PostgreSQL  
**API Version:** v1  
**Currency:** INR  
**Status:** Draft for Review  

---

## 1. Introduction

### 1.1 Purpose

This document defines the High-Level Architecture of the E-Commerce Backend API.

It describes the system architecture, microservice boundaries, major components, technology stack, communication patterns, database ownership, external integrations, security architecture, and deployment approach.

### 1.2 Project Overview

The E-Commerce Backend API is a single-vendor online shopping platform.

Customers can register, authenticate, browse products, manage carts, maintain wishlists, place orders, make payments, and request returns.

Administrators can manage products, categories, inventory, customers, coupons, orders, payments, reviews, and reports.

FastAPI and Pydantic v2 shall be used across backend microservices.

Django shall provide the internal administration portal and communicate with backend services through protected APIs.

### 1.3 Architecture Objectives

- Separate business capabilities into independent services.
- Allow services to be developed and deployed independently.
- Maintain clear ownership of business data.
- Use FastAPI for REST APIs.
- Use Pydantic v2 for validation and serialization.
- Support secure service-to-service communication.
- Minimize unnecessary service dependencies.
- Support reliable order and payment workflows.
- Support independent service testing.
- Support Docker-based local development.
- Support Jenkins-based CI validation.

---

## 2. Architecture Style

### 2.1 Selected Architecture

The project shall follow Microservices Architecture.

Each service shall:

- Have a clearly defined responsibility.
- Own its business logic.
- Expose APIs.
- Own its data.
- Communicate through defined interfaces.
- Maintain independent tests.
- Support independent deployment.

### 2.2 Architecture Benefits

- Independent development.
- Independent deployment.
- Clear business boundaries.
- Independent scaling opportunities.
- Service-level fault isolation.
- Easier ownership of business capabilities.

### 2.3 Architecture Trade-offs

Microservices increase:

- Network communication complexity.
- Database management complexity.
- Distributed transaction complexity.
- Logging and tracing requirements.
- Deployment and testing effort.

These costs shall be considered during implementation.

---

## 3. Technology Stack

### 3.1 Programming Language

Python shall be used across backend services.

### 3.2 Backend Framework

FastAPI shall implement the REST APIs of individual microservices.

### 3.3 Validation

Pydantic v2 shall implement request validation, response schemas, and data validation.

### 3.4 Database

PostgreSQL shall be used as the primary relational database technology.

Each database-owning microservice shall use a separate PostgreSQL instance.

### 3.5 ORM and Driver

- SQLAlchemy 2.x.
- Psycopg 3.

### 3.6 Migration Tool

Alembic shall manage each service's database schema migrations independently.

### 3.7 Administration Portal

Django shall provide the internal administration portal.

Django shall communicate through protected APIs.

### 3.8 Testing

Pytest shall support automated testing.

### 3.9 Containerization

Docker and Docker Compose shall manage local execution.

### 3.10 CI/CD

Jenkins shall automate the agreed build and testing stages.

### 3.11 Version Control

Git and GitHub shall manage the project monorepo.

### 3.12 External Integrations

- Razorpay Standard Checkout.
- Email test service.
- Shipping simulator or provider.

---

## 4. High-Level System Architecture

The system contains six logical layers:

1. Client Layer.
2. API Gateway Layer.
3. Microservice Layer.
4. Data Layer.
5. External Integration Layer.
6. Infrastructure and DevOps Layer.

### 4.1 Client Layer

Contains:

- Customer-facing application.
- Django administration portal.

All client API traffic shall enter through the API Gateway.

### 4.2 API Gateway Layer

A FastAPI-based API Gateway shall provide the common entry point.

Responsibilities:

- Request routing.
- API version routing.
- Rate limiting.
- Correlation ID propagation.
- Common request policies.
- Authentication coordination.
- Response forwarding.

The gateway shall not implement core business logic.

### 4.3 Microservice Layer

Contains independently structured FastAPI services.

Each service shall own its business logic and data.

### 4.4 Data Layer

Each database-owning service shall maintain its own PostgreSQL instance.

Cross-service database access is prohibited.

### 4.5 External Integration Layer

Contains provider integrations for payments, email, and shipping.

### 4.6 Infrastructure Layer

Contains Docker, Docker Compose, Jenkins, GitHub, database instances, configuration, logging, and health checks.

---

## 5. Microservice Decomposition

### 5.1 API Gateway Service

Responsibilities:

- Central API entry point.
- Request routing.
- API version routing.
- Rate limiting.
- Correlation ID propagation.
- Common API policies.

### 5.2 Authentication Service

Responsibilities:

- Registration.
- Login.
- JWT access tokens.
- Refresh tokens.
- Logout.
- Password recovery.
- Authentication.
- Role and permission information.

### 5.3 User Service

Responsibilities:

- Customer profiles.
- Profile updates.
- Customer account status.
- Delivery addresses.

### 5.4 Catalog Service

Responsibilities:

- Product creation.
- Product updates.
- Product publication.
- Product retrieval.
- Product search.
- Category management.

### 5.5 Inventory Service

Responsibilities:

- Stock availability.
- Stock adjustments.
- Inventory reservation.
- Reservation release.
- Stock movement history.
- Low-stock information.

### 5.6 Cart Service

Responsibilities:

- Add cart items.
- Retrieve cart.
- Update quantity.
- Remove cart items.
- Validate cart contents.

### 5.7 Wishlist Service

Responsibilities:

- Add wishlist items.
- Remove wishlist items.
- Retrieve wishlists.

### 5.8 Order Service

Responsibilities:

- Checkout coordination.
- Order creation.
- Order item snapshots.
- Order history.
- Order status transitions.
- Cancellation.
- Order tracking.

### 5.9 Payment Service

Responsibilities:

- Payment initiation.
- Razorpay integration.
- Signature verification.
- Payment status verification.
- Webhook processing.
- Refund processing.
- Reconciliation.
- Payment audit history.

### 5.10 Pricing Service

Responsibilities:

- Price calculations.
- GST calculations.
- Shipping calculations.
- Checkout totals.
- Pricing configuration.

### 5.11 Promotion Service

Responsibilities:

- Coupon creation.
- Coupon validation.
- Discount eligibility.
- Usage limits.
- Coupon usage records.

### 5.12 Review Service

Responsibilities:

- Review submission.
- Rating management.
- Review moderation.
- Rating summaries.

### 5.13 Return Service

Responsibilities:

- Return requests.
- Eligibility validation.
- Return approval and rejection.
- Return status tracking.

### 5.14 Notification Service

Responsibilities:

- Email notifications.
- Order notifications.
- Payment notifications.
- Refund notifications.
- Return notifications.
- Notification status.

### 5.15 Admin and Reporting Service

Responsibilities:

- Dashboard summaries.
- Order reports.
- Customer reports.
- Product reports.
- Inventory summaries.
- Payment reports.

Reporting data shall be obtained through approved service APIs or service-owned projections.

---

## 6. High-Level Service Communication

### 6.1 Selected Communication Method

The initial implementation shall use synchronous HTTP communication.

No message broker is selected for the initial version.

### 6.2 Synchronous Communication

Synchronous HTTP is appropriate when an immediate response is required.

Examples:

- API Gateway to Catalog Service.
- API Gateway to User Service.
- Order Service to Inventory Service.
- Order Service to Pricing Service.
- Order Service to Payment Service.
- Payment Service to Razorpay.
- Django Admin Portal to API Gateway.

HTTPX may be used for outbound HTTP requests.

### 6.3 Asynchronous Processing Without a Broker

The initial design shall not depend on RabbitMQ or Kafka.

Where background execution is required, the relevant service may use a service-local scheduled job or background worker.

Such execution shall include:

- Persistent state where required.
- Idempotency.
- Failure handling.
- Retry limits.
- Operational logging.

Service-local background tasks shall not be treated as a durable distributed message queue.

### 6.4 Communication Rules

- Services shall communicate through defined APIs.
- Service addresses shall be configurable.
- HTTP calls shall have timeouts.
- Retry behaviour shall be restricted and safe.
- Remote responses shall be validated.
- Duplicate requests shall be handled idempotently.
- Correlation IDs shall be propagated.
- Service failures shall not be silently treated as success.

---

## 7. Database Architecture

### 7.1 Database Ownership

The architecture shall follow Database per Service.

Each service shall own its data.

### 7.2 Proposed Database Allocation

Authentication Database:

- Authentication identities.
- Password hashes.
- Refresh-token or session records.
- Roles and permissions, according to the identity design.

User Database:

- Customer profiles.
- Customer addresses.
- Customer account information.

Catalog Database:

- Products.
- Categories.
- Product attributes.
- Publication information.

Inventory Database:

- Stock.
- Inventory movements.
- Reservations.
- Stock adjustments.

Cart Database:

- Carts.
- Cart items.

Wishlist Database:

- Wishlists.
- Wishlist items.

Order Database:

- Orders.
- Order items.
- Order status history.

Payment Database:

- Payments.
- Payment attempts.
- Provider events.
- Refunds.
- Idempotency records.
- Reconciliation records.
- Payment audit logs.

Pricing Database:

- Tax configuration.
- Shipping configuration.
- Pricing rules.

Promotion Database:

- Coupons.
- Discount rules.
- Coupon usage.

Review Database:

- Reviews.
- Ratings.
- Moderation records.

Return Database:

- Return requests.
- Return items.
- Return status history.

Notification Database:

- Notification records.
- Delivery status.
- Retry information.

Admin and Reporting Database:

- Reporting projections, if persistent reporting storage is required.

### 7.3 Database Isolation

Each database-owning service shall use a separate PostgreSQL instance in the approved initial design.

A service shall not directly query another service's database.

### 7.4 Migration Strategy

Each service shall maintain its own Alembic migration history.

A service shall apply migrations only to its own database.

---

## 8. High-Level Order Workflow

### 8.1 Checkout Process

1. Customer initiates checkout through API Gateway.
2. Gateway routes the request to Order Service.
3. Order Service retrieves cart information from Cart Service.
4. Order Service retrieves required product information from Catalog Service.
5. Order Service requests pricing calculation from Pricing Service.
6. Pricing Service coordinates coupon validation with Promotion Service when required.
7. Order Service requests inventory reservation from Inventory Service.
8. Inventory Service validates and reserves stock.
9. Order Service creates an internal order in PENDING_PAYMENT state.
10. Order Service stores order items and price snapshots.
11. Order Service requests payment initiation from Payment Service.
12. Payment Service creates the Razorpay order in Test Mode.
13. Payment information is returned to the customer.

### 8.2 Payment Completion

1. Customer completes Razorpay checkout.
2. Payment Service verifies the payment signature.
3. Payment Service verifies the provider payment state.
4. Payment Service processes verified webhook events.
5. Payment Service records the captured payment.
6. Payment Service communicates the verified result to Order Service through an authenticated HTTP workflow.
7. Order Service validates the current order state.
8. Order Service confirms the order.
9. Notification Service initiates the applicable notification.

Order confirmation shall occur only after backend verification of captured payment.

### 8.3 Failure Handling

If payment fails:

- Payment Service records the failed attempt.
- Order Service maintains the appropriate order state.
- Inventory reservation follows the approved release policy.

If payment is uncertain:

- Payment Service records UNKNOWN where appropriate.
- The system verifies the provider state.
- Stock shall not be released merely because checkout was closed.

If successful payment arrives after expiry:

- The automatic full-refund policy applies.
- The expired order shall not be reactivated.

If an additional successful capture occurs:

- The additional capture shall be automatically refunded.

---

## 9. Distributed Transaction Management

### 9.1 Distributed Transaction Constraint

A single SQL transaction cannot cover separate PostgreSQL instances.

Each service shall manage transactions within its own database.

### 9.2 Saga-Style Coordination

The checkout workflow shall use explicit business-level coordination and compensating operations.

The final orchestration approach shall be documented in implementation design.

### 9.3 Compensating Actions

Examples:

- Release inventory reservation when an eligible checkout fails.
- Preserve an order while payment status remains uncertain.
- Initiate automatic refund for late successful payments.
- Initiate automatic refund for additional successful captures.

### 9.4 Reliability Requirements

- Operations shall support idempotency.
- State transitions shall be validated.
- Failures shall be observable.
- Compensation failures shall be traceable.
- Financial outcomes shall be verified before additional actions.

Without a message broker, durable asynchronous event delivery is not part of the initial architecture.

---

## 10. Django Administration Portal Integration

### 10.1 Communication Architecture

Django Admin Portal → API Gateway → Appropriate Microservice → Service-Owned Database.

### 10.2 Django Responsibilities

- Administration portal screens.
- Administrator workflows.
- Portal session management.
- API client integration.
- Displaying backend responses.

### 10.3 Backend Responsibilities

- Authentication validation.
- Authorization.
- Business logic.
- Data validation.
- Database operations.
- Audit logging.

### 10.4 Security Rules

- Backend services shall validate administrative access.
- Sensitive operations shall require appropriate permissions.
- Django shall not bypass backend authorization.
- Django shall not directly modify core service databases.

---

## 11. API Architecture

### 11.1 REST APIs

Backend services shall expose REST APIs through FastAPI.

### 11.2 API Versioning

Initial API version:

`/api/v1/`

The API Gateway shall route versioned requests to the appropriate services.

### 11.3 Pydantic Schemas

Each service shall maintain its own Pydantic request and response schemas.

### 11.4 API Documentation

FastAPI OpenAPI documentation shall be available for service APIs.

### 11.5 Error Handling

Services shall use consistent error-response conventions.

Internal stack traces and sensitive configuration shall not be exposed to API clients.

---

## 12. Security Architecture

Security controls shall include:

- JWT authentication.
- Role-based authorization.
- Permission validation.
- Resource ownership checks.
- Secure password hashing.
- Pydantic input validation.
- Parameterized SQLAlchemy database access.
- Environment-based secrets.
- Explicit CORS.
- Rate limiting.
- Secure service-to-service authentication.
- Razorpay webhook signature verification.
- Idempotency for sensitive operations.
- Audit logging.
- Secure error handling.

Each service shall enforce its own authorization requirements.

---

## 13. External Integration Architecture

### 13.1 Razorpay

Payment Service shall integrate with Razorpay Standard Checkout.

Initial configuration:

- Test Mode.
- INR.
- Credit Card.
- Debit Card.
- Automatic Capture.

Backend verification of captured payment is required before order confirmation.

Webhook signatures shall be verified using the configured webhook secret and raw request body.

### 13.2 Email Integration

Notification Service shall integrate with the selected email test service.

### 13.3 Shipping Integration

Shipping shall use the selected simulator or provider.

Final provider selection remains open.

---

## 14. Deployment Architecture

### 14.1 Local Development

Docker Compose shall manage:

- FastAPI API Gateway.
- FastAPI microservices.
- Django administration portal.
- Separate PostgreSQL instances.
- Supporting integration services.

### 14.2 CI Pipeline

Jenkins shall execute agreed stages:

1. Source checkout.
2. Dependency installation.
3. Static checks where configured.
4. Unit tests.
5. Integration tests.
6. Docker build validation.
7. Test result reporting.

### 14.3 Initial Delivery Boundary

The initial delivery includes:

- Local development.
- Service integration.
- Automated testing.
- Local demonstration.
- Project lead review.
- Lead approval.

Production hosting and live payment processing are deferred until lead approval.

---

## 15. Logging and Monitoring

Each service shall maintain structured logs.

Logs shall include:

- Service name.
- Request correlation ID.
- Operation name.
- Timestamp.
- Log level.
- Error category.

The architecture shall support:

- Service health checks.
- Error tracking.
- Request correlation.
- Payment workflow tracing.
- Order workflow tracing.

Centralized logging and distributed tracing implementation remain open design decisions.

---

## 16. Non-Functional Architecture Considerations

### 16.1 Performance

Services shall use appropriate query optimization, connection management, and request timeouts.

### 16.2 Scalability

Services shall be independently deployable and designed for independent scaling.

### 16.3 Reliability

Services shall handle network failures, provider failures, database failures, duplicate operations, and uncertain outcomes.

### 16.4 Maintainability

Each service shall maintain its own code structure, configuration, migrations, and tests.

### 16.5 Testability

Services shall support independent tests and cross-service integration testing.

---

## 17. Architecture Constraints and Decisions

- Single-vendor business model.
- Microservices architecture.
- FastAPI backend services.
- Pydantic v2 validation.
- FastAPI API Gateway.
- Synchronous HTTP communication initially.
- No message broker initially.
- Separate PostgreSQL instances.
- SQLAlchemy 2.x.
- Psycopg 3.
- Alembic.
- Django administration portal through protected APIs.
- INR.
- API version `/api/v1/`.
- Razorpay Test Mode.
- Credit Card and Debit Card.
- Automatic Capture.
- Docker.
- Docker Compose.
- Jenkins.
- Pytest.
- Monorepo.

---

## 18. Open Architecture Decisions

The following items require further design:

- Service-to-service authentication mechanism.
- JWT signing and verification configuration.
- API Gateway authentication enforcement.
- Exact service port allocation.
- Database resource allocation.
- Saga orchestration implementation.
- Checkout recovery workflow.
- Notification execution and retry mechanism.
- Scheduled reconciliation implementation.
- Centralized logging solution.
- Distributed tracing solution.
- Shipping provider.
- Reporting data aggregation strategy.
- Repository-level dependency management.

---

## 19. Document Acceptance Criteria

The HLD shall be considered ready for approval when:

- Microservice boundaries are reviewed.
- Each service has a clear responsibility.
- FastAPI and Pydantic v2 are documented.
- Django communication boundaries are clear.
- Database ownership is defined.
- Synchronous communication is documented.
- No-message-broker constraints are addressed.
- Checkout and payment workflows are documented.
- Distributed failure handling is addressed.
- Security architecture is described.
- Deployment architecture is documented.
- Open decisions are identified.

---

## 20. Document Status

**Document ID:** EC-HLD-001  
**Document Name:** High-Level Architecture Document  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture:** Microservices Architecture  
**Approval Status:** Pending Review and Approval

**Note:** Detailed service APIs, database schemas, security configurations, workflow implementation, and deployment settings shall be defined in their respective documents.