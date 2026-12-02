# System Architecture Overview

**Document ID:** EC-SA-001  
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

This document describes the overall system architecture of the E-Commerce Backend API.

It defines the architectural approach, major system components, technology responsibilities, communication patterns, application layers, and external integrations.

The architecture provides a technical foundation for implementing the approved functional and non-functional requirements.

### 1.2 Project Overview

The E-Commerce Backend API is a single-vendor online shopping management system.

Customers can register, log in, browse products, manage shopping carts, maintain wishlists, place orders, make payments, and request returns.

Administrators can manage products, categories, inventory, coupons, orders, customers, reviews, and reports.

The backend will be developed using FastAPI, Python, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, and Psycopg 3.

A Django-based internal administration portal will communicate with protected FastAPI APIs.

### 1.3 Architecture Objectives

The architecture shall:

- Provide independently deployable business services.
- Separate business logic into appropriate microservices.
- Maintain clear ownership of business data.
- Support secure authentication and authorization.
- Maintain consistent order, inventory, and payment operations.
- Support future enhancements.
- Provide reusable application components.
- Support automated testing.
- Support Docker-based local execution.
- Support Jenkins-based CI validation.

---

## 2. Architecture Style

### 2.1 Selected Architecture: Microservices

The application shall follow Microservices Architecture.

The system will be divided into independently deployable services based on business capabilities.

Each microservice shall have clearly defined responsibilities, business logic, APIs, and data ownership.

### 2.2 Why Microservices?

Microservices provide:

- Independent service development.
- Independent deployment.
- Clear business boundaries.
- Independent scaling opportunities.
- Service-level fault isolation.
- Easier ownership of business capabilities.
- Flexibility for future enhancements.

### 2.3 Architecture Trade-offs

Microservices introduce additional complexity:

- Network communication failures.
- Distributed transaction management.
- Independent database management.
- Service authentication.
- Distributed logging.
- Deployment complexity.
- Integration testing complexity.

These trade-offs shall be considered during implementation.

### 2.4 Architecture Principles

The following principles shall be followed:

- Single Responsibility Principle.
- Domain-based service boundaries.
- Database per service.
- API-first communication.
- Loose coupling.
- High cohesion.
- Secure service-to-service communication.
- Idempotent operations.
- Explicit error handling.
- Independent service testing.
- Configuration through environment variables.

---

## 3. Technology Stack

### 3.1 Programming Language

Python shall be used as the primary programming language.

### 3.2 Backend Framework

FastAPI shall be used to implement REST APIs for backend microservices.

### 3.3 Data Validation

Pydantic v2 shall be used for:

- Request validation.
- Response serialization.
- API schemas.
- Data validation.
- Configuration validation.

### 3.4 Database

PostgreSQL shall be used as the primary relational database.

Each database-owning microservice shall have its own PostgreSQL instance.

### 3.5 ORM and Database Driver

- SQLAlchemy 2.x shall be used for ORM mapping and database operations.
- Psycopg 3 shall be used as the PostgreSQL driver.
- Alembic shall manage database schema migrations.

### 3.6 Administration Portal

Django shall be used to develop the internal administration portal.

Django shall communicate with backend microservices through protected APIs.

Django shall not directly access or modify core microservice databases.

### 3.7 Testing

Pytest shall be used for unit, API, integration, and regression testing.

### 3.8 Containerization

Docker shall package individual application services.

Docker Compose shall manage the local development environment.

### 3.9 CI/CD

Jenkins shall automate the agreed build and testing workflow.

### 3.10 Version Control

Git and GitHub shall manage source code and project documentation.

### 3.11 External Integrations

The initial integrations include:

- Razorpay Standard Checkout in Test Mode.
- Email test service.
- Shipping simulator or selected shipping provider.

The final shipping provider remains to be selected.

---

## 4. High-Level System Components

The system consists of the following logical components.

### 4.1 Client Layer

Contains:

- Customer-facing application.
- Django administration portal.

Customer requests shall enter through the API Gateway.

Django shall call protected administrative APIs through the API Gateway.

### 4.2 API Gateway Layer

The FastAPI API Gateway shall provide a centralized entry point.

Responsibilities:

- Request routing.
- API version routing.
- Common request policies.
- Rate limiting.
- Correlation ID propagation.
- Authentication coordination.
- Response forwarding.

The gateway shall not contain core business logic.

### 4.3 Microservice Layer

The microservice layer contains independently structured FastAPI services.

Each service shall:

- Own its business logic.
- Expose required APIs.
- Own its business data.
- Maintain service-level configuration.
- Handle its own errors.
- Maintain independent tests.

### 4.4 Database Layer

PostgreSQL shall store persistent business data.

Each database-owning service shall maintain its own database instance.

A service shall not directly query or update another service's database.

### 4.5 External Integration Layer

Responsible for communication with external systems:

- Razorpay.
- Email test service.
- Shipping simulator or provider.

External provider code shall be isolated from core business logic.

### 4.6 Infrastructure Layer

Includes:

- Docker.
- Docker Compose.
- Jenkins.
- GitHub.
- PostgreSQL instances.
- Environment configuration.
- Logging.
- Health checks.

---

## 5. Microservice Overview

### 5.1 API Gateway

Responsible for request routing, common request policies, and request correlation.

### 5.2 Authentication Service

Responsible for:

- Customer registration.
- Login.
- JWT generation.
- Refresh tokens.
- Logout.
- Password recovery.
- Authentication validation.
- Role and permission information.

### 5.3 User Service

Responsible for:

- Customer profiles.
- Profile updates.
- Customer account information.
- Delivery addresses.
- Customer account status.

### 5.4 Catalog Service

Responsible for:

- Product creation.
- Product updates.
- Product publication.
- Product details.
- Product search.
- Product filtering.
- Category management.

### 5.5 Inventory Service

Responsible for:

- Stock availability.
- Stock adjustments.
- Inventory reservations.
- Reservation release.
- Stock movement history.
- Low-stock information.

### 5.6 Cart Service

Responsible for:

- Cart creation.
- Adding products.
- Updating quantities.
- Removing products.
- Retrieving cart contents.

### 5.7 Wishlist Service

Responsible for:

- Creating wishlist entries.
- Adding products.
- Removing products.
- Retrieving customer wishlists.

### 5.8 Order Service

Responsible for:

- Checkout coordination.
- Order creation.
- Order item snapshots.
- Order history.
- Order status management.
- Cancellation handling.
- Order tracking.

### 5.9 Payment Service

Responsible for:

- Payment initiation.
- Razorpay integration.
- Payment verification.
- Webhook processing.
- Payment attempts.
- Refunds.
- Payment reconciliation.
- Payment audit records.

### 5.10 Pricing Service

Responsible for:

- Pricing calculations.
- GST calculations.
- Shipping calculations.
- Checkout totals.
- Pricing configuration.

### 5.11 Promotion Service

Responsible for:

- Coupon creation.
- Coupon validation.
- Discount eligibility.
- Usage limits.
- Coupon usage tracking.

### 5.12 Review Service

Responsible for:

- Product reviews.
- Ratings.
- Review moderation.
- Rating summaries.

### 5.13 Return Service

Responsible for:

- Return requests.
- Return eligibility.
- Return approval.
- Return rejection.
- Return status tracking.

### 5.14 Notification Service

Responsible for:

- Email notifications.
- Order notifications.
- Payment notifications.
- Refund notifications.
- Return notifications.
- Notification status tracking.

### 5.15 Admin and Reporting Service

Responsible for:

- Dashboard summaries.
- Order reports.
- Customer reports.
- Product reports.
- Inventory reports.
- Payment reports.
- Administrative reporting.

---

## 6. Application Architecture

Each FastAPI microservice shall follow a layered architecture.

The standard request flow is:

Client → API Gateway → FastAPI Router → Dependencies → Pydantic Schema → Service → Repository → SQLAlchemy → Psycopg 3 → PostgreSQL.

### 6.1 API Router Layer

Responsibilities:

- Define API endpoints.
- Handle HTTP methods.
- Accept request parameters.
- Invoke services.
- Return API responses.

### 6.2 Dependency Layer

Responsibilities:

- Provide database sessions.
- Validate authenticated identities.
- Enforce permissions.
- Provide reusable dependencies.

### 6.3 Pydantic Schema Layer

Responsibilities:

- Define request schemas.
- Define response schemas.
- Validate incoming data.
- Serialize responses.

### 6.4 Service Layer

Responsibilities:

- Implement business rules.
- Coordinate repositories.
- Validate business conditions.
- Coordinate service interactions.
- Manage business workflows.

### 6.5 Repository Layer

Responsibilities:

- Perform database queries.
- Create records.
- Retrieve records.
- Update records.
- Delete records where permitted.

### 6.6 Model Layer

Responsibilities:

- Define SQLAlchemy models.
- Define entity relationships.
- Define database constraints.

### 6.7 Core Layer

Responsibilities:

- Application configuration.
- Security utilities.
- Logging.
- Exception handling.
- Shared service-level constants.

---

## 7. Service Communication

### 7.1 Selected Communication Method

The initial architecture shall use synchronous HTTP communication.

No message broker shall be included in the initial implementation.

### 7.2 Communication Rules

- Services shall communicate through defined APIs.
- HTTPX may be used for outbound HTTP requests.
- All outbound requests shall use configured timeouts.
- Service URLs shall be externalized through configuration.
- Remote responses shall be validated.
- Communication errors shall be handled explicitly.
- Retries shall be limited and safe.
- Idempotency shall be used for sensitive operations.

### 7.3 Communication Examples

- Order Service communicates with Cart Service.
- Order Service communicates with Catalog Service.
- Order Service communicates with Pricing Service.
- Order Service communicates with Inventory Service.
- Order Service communicates with Payment Service.
- Payment Service communicates with Razorpay.
- Notification Service communicates with the email test provider.

### 7.4 No Message Broker

Because no message broker is selected:

- No RabbitMQ or Kafka dependency is required initially.
- Services shall use HTTP communication.
- Notifications may use service-local background execution.
- Payment webhooks shall be handled directly by Payment Service.
- Payment status shall be communicated through authenticated API workflows.
- Scheduled reconciliation shall run within Payment Service.

Future broker adoption shall require an architecture change review.

---

## 8. Database Architecture

### 8.1 Database Ownership

Each microservice shall own its business data.

The architecture shall use separate PostgreSQL instances for database-owning services.

### 8.2 Database Allocation

Authentication Service owns authentication records.

User Service owns customer profiles and addresses.

Catalog Service owns products and categories.

Inventory Service owns stock and reservations.

Cart Service owns carts and cart items.

Wishlist Service owns wishlist records.

Order Service owns orders and order items.

Payment Service owns payments, attempts, refunds, and provider events.

Pricing Service owns pricing and tax configuration.

Promotion Service owns coupons and usage records.

Review Service owns reviews and ratings.

Return Service owns return requests.

Notification Service owns notification records.

Admin and Reporting Service may own reporting projections where persistent storage is required.

### 8.3 Database Access Rules

- Only the owning service can modify its database.
- Other services shall use APIs to access required information.
- Database credentials shall remain service-specific.
- Database migrations shall be managed independently using Alembic.

---

## 9. Django Administration Portal

Django shall provide the internal administration portal.

The communication flow shall be:

Django Admin Portal → API Gateway → Backend Microservice → Service-Owned PostgreSQL Database.

Responsibilities of Django:

- Administration screens.
- Administrator-facing workflows.
- Portal session management.
- API client integration.
- Displaying service responses.

Responsibilities of backend services:

- Authorization.
- Business rules.
- Data validation.
- Database operations.
- Audit logging.

Django shall not directly modify core business databases.

---

## 10. Payment Architecture

Razorpay Standard Checkout shall be used for the initial payment implementation.

Initial configuration:

- Razorpay Test Mode.
- INR.
- Credit Card.
- Debit Card.
- Automatic Capture.

Payment workflow:

1. Customer initiates payment.
2. Backend validates the order.
3. Payment Service creates a Razorpay order.
4. Customer completes checkout.
5. Payment Service verifies the signature.
6. Payment Service verifies provider payment status.
7. Payment Service processes verified webhook events.
8. Payment Service records the captured payment.
9. Order Service confirms the order after verification.

### Payment Rules

- Backend is authoritative for payment status.
- Webhook signatures must be verified.
- Duplicate events must be handled idempotently.
- Payment and order statuses must remain separate.
- Payment initiation and refund operations must support idempotency.
- Uncertain payment outcomes must be reconciled.
- Card numbers, CVV, PIN, and OTP must never be stored.

---

## 11. Security Architecture

The application shall implement:

- JWT authentication.
- Role-based authorization.
- Permission validation.
- Resource ownership checks.
- Secure password hashing.
- Pydantic input validation.
- Parameterized SQLAlchemy operations.
- Environment-based secrets.
- Explicit CORS policies.
- Rate limiting.
- Secure service-to-service authentication.
- Webhook signature verification.
- Audit logging.
- Secure error handling.

---

## 12. Local Deployment Architecture

The initial application shall run in a local development environment.

Docker Compose shall manage the required services.

The local environment shall include:

- FastAPI API Gateway.
- FastAPI microservices.
- Django administration portal.
- Separate PostgreSQL instances.
- Email test integration.
- Razorpay Test Mode integration.
- Health checks.
- Logging.

Jenkins shall execute the agreed build and testing pipeline.

Production hosting and live payment processing are deferred until lead approval.

---

## 13. Architecture Constraints

The following constraints shall apply:

- Single-vendor business model.
- Microservices architecture.
- FastAPI for backend services.
- Pydantic v2 for validation.
- FastAPI-based API Gateway.
- Synchronous HTTP communication initially.
- No message broker initially.
- Separate PostgreSQL instances for database-owning services.
- SQLAlchemy 2.x.
- Psycopg 3.
- Alembic.
- Django administration portal using protected APIs.
- INR currency.
- API prefix `/api/v1/`.
- Razorpay Test Mode.
- Docker and Docker Compose.
- Jenkins.
- Pytest.
- Monorepo.

---

## 14. Future Architectural Considerations

Future improvements may include:

- Message broker adoption.
- Distributed tracing.
- Centralized logging.
- Cloud deployment.
- Production payment processing.
- Distributed caching.
- Background worker infrastructure.
- Advanced monitoring.
- Search engine integration.
- Object storage.

These are future considerations and are not initial delivery commitments.

---

## 15. Document Acceptance Criteria

This document shall be ready for approval when:

- Architecture style is reviewed.
- Major services are identified.
- Technology responsibilities are documented.
- Service boundaries are clear.
- Django and FastAPI responsibilities are clear.
- Database ownership is documented.
- Communication patterns are documented.
- Payment integration architecture is documented.
- Security requirements are identified.
- Local deployment scope is defined.
- Architecture constraints are reviewed.

---

## 16. Document Status

**Document ID:** EC-SA-001  
**Document Name:** System Architecture Overview  
**Version:** 1.0  
**Status:** Draft for Review  
**Approval Status:** Pending Review and Approval

**Note:** This document describes the proposed architecture. Detailed service APIs, database schemas, event contracts, security flows, and deployment configurations shall be defined in their respective documents.