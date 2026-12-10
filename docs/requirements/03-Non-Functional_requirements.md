
























Non-Functional Requirements Document (NFRD)
Document ID: EC-NFRD-001
Project: E-Commerce Backend API (EC-001)
Version: 1.0 – Draft for Review
Business Model: Single Vendor
Architecture: Microservices (13 business services)

1. Purpose
This document defines the non-functional requirements of the E-Commerce Backend API.

It describes the quality attributes, operational constraints, security requirements, reliability expectations, performance targets, maintainability standards, and verification expectations of the application.

The purpose is to ensure that the application is secure, reliable, scalable, maintainable, testable, and suitable for the planned project demonstration.

2. Non-Functional Requirements
NFR-001: Performance
The application shall target a p95 API response time below 500 milliseconds under defined normal API testing conditions.
External payment-provider latency shall be excluded from this measurement.
Performance shall be verified through repeatable load testing.
Critical API operations shall be optimized to avoid unnecessary database queries.
NFR-002: Scalability
The application shall support increased traffic through optimized application and database access.
Database queries shall be optimized using appropriate indexes and query strategies.
The application architecture shall allow future enhancements without major structural changes.
Scalability shall be evaluated using the defined dataset and concurrency tests.
NFR-003: Security
Sensitive information and protected endpoints shall be secured.
Authentication and authorization shall be enforced for protected operations.
User access shall be controlled through roles, permissions, and resource ownership.
Security shall be verified through security testing and code reviews.
NFR-004: Availability
The initial monthly availability target for a future hosted environment shall be 99.5%.
This is a project target and not a measured guarantee for the local demonstration.
Application health checks shall be available to verify service status.
NFR-005: Reliability
Critical database operations shall maintain transaction consistency.
Order, inventory, payment, and refund operations shall handle failures safely.
The application shall avoid inconsistent business states during transaction failures.
Reliability shall be verified through transaction testing and failure-injection testing.
NFR-006: Maintainability
The system shall follow the microservices architecture with 13 business services and explicit service ownership.
Each service shall be independently buildable and runnable, with its own configuration, API contract, database credentials and migration history.
Service boundaries shall prevent direct cross-service database access.
The API Gateway shall route external requests and apply shared gateway controls; business rules remain within owning services.
The initial local environment may use one PostgreSQL server/container hosting 13 separate logical databases with service-specific credentials.
Code shall follow separation of concerns.
Routers, schemas, services, repositories, models, and integrations shall have clearly defined responsibilities.
Naming conventions and coding standards shall remain consistent.
Architecture and code reviews shall be used to verify maintainability.
NFR-007: Testability
Critical business workflows shall have automated tests.
Unit tests, API tests, integration tests, and regression tests shall be maintained.
Pytest shall be used for automated testing.
Important business scenarios shall be covered by test cases.
NFR-008: Logging
Important application events and errors shall be recorded.
Logs shall support troubleshooting and debugging.
Sensitive information shall not be included in application logs.
Passwords, access tokens, secrets, and sensitive payment information shall never be logged.
NFR-009: Documentation
The application shall provide OpenAPI documentation.
API endpoints, request schemas, response schemas, and error responses shall be documented.
Swagger UI shall be available during local development.
Project architecture and setup instructions shall be documented.
NFR-010: Deployment
The application shall support Docker-based execution.
Docker Compose shall be used for repeatable local multi-service environment setup, including Gateway, business services and PostgreSQL.
Application and database services shall be configured consistently.
Docker build and Compose smoke tests shall verify the local environment.
NFR-011: CI/CD
Jenkins shall automate the agreed build and testing stages.
The pipeline shall execute the required automated tests.
Build and test results shall be available for review.
Deployment automation shall follow the approved project scope.
NFR-012: Data Integrity
Database constraints and relationships shall protect data integrity.
Primary keys, foreign keys, unique constraints, and check constraints shall be used where appropriate.
Database migrations shall be managed through Alembic.
Database integrity shall be verified through constraint, migration, and integrity tests.
NFR-013: Monitoring
The application shall provide health-check functionality.
Operational information shall be available through application logs.
Health endpoints and logs shall support basic troubleshooting.
Production monitoring decisions shall be finalized after lead approval. The initial demo requires basic health checks, structured logs and correlation IDs.
NFR-014: Backup and Recovery
PostgreSQL backup and recovery procedures shall be documented.
A database restore test shall be performed and documented.
Recovery procedures shall help restore database availability after a failure.
Backup frequency and retention policies shall be finalized before production deployment.
NFR-015: Compatibility
APIs shall return consistent JSON response formats.
Request validation and response structures shall follow the approved API conventions.
HTTP status codes shall be used consistently.
Compatibility shall be verified through API contract and response tests.
3. Performance and Test Dataset Targets
The following values are planned testing targets from the project SRS. They are not achieved performance results or confirmed production capacity.

3.1 Concurrent Users
Target concurrent virtual users: 500.
This target shall be evaluated during performance testing.
Actual performance results shall be documented after executing the load tests.
3.2 Product Dataset
Target product records: 20,000.
Synthetic product data shall be used for performance testing.
3.3 Customer Dataset
Target customer records: 50,000.
Synthetic customer data shall be used for performance testing.
3.4 Order Dataset
Target order records: 150,000.
Order-related data shall be prepared for database and performance testing.
3.5 API Response Time
Target p95 API response time: below 500 milliseconds.
External payment-provider latency shall be excluded.
3.6 Checkout Response Time
Target critical checkout API response time: below 1 second.
External payment-provider latency shall be excluded.
3.7 Performance Verification
Performance testing shall evaluate:

API response times.
Database query performance.
Concurrent request handling.
Application resource utilization.
Checkout workflow performance.
Application behaviour under increased traffic.
4. Security Requirements
4.1 Authentication
JWT-based authentication shall be implemented.
JWT signatures shall be validated.
Token expiration shall be checked.
Required token claims shall be validated.
Protected APIs shall reject unauthenticated requests.
4.2 Authorization
Role-based and permission-based access control shall be implemented.
Customer and administrator permissions shall be separated.
Resource ownership shall be verified before accessing or modifying user-specific resources.
Unauthorized access shall be rejected.
4.3 Password Security
Plaintext passwords shall never be stored.
Passwords shall be stored using secure password hashing.
Password-related operations shall follow secure implementation practices.
4.4 Input Validation
Pydantic v2 shall be used for API request validation.
Invalid input shall be rejected with appropriate validation responses.
Business-level validation shall be implemented in the appropriate service layer.
4.5 Database Security
SQLAlchemy parameterized operations shall be used for database access.
Database constraints shall enforce data integrity.
Database credentials shall be protected.
Direct construction of unsafe SQL queries shall be avoided.
4.6 Secrets Management
Database credentials and provider API keys shall be stored in environment variables or appropriate secret configuration.
Secrets shall never be committed to GitHub.
Sensitive configuration shall be excluded from public source control.
Example environment files shall contain placeholders only.
4.7 Rate Limiting
Authentication endpoints shall be protected against excessive requests.
Other sensitive endpoints shall have appropriate rate-limiting controls.
Rate-limiting behaviour shall be verified through testing.
4.8 CORS Configuration
Explicit allowed origins shall be configured.
Unnecessary origins shall not be allowed.
CORS configuration shall be reviewed before production deployment.
4.9 Payment Security
Payment-provider webhook signatures shall be verified.
Browser checkout success alone shall not be treated as authoritative payment confirmation.
Payment status shall be verified by the backend.
Payment and refund operations shall be protected against duplicate processing.
4.10 Payment Card Data Protection
Card numbers shall never be stored.
CVV shall never be stored.
PIN shall never be stored.
OTP shall never be stored.
Only permitted and safe payment metadata shall be retained.
4.11 Logging Security
Passwords shall not be logged.
Access tokens shall not be logged.
API secrets shall not be logged.
Sensitive payment information shall not be logged.
Logs shall avoid exposing confidential user information.
4.12 Error Handling Security
Internal stack traces shall not be exposed to API clients.
Raw SQL queries shall not be exposed in API error responses.
Internal configuration details shall not be exposed.
Appropriate and consistent error responses shall be returned.
4.13 Transport Security
HTTPS shall be required in production.
Local development may use the approved local development configuration.
Production security configuration shall be reviewed before deployment.
5. Reliability and Data Integrity
The application shall maintain reliable business operations and consistent database records.

The following requirements shall be followed:

Critical order operations shall use explicit database transaction boundaries.
Inventory updates shall maintain consistency.
Payment and refund operations shall maintain consistent financial records.
Database constraints shall protect relationships and business data.
Inventory reservation shall handle concurrent requests safely.
Coupon usage shall handle concurrent requests safely.
Payment initiation shall support idempotency where required.
Refund processing shall support idempotency where required.
Webhook processing shall support duplicate-event handling.
Reconciliation operations shall support safe repeated execution.
Unknown payment outcomes shall remain uncertain until verified.
Financial and audit records shall not be silently deleted or overwritten.
Transaction failures shall not leave the application in an inconsistent business state.
Microservices reliability controls
Inter-service HTTP calls shall use explicit connection/read timeouts.
Internal service requests shall carry a correlation ID for end-to-end troubleshooting.
Retries shall be bounded and used only for transient failures and operations safe to repeat.
Non-idempotent commands shall use idempotency keys or equivalent deduplication.
Service failures shall return controlled errors and shall not expose stack traces or secrets.
Distributed business workflows shall persist state and support safe recovery/compensation.
Critical asynchronous work shall be stored durably before a worker processes it.
Each service shall expose liveness and readiness checks; readiness may include its required database dependency.
6. Availability, Recovery, and Operations
The initial SRS availability target is 99.5% monthly for a future hosted environment.
This target is not a local demonstration availability guarantee.
Health-check endpoints shall be provided.
Operational logs shall be maintained without exposing secrets.
PostgreSQL backup and recovery procedures shall be documented.
A database restore test shall be performed.
External provider failures shall be handled without corrupting internal application state.
The local development and demonstration environment shall have repeatable setup instructions.
Production operational requirements shall be finalized after lead approval.
7. Maintainability and Architecture
The system shall follow the approved microservices architecture.

The initial architecture comprises 13 business services: Authentication, User, Catalog, Inventory, Cart, Wishlist, Pricing, Promotion, Order, Payment, Return, Review and Notification. Category is part of Catalog Service. The API Gateway is infrastructure, not a business service. The Django Admin Portal communicates through protected APIs and does not connect directly to service databases.

Each service owns its database schema and Alembic migration history. For local development, one PostgreSQL server/container may host 13 separate logical databases, each protected by service-specific credentials and privileges. This is a local resource arrangement; it does not merge service ownership.

7.1 Backend Architecture
Each FastAPI business microservice shall own the business logic and APIs for its bounded context. The API Gateway shall route external requests to the relevant service.

The Django administration portal shall consume protected service APIs through the API Gateway for administrative operations.

Business rules shall not be duplicated between FastAPI and Django.

The Django administration portal shall not independently write to service-owned business records in PostgreSQL.

7.2 Service-Level Application Layer Separation
The application shall maintain clear separation between:

API Routers
Dependencies
Pydantic Schemas
Services
Repositories
SQLAlchemy Models
Database Configuration
External Integrations
Core Configuration
7.3 Database Technologies and Ownership
PostgreSQL shall be used as the primary relational database.
SQLAlchemy 2.x shall be used for ORM and database operations.
Psycopg 3 shall be used as the PostgreSQL driver.
Alembic shall manage database schema migrations.
7.4 Configuration Management
Application configuration shall be externalized.
Environment-specific settings shall be maintained separately.
Secrets shall not be hardcoded.
Development and testing configurations shall be clearly separated.
7.5 Coding Standards
Consistent naming conventions shall be followed.
Reusable components shall be preferred.
Business logic shall remain in the service layer.
Database operations shall remain in the repository/data-access layer.
Error handling shall follow consistent conventions.
API versioning and documentation shall be maintained.
8. Testability and Quality Assurance
The application shall be verified through multiple testing levels.

8.1 Unit Testing
Unit tests shall cover:

Business rules.
Price calculations.
Tax calculations.
Discount calculations.
Input validators.
Service-layer logic.
Utility functions.
8.2 API Testing
API tests shall cover:

Request validation.
Response validation.
HTTP status codes.
Authentication.
Authorization.
Error responses.
API contract consistency.
8.3 Integration Testing
Integration tests shall cover:

FastAPI and PostgreSQL integration.
SQLAlchemy database operations.
Repository and service interactions.
External integration behaviour using test configurations.
8.4 Security Testing
Security tests shall cover:

JWT validation.
Role-based access control.
Permission checks.
Resource ownership.
Unauthorized access attempts.
Sensitive information exposure.
8.5 Database Testing
Database tests shall cover:

Primary key constraints.
Foreign key constraints.
Unique constraints.
Check constraints.
Database migrations.
Transaction commit and rollback.
Data integrity.
8.6 Concurrency Testing
Concurrency tests shall cover:

Inventory reservation.
Coupon usage.
Duplicate payment operations.
Duplicate refund operations.
Concurrent order operations.
8.7 Payment Testing
Payment tests shall use Razorpay Test Mode.

They shall cover:

Successful sandbox payment.
Failed sandbox payment.
Payment signature verification.
Duplicate webhook events.
Out-of-order webhook events.
Payment status verification.
Refund processing.
Payment reconciliation.
Idempotency behaviour.
Real card details and real-money transactions shall not be used in the initial local demonstration.

8.8 Performance Testing
Performance tests shall evaluate:

Defined synthetic dataset targets.
Concurrent virtual users.
API response time.
Critical checkout response time.
Database performance.
Application behaviour under load.
8.9 Regression Testing
Existing functionality shall be retested after changes.
Critical business workflows shall remain functional.
Previously fixed defects shall be covered by regression tests where appropriate.
9. CI/CD and Deployment Constraints
Docker shall provide repeatable application execution.
Docker Compose shall be used for the local development environment.
Jenkins shall automate the agreed build and testing stages.
Git and GitHub shall manage source code and project documentation.
Secrets shall not be committed to source control.
Automated test results shall be reviewed before accepting changes.
The initial delivery scope is local development, multi-service integration testing, project demonstration, and lead approval on December 31, 2026.
Production hosting and live payment processing are deferred until lead approval.
Production deployment requirements shall be finalized after the initial project review.
10. Open Decisions
The following decisions remain open and shall be finalized before the relevant implementation or production activity:

10.1 Performance Testing
Final load-test workload profile.
User ramp-up duration.
Test execution duration.
Performance testing environment.
10.2 Backup and Recovery
Backup frequency.
Backup retention period.
Recovery Point Objective (RPO).
Recovery Time Objective (RTO).
10.3 Production Monitoring
Production monitoring tools.
Alerting tools.
Operational dashboard requirements.
Monitoring responsibilities.
These decisions shall be finalized after lead approval.

10.4 Availability Measurement
Measurement window for the 99.5% monthly availability target.
Availability calculation method.
Planned maintenance treatment.
10.5 Admin Portal Compatibility
Supported browser versions.
Admin portal compatibility targets.
Final browser testing scope.
11. Acceptance Criteria
The Non-Functional Requirements Document shall be considered ready for approval when:

All identified non-functional requirement categories are documented.
Performance targets are clearly defined.
Security requirements are documented.
Reliability and data-integrity expectations are documented.
Maintainability and architecture requirements are aligned with the approved project architecture.
Testing expectations are documented.
Docker and Jenkins expectations are defined.
Open decisions are identified without presenting them as finalized values.
Requirements are reviewed against the approved project scope and SRS.
12. Document Status
Delivery boundary: Local development, multi-service integration testing, demonstration and project-lead review on 31 December 2026. Production hosting and live payment processing are not part of this initial delivery.

Architecture baseline: 13 business microservices. Category belongs to Catalog Service; API Gateway is infrastructure; Django Admin Portal uses protected APIs; each service owns its logical database. The local environment may use one PostgreSQL server/container with 13 logical databases and separate credentials.

Document ID: EC-NFRD-001
Document Name: Non-Functional Requirements Document
Version: 1.1
Status: Revised Draft – Pending Review and Approval
Project: E-Commerce Backend API (EC-001)
Business Model: Single Vendor
Architecture: Microservices (13 business services)

Approval Status: Pending Review and Approval

Note: Performance values and availability figures in this document are project targets. They must not be represented as achieved results until verified through actual testing.




