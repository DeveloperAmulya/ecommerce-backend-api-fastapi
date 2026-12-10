# Security Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-SEC-001
**Version:** 1.1
**Status:** Revised Draft for Review
**Architecture Style:** Microservices Architecture
**API Version:** `/api/v1/`
**Business Model:** Single Vendor
**Currency:** INR

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the security architecture of the E-Commerce Backend API.

It describes security controls for authentication, authorization, API access, inter-service communication, database access, payment processing, data protection, infrastructure, and operational activities.

The objective is to protect customer information, business data, payment-related information, application services, and administrative operations against unauthorized access and security threats.

## 1.2 Scope

The Security Architecture covers:

* Authentication and identity management.
* Role-Based Access Control (RBAC).
* JWT access and refresh tokens.
* Password security.
* API Gateway security.
* Microservice-to-microservice security.
* Database security and service-level isolation.
* Payment and webhook security.
* Input validation and application security.
* Data protection and secrets management.
* Logging and audit trails.
* Docker and infrastructure security.
* CI/CD pipeline security.
* Security testing.

## 1.3 Security Objectives

The system must provide:

* Confidentiality of customer and business information.
* Integrity of business transactions.
* Availability of application services.
* Secure authentication and authorization.
* Protection against unauthorized database access.
* Secure payment processing.
* Protection of sensitive configuration and credentials.
* Traceability of important administrative and financial operations.

---

# 2. Security Architecture Overview

The application follows a layered security architecture. Each layer is responsible for enforcing appropriate security controls.

## 2.1 Security Layers

### Client Security Layer

Responsibilities:

* Secure handling of authentication tokens.
* Sending authenticated API requests.
* Using HTTPS in production.
* Avoiding exposure of sensitive information in client-side logs.

### API Gateway Security Layer

Responsibilities:

* Routing incoming API requests.
* Validating access tokens.
* Applying gateway-level security policies.
* Rate limiting.
* CORS configuration.
* Request size restrictions.
* Correlation ID generation.
* Secure error responses.

Gateway token validation does not replace authorization checks inside individual services.

### Application Security Layer

Responsibilities:

* Business-level authorization.
* Customer ownership validation.
* Role and permission enforcement.
* Input validation.
* Business rule enforcement.
* Secure inter-service communication.

Each service must enforce authorization for the resources and operations it owns.

### Database Security Layer

Responsibilities:

* Database authentication.
* Restricted database permissions.
* Service-specific database ownership.
* Secure connection configuration.
* Protection of sensitive records.
* Backup security.

### External Integration Security Layer

Responsibilities:

* Secure Razorpay integration.
* Payment and webhook signature verification.
* Email provider credential protection.
* Secure communication with external providers when those integrations are configured.

## 2.2 Security Architecture Diagram

```mermaid
flowchart TB
    Customer[Customer]
    Admin[Administrator]

    subgraph Clients["Client Layer"]
        Web[Customer Application]
        Portal[Django Admin Portal]
    end

    subgraph Gateway["API Gateway Security"]
        API[FastAPI API Gateway]
        Rate[Rate Limiting]
        CORS[CORS Policies]
        JWT[JWT Validation]
    end

    subgraph Services["13 Business Services"]
        Auth[Authentication Service]
        User[User Service]
        Catalog[Catalog Service]
        Inventory[Inventory Service]
        Cart[Cart Service]
        Wishlist[Wishlist Service]
        Pricing[Pricing Service]
        Promotion[Promotion Service]
        Order[Order Service]
        Payment[Payment Service]
        Return[Return Service]
        Review[Review Service]
        Notification[Notification Service]
    end

    subgraph Data["PostgreSQL Logical Databases"]
        AuthDB[(Authentication DB)]
        UserDB[(User DB)]
        CatalogDB[(Catalog DB)]
        InventoryDB[(Inventory DB)]
        CartDB[(Cart DB)]
        WishlistDB[(Wishlist DB)]
        PricingDB[(Pricing DB)]
        PromotionDB[(Promotion DB)]
        OrderDB[(Order DB)]
        PaymentDB[(Payment DB)]
        ReturnDB[(Return DB)]
        ReviewDB[(Review DB)]
        NotificationDB[(Notification DB)]
    end

    subgraph External["External Integrations"]
        Razorpay[Razorpay Test Mode]
        Email[Email Provider]
    end

    Customer --> Web
    Admin --> Portal
    Web --> API
    Portal --> API
    API --> Rate --> CORS --> JWT

    JWT --> Auth
    JWT --> User
    JWT --> Catalog
    JWT --> Inventory
    JWT --> Cart
    JWT --> Wishlist
    JWT --> Pricing
    JWT --> Promotion
    JWT --> Order
    JWT --> Payment
    JWT --> Return
    JWT --> Review
    JWT --> Notification

    Auth --> AuthDB
    User --> UserDB
    Catalog --> CatalogDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Order --> OrderDB
    Payment --> PaymentDB
    Return --> ReturnDB
    Review --> ReviewDB
    Notification --> NotificationDB

    Payment --> Razorpay
    Notification --> Email
```

The diagram represents logical ownership. Each service accesses only its own logical database. All logical databases initially run on one PostgreSQL server/container in the local-development environment.

---

# 3. Authentication Architecture

## 3.1 Authentication Mechanism

The application uses JWT-based authentication.

Authentication is managed by the Authentication Service.

The Authentication Service owns customer credentials and authentication-related records. The User Service owns customer profiles and addresses.

## 3.2 Authentication Components

* Registration API.
* Login API.
* Password Hashing Component.
* JWT Access Token Generator.
* Refresh Token Manager.
* Token Validation Component.
* Logout and Revocation Component.

## 3.3 Registration Security

During customer registration:

1. Receive registration details.
2. Validate the input.
3. Check email uniqueness through the responsible authentication workflow.
4. Apply the approved password policy.
5. Hash the password using a suitable password-hashing algorithm.
6. Store authentication credentials securely in the Authentication Service database.
7. Create customer profile information through the User Service.
8. Never store plain-text passwords.

Since Authentication Service and User Service own separate databases, registration must handle partial failures. The workflow must support tracking, retrying, or reconciling incomplete registration operations without creating duplicate accounts.

## 3.4 Login Security

During login:

1. Receive email and password.
2. Retrieve credential information from Authentication Service.
3. Verify the password hash.
4. Check account status.
5. Generate an access token.
6. Generate a refresh token.
7. Store refresh-token information securely.
8. Return authentication information.

## 3.5 JWT Access Token

The access token is used to authenticate protected API requests.

The token should contain only the claims required for authentication and authorization, such as:

* Subject or user ID.
* Role or relevant permission claims.
* Issued-at timestamp.
* Expiry timestamp.
* Issuer.
* Audience.
* Token identifier, where required.

Security requirements:

* Configure an expiration period.
* Validate signature, issuer, audience, and expiry.
* Use an explicitly configured signing algorithm.
* Protect signing keys and define a key-rotation approach.
* Do not include passwords or unnecessary personal information in token claims.

## 3.6 Refresh Token

Refresh tokens are used to obtain new access tokens.

Security requirements:

* Store refresh-token information securely; store token hashes rather than reusable raw token values where applicable.
* Use refresh-token rotation.
* Revoke tokens during logout where applicable.
* Detect reuse of revoked or rotated tokens.
* Apply expiration policies.
* Avoid exposing refresh tokens in application logs.

## 3.7 Password Security

* Use a dedicated password-hashing algorithm such as Argon2id or an appropriately configured bcrypt implementation.
* Never store plain-text passwords.
* Never log passwords.
* Validate password strength according to the approved policy.
* Avoid returning information that reveals whether a particular password is correct.

---

# 4. Authorization Architecture

## 4.1 Authorization Mechanism

The application uses Role-Based Access Control (RBAC).

Access to protected resources depends on the authenticated user's role, permissions, and ownership of the requested resource.

## 4.2 Proposed Roles

### Customer

Permissions, subject to approved user stories:

* View products.
* Manage own profile.
* Manage own addresses.
* Manage own cart.
* Manage own wishlist.
* Place orders.
* View own orders.
* View own payments.
* Submit eligible product reviews.
* Request eligible returns.

### Administrator

Proposed administrative permissions:

* Manage products and categories.
* Manage inventory.
* View and manage authorized orders.
* Manage coupons and promotions.
* Moderate reviews.
* Review return requests.
* Perform authorized administrative operations.
* Access authorized reports.

### Super Administrator

This is a proposed elevated role, not an automatically approved business requirement.

Potential permissions:

* Manage administrator access.
* Manage administrative permissions.
* Access restricted system configuration.
* Perform authorized high-privilege operations.

Final role definitions and permissions must remain consistent with the approved Authentication and Authorization Epic. Any additional role or permission must be reviewed before implementation.

## 4.3 Authorization Rules

* Customers can access only their own protected resources.
* Administrators can perform only operations permitted by their assigned roles.
* Administrative endpoints must not be accessible to ordinary customers.
* Payment information must be restricted to authorized users.
* Refund operations must follow the approved refund authorization rules.
* Resource ownership must be checked within the service responsible for that resource.
* A valid JWT alone does not grant permission to perform every operation.

## 4.4 Authorization Flow

```mermaid
flowchart TD
    A([Start]) --> B[Receive API Request]
    B --> C[Extract Access Token]
    C --> D{Token Present?}

    D -- No --> E[Return 401 Unauthorized]
    D -- Yes --> F[Validate JWT]

    F --> G{Token Valid?}
    G -- No --> H[Reject Request]
    G -- Yes --> I[Extract User Identity and Claims]

    I --> J[Check Required Permission]
    J --> K{Permission Granted?}

    K -- No --> L[Return 403 Forbidden]
    K -- Yes --> M[Validate Resource Ownership]

    M --> N{Ownership or Access Valid?}
    N -- No --> O[Reject Resource Access]
    N -- Yes --> P[Execute Business Operation]

    P --> Q([End])
    E --> Q
    H --> Q
    L --> Q
    O --> Q
```

---

# 5. API Gateway Security

## 5.1 Responsibilities

The FastAPI API Gateway is responsible for gateway-level security controls and routing incoming requests to the appropriate backend services.

## 5.2 Security Controls

### Authentication

* Validate access tokens on protected routes.
* Reject invalid or expired tokens.
* Apply appropriate public and protected route policies.
* Forward authenticated identity information securely.
* Backend services must independently enforce relevant authorization and ownership rules.

### Rate Limiting

Apply configurable request limits to protect against abuse.

Higher-risk endpoints should receive stricter limits, including:

* Login.
* Registration.
* Password recovery, if implemented.
* Payment initiation.
* Coupon validation.
* Sensitive administrative operations.

### CORS

* Allow only configured frontend origins.
* Avoid unrestricted wildcard origins in production.
* Configure allowed methods and headers explicitly.
* Configure credential support carefully.

### Request Validation

* Validate request payloads.
* Apply request size limits.
* Reject malformed requests.
* Avoid trusting client-provided prices or payment totals.
* Perform business-level validation in the responsible backend service.

### Error Handling

* Return consistent error structures.
* Avoid exposing stack traces.
* Avoid returning internal database details.
* Avoid exposing credentials or provider secrets.

---

# 6. Microservice Communication Security

## 6.1 Communication Mechanism

Backend services communicate using synchronous HTTP APIs.

HTTPX is used for inter-service HTTP communication in the initial implementation.

## 6.2 Security Requirements

* Protect internal service endpoints.
* Authenticate service-to-service requests.
* Use service-specific identities or credentials where appropriate.
* Authorize each service operation.
* Configure request timeouts.
* Avoid unlimited retries.
* Retry only suitable transient or idempotent operations.
* Validate received request data.
* Use correlation IDs.
* Never expose internal credentials in API responses.
* Keep internal service endpoints inaccessible from public client networks.

## 6.3 Internal Service Security

A service must not assume that a request is trusted merely because it originates from another internal service.

Sensitive operations must verify the caller's identity and permission.

The exact internal authentication mechanism and credential-distribution approach must be defined before implementation. It must support the approved microservices architecture without allowing public clients to impersonate internal services.

Production communication must use appropriately secured network connections.

---

# 7. Database Security Architecture

## 7.1 Database Strategy

PostgreSQL is the primary database technology.

For the initial local-development environment:

* One PostgreSQL server/container hosts separate logical databases for database-owning services.
* Each service has its own database user and credentials.
* Each service accesses only its own logical database.
* Services must not directly access another service's database.
* Separate PostgreSQL servers or containers may be considered in a future deployment architecture.

## 7.2 Database Security Controls

* Use service-specific database credentials.
* Apply least-privilege database permissions.
* Restrict network access to the PostgreSQL container.
* Do not expose database ports publicly in production.
* Store database credentials outside source code.
* Use parameterized database operations.
* Use SQLAlchemy 2.x safely.
* Use Psycopg 3 for PostgreSQL connectivity.
* Use independent Alembic migration histories for each database-owning service.
* Encrypt backups when supported by the deployment environment.
* Restrict access to backup files.
* Maintain database audit information for important operations where required.

## 7.3 Database Ownership

Each service accesses only its own database.

Examples:

* Authentication Service → Authentication DB.
* User Service → User DB.
* Catalog Service → Catalog DB.
* Inventory Service → Inventory DB.
* Cart Service → Cart DB.
* Wishlist Service → Wishlist DB.
* Pricing Service → Pricing DB.
* Promotion Service → Promotion DB.
* Order Service → Order DB.
* Payment Service → Payment DB.
* Return Service → Return DB.
* Review Service → Review DB.
* Notification Service → Notification DB.

No direct cross-service database access is permitted.

---

# 8. Payment Security Architecture

## 8.1 Payment Provider

Razorpay Standard Checkout – Test Mode, or a controlled payment mock for local development.

The initial project payment flow uses INR and simulated credit-card or debit-card payments.

## 8.2 Payment Security Responsibilities

* Create provider orders from backend services.
* Calculate payment amounts on the backend.
* Validate amount and currency.
* Verify payment signatures.
* Verify captured payment state.
* Verify webhook signatures.
* Process webhook events idempotently.
* Maintain payment audit logs.
* Restrict refund operations.
* Protect provider credentials.
* Prevent duplicate payment and refund processing.

## 8.3 Sensitive Payment Information

The application must never store:

* Card numbers.
* CVV.
* Card PIN.
* OTP.
* Sensitive card authentication credentials.

Only permitted payment metadata should be stored.

Examples:

* Internal payment ID.
* Provider payment ID.
* Provider order ID.
* Payment status.
* Amount.
* Currency.
* Payment method category.
* Provider event ID.
* Relevant timestamps.

Payment processing must use the provider's supported checkout and test-mode mechanisms. The application must not collect or persist raw card authentication data.

## 8.4 Webhook Security

Webhook processing must:

1. Receive the original raw request body.
2. Read the provider signature.
3. Verify the signature using the configured webhook secret.
4. Reject invalid signatures.
5. Identify the provider event.
6. Check for duplicate events.
7. Validate the payment reference.
8. Apply permitted state transitions.
9. Persist the event and its processing status durably.
10. Acknowledge the webhook after durable acceptance.
11. Process downstream business actions safely, with retries and reconciliation where required.

Webhook processing must be idempotent. Repeated delivery of the same event must not create duplicate payment or order actions.

## 8.5 Refund Security

* Refund processing must follow the approved Return and Refund user stories and payment rules.
* Customer-requested refund decisions must follow the approved authorization workflow.
* Automatic refunds for late or duplicate successful captures must follow the finalized payment rules.
* Validate refundable amounts.
* Prevent duplicate refund requests.
* Apply idempotency.
* Maintain refund audit records.
* Restrict refund status access.

The Return Service owns the return workflow. The Payment Service owns payment and refund transaction state and provider interactions.

---

# 9. Input Validation and Application Security

## 9.1 Input Validation

Pydantic v2 is used for request and response validation.

Validation includes:

* Required fields.
* Data types.
* String length.
* Numeric limits.
* Email formats.
* Quantity constraints.
* Amount constraints.
* Enum values.
* Nested request structures.

Validation must also enforce relevant business rules in the responsible service.

## 9.2 Application Security Controls

* Use parameterized database operations.
* Prevent SQL injection.
* Apply output encoding where applicable.
* Validate file uploads.
* Restrict file types and sizes.
* Prevent insecure direct object references through ownership checks.
* Avoid exposing internal exceptions.
* Protect against mass assignment by defining explicit schemas.
* Avoid accepting sensitive business values directly from clients without backend verification.

## 9.3 File Upload Security

For product images:

* Validate permitted file types.
* Validate file size.
* Generate safe storage names.
* Avoid trusting client-supplied filenames.
* Prevent executable file uploads.
* Restrict access to uploaded files.
* Store files outside sensitive application directories where appropriate.

---

# 10. Secrets Management

## 10.1 Sensitive Configuration

The following values must be treated as secrets:

* Database passwords.
* JWT signing keys.
* Refresh-token secrets, where separately configured.
* Razorpay API secrets.
* Razorpay webhook secrets.
* Email provider credentials.
* Internal service credentials.

## 10.2 Local Development

Use environment variables and local environment files.

Example:

```env
APP_ENV=development

AUTH_DATABASE_URL=
USER_DATABASE_URL=
CATALOG_DATABASE_URL=
INVENTORY_DATABASE_URL=

JWT_SECRET_KEY=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

EMAIL_PROVIDER_API_KEY=
```

The example is illustrative. Each service must receive only the configuration and credentials it requires.

## 10.3 Git Security

* Never commit `.env` files.
* Maintain `.env.example` without real credentials.
* Add secret files to `.gitignore`.
* Do not hardcode credentials.
* Rotate credentials when exposure is suspected.
* Scan repositories for accidentally committed secrets.
* Do not print secrets in application or CI/CD logs.

## 10.4 Production

Use an appropriate secrets-management mechanism.

Production credentials must be separate from local-development and test credentials.

---

# 11. Logging and Audit Security

## 11.1 Application Logging

Logs must contain useful operational information without exposing sensitive information.

Recommended fields:

* Timestamp.
* Service name.
* Log level.
* Correlation ID.
* Request identifier.
* Operation name.
* Error category.
* Relevant non-sensitive context.

## 11.2 Sensitive Information Restrictions

Never log:

* Passwords.
* JWT signing secrets.
* Full access or refresh tokens.
* Card numbers.
* CVV.
* OTP.
* Database passwords.
* Razorpay secrets.
* Webhook secrets.

## 11.3 Audit Logging

Maintain audit records for important operations:

* Authentication events.
* Administrative changes.
* Product updates.
* Inventory adjustments.
* Order status changes.
* Payment status changes.
* Refund approvals.
* Refund processing.
* Webhook processing.
* Reconciliation results.

Audit records should capture actor, action, timestamp, target resource, and relevant non-sensitive details.

Each service must record audit information for the operations it owns. Access to audit records must be restricted.

---

# 12. Infrastructure and Container Security

## 12.1 Docker Security

* Use trusted base images.
* Pin dependency versions.
* Avoid running containers as root where possible.
* Keep images updated.
* Avoid embedding secrets in Docker images.
* Restrict unnecessary container capabilities.
* Expose only required ports.
* Use separate internal networks where appropriate.
* Avoid mounting sensitive host directories unnecessarily.
* Keep PostgreSQL accessible only to authorized application services and administrative tooling.

## 12.2 Network Security

* Restrict database network access.
* Expose only the required application entry points.
* Keep internal service ports private.
* Use HTTPS for production external traffic.
* Apply appropriate firewall and network access rules.
* Avoid exposing internal service endpoints directly to public clients.

## 12.3 CI/CD Security

* Restrict Jenkins access.
* Store credentials in Jenkins Credentials Management.
* Avoid printing secrets in pipeline logs.
* Restrict build and deployment permissions.
* Protect production deployment credentials.
* Scan dependencies and container images where configured.
* Run automated tests as part of the pipeline.

---

# 13. Security Testing Strategy

The project must include security testing as part of the QA process.

## 13.1 Authentication Testing

* Valid login.
* Invalid password.
* Expired token.
* Invalid token.
* Refresh-token rotation.
* Logout and token revocation.
* Invalid refresh-token reuse.

## 13.2 Authorization Testing

* Customer accessing own resources.
* Customer accessing another customer's resources.
* Customer accessing admin endpoints.
* Unauthorized refund operation.
* Invalid role permissions.
* Service-level resource ownership enforcement.

## 13.3 API Security Testing

* Invalid request payloads.
* SQL injection attempts.
* Rate limiting.
* CORS restrictions.
* Oversized requests.
* Invalid file uploads.
* Sensitive information exposure.
* Unauthorized internal service requests.

## 13.4 Payment Security Testing

* Invalid payment signature.
* Invalid webhook signature.
* Duplicate webhook.
* Incorrect payment amount.
* Incorrect currency.
* Duplicate capture.
* Late successful payment.
* Unauthorized refund.
* Duplicate refund request.
* Webhook retry and reconciliation behavior.

## 13.5 Database Security Testing

* Restricted database credentials.
* Unauthorized database access.
* Cross-service database access prevention.
* Migration permissions.
* Backup access restrictions.

---

# 14. Security Architecture Constraints

The initial implementation follows these decisions:

* JWT-based authentication.
* Role-Based Access Control.
* Pydantic v2 validation.
* PostgreSQL logical database isolation by service.
* One PostgreSQL server/container for the initial local-development environment.
* SQLAlchemy 2.x.
* Psycopg 3.
* Independent Alembic migration histories.
* Secure password hashing.
* API Gateway security controls.
* Authenticated internal service communication.
* HTTPX for synchronous inter-service communication.
* Razorpay Test Mode or a controlled payment mock.
* Webhook signature verification.
* Idempotent payment processing.
* No storage of sensitive card authentication data.
* Secrets excluded from Git.
* Docker-based local environment.
* Django Admin Portal accesses backend functionality through protected APIs and must not access service databases directly.

---

# 15. Future Security Enhancements

The following enhancements may be considered after initial approval:

* Centralized identity provider.
* Multi-factor authentication.
* Advanced fraud detection.
* Centralized secrets management.
* Web Application Firewall.
* Advanced API threat protection.
* Centralized security monitoring.
* Distributed tracing.
* Automated vulnerability scanning.
* Container runtime security.
* Advanced audit and compliance reporting.

These are future enhancements and are not automatically part of the initial implementation scope.

---

# 16. Security Acceptance Criteria

The Security Architecture is ready for approval when:

* Authentication architecture is documented.
* Authorization roles and responsibilities are defined consistently with approved user stories.
* JWT security is documented.
* Password security is documented.
* API Gateway security is documented.
* Internal service security is documented.
* Database ownership and access controls match the approved architecture.
* Payment security is documented.
* Webhook security and durable event acceptance are documented.
* Secrets management is documented.
* Audit logging is documented.
* Container security is documented.
* Security testing requirements are identified.
* Registration failure handling across Authentication and User Services is addressed.
* The design is consistent with approved user stories, payment rules, and architecture decisions.

---

# 17. Document Approval

**Document ID:** EC-SEC-001
**Document Name:** Security Architecture Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.
