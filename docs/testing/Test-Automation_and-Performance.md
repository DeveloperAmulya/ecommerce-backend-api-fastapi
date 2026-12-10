





























































































Test Automation and Performance Testing
E-Commerce Backend API – Online Shopping Management System
Document ID: EC-TAP-001
Version: 1.1
Status: Updated – Project Review
Project ID: EC-001
Architecture: Microservices
Backend Framework: FastAPI
Admin Portal: Django
Testing Framework: Pytest
Database: PostgreSQL
ORM: SQLAlchemy 2.x
Driver: Psycopg 3
Migration Tool: Alembic
Containerization: Docker
CI/CD: Jenkins
Initial Testing Target: Local Development and Project Demonstration

1. Document Purpose
This document defines the test automation strategy and performance testing approach for the E-Commerce Backend API.

It explains how automated tests will be designed, organized, executed, reported and integrated into the Jenkins CI pipeline.

It also defines the approach for measuring application performance, load handling, stress behaviour, concurrency, database performance and service reliability.

The objective is to establish a repeatable automated testing process that validates application quality throughout development and provides measurable evidence before the project-lead demonstration.

2. Testing Automation Objectives
The automation strategy must achieve the following objectives:

Automate repeatable functional tests.
Reduce repetitive manual testing.
Validate FastAPI endpoints using automated API tests.
Validate Django Admin functionality.
Automate business logic testing.
Automate database integration testing.
Validate microservice communication.
Automate payment workflow tests using Razorpay Test Mode or controlled mocks.
Validate database transactions and concurrency.
Execute regression tests after application changes.
Integrate automated testing with Jenkins.
Generate test execution reports.
Measure code coverage.
Identify performance bottlenecks.
Validate the SRS performance objectives.
Maintain traceability between automated tests and approved requirements.
3. Test Automation Technology Stack
Component	Technology	Purpose
Programming Language	Python	Test implementation
Test Framework	Pytest	Test execution
API Testing	FastAPI TestClient / HTTPX	API validation
Async API Testing	HTTPX	Asynchronous HTTP testing
Coverage	pytest-cov	Code coverage
Code Quality	Ruff	Linting and formatting checks
Database	PostgreSQL	Database integration testing
ORM	SQLAlchemy 2.x	Database operations
Driver	Psycopg 3	PostgreSQL connectivity
Migration	Alembic	Migration validation
Mocking	unittest.mock / pytest-mock	Dependency and provider mocking
Containerization	Docker	Isolated execution
Orchestration	Docker Compose	Test environment setup
CI/CD	Jenkins	Automated pipeline execution
Performance Testing	Locust (proposed; confirm before adoption)	Load and concurrency testing
Version Control	Git and GitHub	Test source management
Performance-tool decision: Locust is proposed because it supports Python-based workload definitions. Its adoption should be confirmed before performance implementation. The performance tool is not treated as an already-approved architecture decision.

4. Test Automation Strategy
The project will follow a layered automation strategy.

Automated tests should be written alongside application development rather than postponed until the end of the project.

4.1 Unit Test Automation
Unit tests validate individual functions, classes and service methods independently.

Test coverage should include:

Business logic.
Data validation.
Pricing calculations.
Discount calculations.
GST calculations.
Shipping calculations.
Inventory calculations.
Order status rules.
Payment business rules.
Error handling.
Utility functions.
Examples:

Validate an email address.
Calculate cart subtotal.
Calculate a coupon discount.
Validate available stock.
Calculate GST.
Validate payment attempt limits.
Validate refund amount limits.
Unit tests should avoid unnecessary database and external provider dependencies.

4.2 API Test Automation
API tests validate REST endpoints and their expected behaviour.

Test coverage should include:

HTTP methods.
Request payloads.
Response schemas.
HTTP status codes.
Authentication.
Authorization.
Ownership validation.
Request validation.
Error responses.
Pagination.
Filtering.
Sorting.
Idempotency.
Example API tests:

Customer registration.
Customer login.
Product listing.
Product details.
Add cart item.
Checkout.
Payment initiation.
Payment verification.
Order retrieval.
Return request.
API tests must follow the approved API documentation set.

4.3 Integration Test Automation
Integration tests validate interactions between application components.

Test coverage should include:

Each of the 13 FastAPI business services and its own PostgreSQL database.
API Gateway routing and authentication propagation.
Django Admin Portal communication through the API Gateway or approved protected APIs.
SQLAlchemy and Psycopg 3.
Repository and service layers.
Service-to-service HTTP communication.
API Gateway routing.
Database transactions.
Payment provider integration.
Notification integration.
Integration tests should use isolated infrastructure and controlled test data.

4.4 End-to-End Test Automation
End-to-end automation validates complete business workflows.

Examples:

Customer registration to authentication.
Product browsing to cart.
Cart to checkout.
Checkout to payment.
Payment capture verification to order confirmation.
Order cancellation.
Return and refund processing.
Only workflows that are implemented and supported by the approved requirements should be included in the executable end-to-end suite.

4.5 Regression Test Automation
Regression tests validate that existing features continue to work after changes.

Regression suites should cover:

Authentication.
Product management.
Inventory.
Cart.
Orders.
Payments.
Coupons.
Returns.
Refunds.
Admin operations.
Critical business workflows should be included in the regression suite.

5. Proposed Test Automation Folder Structure
The following is a proposed test organization for the GitHub monorepo.

It must be reconciled with the user's existing repository structure before implementation.

tests/
│
├── conftest.py
├── pytest.ini
│
├── unit/
│   ├── authentication/
│   ├── user/
│   ├── catalog/
│   ├── inventory/
│   ├── cart/
│   ├── wishlist/
│   ├── order/
│   ├── payment/
│   ├── pricing/
│   ├── promotion/
│   ├── review/
│   ├── return/
│   └── notification/
│
├── api/
│   ├── authentication/
│   ├── user/
│   ├── products/
│   ├── categories/
│   ├── inventory/
│   ├── cart/
│   ├── wishlist/
│   ├── orders/
│   ├── payments/
│   ├── coupons/
│   ├── reviews/
│   └── admin/
│
├── integration/
│   ├── database/
│   ├── service_communication/
│   ├── order_workflows/
│   ├── payment_workflows/
│   ├── inventory_workflows/
│   └── notification_workflows/
│
├── e2e/
│   ├── customer_registration/
│   ├── shopping_workflow/
│   ├── checkout_workflow/
│   ├── payment_workflow/
│   └── return_refund_workflow/
│
├── performance/
│   ├── locustfile.py
│   ├── scenarios/
│   └── data/
│
├── security/
│   ├── authentication/
│   ├── authorization/
│   ├── input_validation/
│   └── payment_webhooks/
│
├── fixtures/
│   ├── customers.py
│   ├── products.py
│   ├── orders.py
│   ├── payments.py
│   └── database.py
│
└── reports/
The repository is a monorepo, but each business service is independently deployable and owns its own test suite and database. Keep service-specific tests close to their service where practical, with shared cross-service integration and end-to-end tests in the root test area. The 13 business services are Authentication, User, Catalog, Inventory, Cart, Wishlist, Pricing, Promotion, Order, Payment, Return, Review and Notification. Category Management is tested within Catalog Service; it is not a separate service. API Gateway and Django Admin Portal receive separate component and integration coverage; neither is a business microservice.

6. Pytest Configuration
Pytest will be the primary test execution framework.

A root-level configuration file can define:

Test file naming.
Test function naming.
Test discovery paths.
Test markers.
Command-line options.
Report configuration.
6.1 Example pytest.ini
[pytest]

testpaths = tests

python_files = test_*.py
python_classes = Test*
python_functions = test_*

addopts = -ra

markers =
    unit: Unit tests
    api: API tests
    integration: Integration tests
    e2e: End-to-end tests
    security: Security tests
    payment: Payment tests
    performance: Performance tests
    slow: Long-running tests
Markers allow test suites to be selected independently.

The actual marker configuration must match the implemented test suite.

6.2 Example Test Execution Commands
Execute all discovered tests:

pytest
Execute unit tests:

pytest tests/unit -v
Execute API tests:

pytest tests/api -v
Execute integration tests:

pytest tests/integration -v
Execute payment tests:

pytest -m payment -v
Execute security tests:

pytest -m security -v
Execute tests excluding slow tests:

pytest -m "not slow"
7. Pytest Fixtures
Fixtures provide reusable test setup and cleanup.

They help maintain consistent test environments.

7.1 Common Fixtures
The project may use fixtures for:

Test database connections.
Database sessions.
FastAPI test clients.
Authenticated customer.
Administrator user.
Customer access token.
Product records.
Inventory records.
Cart records.
Order records.
Payment records.
Mock external provider responses.
7.2 Fixture Scope
Pytest supports different fixture scopes.

Scope	Lifetime	Typical Use
Function	One test	Isolated test data
Class	One test class	Shared class setup
Module	One test module	Module-level setup
Session	Entire test session	Expensive reusable setup
Function-scoped fixtures should be preferred when test isolation is important.

Broader scopes should be used only when shared state is safe and controlled.

7.3 Fixture Example
import pytest


@pytest.fixture
def customer_payload():
    return {
        "email": "customer@example.com",
        "password": "TestPassword123!",
        "full_name": "Test Customer",
    }
This is synthetic test data and must not be used as a real customer account.

8. API Test Automation
FastAPI endpoints can be tested using FastAPI's TestClient or HTTPX.

8.1 Example API Test
def test_health_endpoint(client):
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json()["status"] == "healthy"
The client fixture must be provided by the project's test configuration.

8.2 API Test Coverage
Each endpoint should have relevant tests for:

Valid request.
Missing required field.
Invalid field format.
Invalid resource identifier.
Unauthenticated request.
Unauthorized role.
Ownership violation.
Business rule violation.
Successful response schema.
Error response schema.
Not every endpoint requires every scenario. The applicable scenarios must be selected according to its requirements and security exposure.

9. Database Test Automation
Database tests will validate the behaviour of PostgreSQL, SQLAlchemy and Psycopg 3.

9.1 Database Test Coverage
Database connection.
SQLAlchemy model validation.
Repository operations.
Insert operations.
Update operations.
Delete operations.
Relationship loading.
Primary key constraints.
Foreign key constraints.
Unique constraints.
Check constraints.
Index behaviour.
Transaction commits.
Transaction rollbacks.
Concurrent database updates.
9.2 Test Database Isolation
Tests must not run against a development database containing important user-created data.

Use a dedicated test database or isolated test database instance.

Each test must leave the database in a known state.

Possible strategies include:

Transaction rollback after each test.
Truncating approved test tables.
Creating disposable test databases.
Using isolated Docker PostgreSQL instances.
The selected strategy must account for tests that create multiple sessions or exercise real transaction boundaries.

9.3 Database Migration Testing
Alembic migrations must be validated against isolated test databases.

Testing should cover:

Migration history.
Upgrade to latest revision.
Expected schema changes.
Data migration behaviour, where applicable.
Supported downgrade behaviour.
Application compatibility after migration.
Migrations must never be tested against production databases as part of ordinary CI.

10. Test Data and Factory Strategy
Automated tests must use repeatable and isolated test data.

10.1 Test Data Categories
Customers.
Administrators.
Products.
Categories.
Inventory.
Cart items.
Coupons.
Orders.
Payments.
Refunds.
Returns.
Reviews.
10.2 Data Management Rules
Use synthetic test data.
Avoid real personal information.
Avoid real payment information.
Use controlled identifiers where possible.
Ensure tests can run independently.
Avoid dependence on execution order.
Clean up test data safely.
Preserve failed test evidence where required.
Separate functional test data from performance test data.
Record performance dataset size and generation method.
Factory functions or factory libraries may be introduced if repeated object creation becomes difficult to maintain.

11. Mocking External Services
External services should be controlled during automated testing.

Mocking avoids unnecessary network dependencies and helps make tests repeatable.

11.1 External Integrations
Potential integrations include:

Razorpay.
Email provider.
Shipping provider or simulator.
External file storage, if introduced.
11.2 Mocking Strategy
Mock external calls when testing internal business logic.

Use provider test environments when validating actual integration behaviour.

The two approaches serve different purposes and should not be confused.

11.3 Payment Mocking
Payment mocks should simulate:

Payment initiation success.
Payment initiation failure.
Payment timeout.
Captured payment.
Failed payment.
Duplicate provider event.
Invalid webhook signature.
Late successful payment.
Refund success.
Refund failure.
Uncertain provider response.
Mocks must follow the approved payment status model and business rules.

12. Razorpay Test Mode Automation
Payment automation must follow EPIC-09 and approved Payment Business Rules PBR-01 through PBR-20.

12.1 Payment Test Strategy
Use two levels of testing:

Level 1 – Mock-Based Tests

Validate Payment Service business logic without depending on a live provider connection.

Level 2 – Razorpay Test Mode Integration Tests

Validate the real provider test integration using configured Test Mode credentials and supported test payment instruments.

12.2 Payment Automation Scenarios
Payment initiation.
Amount validation.
Currency validation.
Payment attempt limit.
15-minute completion window.
Captured payment verification.
Failed payment.
Unknown payment outcome.
Webhook signature validation.
Duplicate webhook.
Out-of-order webhook.
Late successful payment.
Duplicate successful capture.
Refund initiation.
Refund status verification.
Reconciliation.
12.3 Payment Security
Do not store card numbers.
Do not store CVV.
Do not store PIN.
Do not store OTP.
Never use real customer cards in automated tests.
Never commit provider secrets.
Use Jenkins Credentials for CI integration.
Keep Test Mode and production credentials separate.
Tests must confirm that order confirmation requires verified captured payment, not merely a payment initiation or checkout response.

13. Django Admin Testing
The Django Admin Portal must have its own automated testing coverage.

Tests should validate:

Admin login.
Admin permissions.
Restricted page access.
Administrative actions.
Form validation.
API communication with backend services.
Error handling when backend services are unavailable.
Sensitive information visibility.
Session and authentication behaviour.
The Admin Portal must access business data through the API Gateway or approved protected APIs. It must never connect directly to any of the 13 service-owned databases.

Tests must not introduce direct access to service-owned databases. Verify role-based access for administrator functions and ensure reporting/dashboard views aggregate data through approved APIs rather than a shared reporting database.

14. Docker-Based Test Execution
Docker will provide a controlled test execution environment.

14.1 Docker Test Strategy
The test environment may include:

Test runner container.
API service containers.
PostgreSQL test containers.
Required supporting service containers.
Mock integration services where needed.
14.2 Docker Testing Scenarios
Build test images.
Validate container startup.
Verify environment configuration.
Verify database connectivity.
Execute tests against containerized services.
Validate health checks.
Verify network communication.
Verify persistent storage where applicable.
Verify container restart behaviour.
14.3 Test Environment Isolation
Test containers must use separate configuration and data from normal local development containers.

Destructive test cleanup must not remove important development database volumes.

15. Jenkins Test Automation Integration
Jenkins will execute automated tests as part of the approved CI pipeline.

15.1 Test Execution Stages
The test stages will include:

Source checkout.
Environment validation.
Dependency installation.
Code quality checks.
Unit tests.
Integration tests.
API tests.
Database migration validation.
Docker image build validation.
Test report publication.
The detailed pipeline structure is defined in the approved Jenkins Pipeline documentation.

15.2 Example Jenkins Test Commands
pytest tests/unit -v
pytest tests/integration -v
pytest tests/api -v
Generate a JUnit XML report:

pytest tests -v --junitxml=reports/pytest-results.xml
Generate a coverage report:

pytest --cov --cov-report=term-missing
The exact coverage configuration must be finalized against the implemented package structure. Report coverage per service as well as an overall summary; do not hide an untested service behind an aggregate percentage.

15.3 Pipeline Failure Rules
The pipeline must fail when mandatory tests fail.

It must not:

Ignore critical test failures.
Convert failed tests into successful results without justification.
Use production credentials for test execution.
Execute destructive tests against live databases.
Publish secrets in reports or logs.
16. Code Coverage Strategy
Code coverage measures which portions of application code are executed by automated tests.

16.1 Coverage Metrics
Metric	Meaning
Statement Coverage	Percentage of executable statements executed
Branch Coverage	Percentage of decision branches executed
Function Coverage	Percentage of functions executed
Line Coverage	Percentage of source lines executed
16.2 Coverage Tool
The project will use pytest-cov.

Example:

pytest --cov=services --cov-report=term-missing
The coverage target must be agreed after the service structure and test scope are finalized.

High code coverage does not automatically prove that business requirements or edge cases are tested.

Coverage should be evaluated alongside requirement traceability and meaningful assertions.

17. Performance Testing Strategy
Performance testing measures application responsiveness, throughput and resource usage under defined workloads.

The project will evaluate:

API response time.
Database query performance.
Service-to-service latency.
Concurrent request handling.
Resource utilization.
Error rates.
Checkout processing time.
Locust remains a proposed performance tool and must be confirmed before implementation. Performance tests are initially for controlled local-development measurement, not production capacity certification.

18. Performance Testing Types
18.1 Baseline Testing
Purpose:

Establish normal application performance under a small, controlled workload.

Measurements:

Response time.
Throughput.
Error rate.
CPU usage.
Memory usage.
Database connection usage.
18.2 Load Testing
Purpose:

Validate application behaviour under the expected workload.

Initial SRS workload objective:

Up to 500 virtual users.
20,000 products.
50,000 customers.
150,000 orders.
The workload mix must represent realistic application behaviour, including product browsing, authentication, cart operations and checkout.

18.3 Stress Testing
Purpose:

Determine how the application behaves beyond its expected workload.

Testing should identify:

Response time degradation.
Error-rate increase.
Resource exhaustion.
Database connection saturation.
Service failures.
Recovery behaviour.
18.4 Spike Testing
Purpose:

Evaluate application behaviour when traffic increases suddenly.

Examples:

Sudden increase in product requests.
Sudden increase in customer logins.
Sudden checkout traffic.
Multiple payment status requests.
18.5 Endurance Testing
Purpose:

Evaluate application stability over an extended period.

The test should monitor:

Memory growth.
Database connection leaks.
Container restarts.
Increasing response times.
Resource exhaustion.
The duration and workload must be defined before execution.

18.6 Concurrency Testing
Purpose:

Validate correctness when multiple requests operate on shared resources.

Important scenarios:

Last-item inventory reservation.
Concurrent cart updates.
Coupon usage limits.
Duplicate order submission.
Duplicate payment verification.
Duplicate webhook delivery.
Concurrent refund requests.
Concurrency testing must validate data correctness, not only response time.

19. Performance Testing Tool – Locust
Locust is proposed as the Python-based performance testing tool.

It supports defining virtual users and simulating user workflows through Python code.

19.1 Proposed Performance Test Structure
tests/
└── performance/
    ├── locustfile.py
    │
    ├── scenarios/
    │   ├── authentication.py
    │   ├── product_browsing.py
    │   ├── cart_operations.py
    │   ├── checkout.py
    │   └── order_history.py
    │
    └── data/
        ├── customers.csv
        └── products.csv
This structure is proposed and must be adapted to the final repository.

19.2 Example Locust Script
The following example illustrates product-list traffic only. It is not a complete e-commerce workload.

from locust import HttpUser, task, between


class ProductBrowsingUser(HttpUser):

    wait_time = between(1, 3)

    @task
    def browse_products(self):
        self.client.get(
            "/api/v1/products",
            name="/api/v1/products"
        )
The target host, authentication setup, request parameters and API contract must be configured for the actual environment.

19.3 Performance Execution
An illustrative command:

locust -f tests/performance/locustfile.py
The Locust interface can be used to configure:

Number of virtual users.
User spawn rate.
Target host.
Test duration.
For reproducible testing, the final test configuration must record these values.

20. Performance Metrics
The following metrics must be collected.

20.1 Response Time
Average response time.
Median response time.
p90 response time.
p95 response time.
p99 response time.
Maximum response time.
20.2 Throughput
Requests per second.
Successful requests.
Failed requests.
Total requests.
Transactions per second, where applicable.
20.3 Resource Utilization
CPU utilization.
Memory utilization.
Container resource usage.
Database connection usage.
Database query duration.
Disk usage.
20.4 Error Metrics
HTTP 4xx responses.
HTTP 5xx responses.
Timeout count.
Failed transactions.
Database errors.
Service communication errors.
21. SRS Performance Targets
The following values are approved SRS objectives and must be treated as test targets.

Metric	Target
Normal API Response Time	p95 below 500 ms
Critical Checkout API	Below 1 second, excluding external payment processing
Product Dataset	20,000 records (SRS objective)
Customer Dataset	50,000 records (SRS objective)
Order Dataset	150,000 records (SRS objective)
Virtual Users	Up to 500 (SRS workload objective; validate progressively in local environment)
Concurrent Virtual Users	500
Availability Objective	99.5% monthly
21.1 Performance Measurement Conditions
Performance results must record:

Hardware specifications.
Operating system.
Docker resource allocation.
Service count.
Database configuration.
Dataset size.
Number of virtual users.
User spawn rate.
Test duration.
Workload distribution.
Warm-up period.
External provider involvement.
Test date and application version.
The p95 and checkout response-time targets must be measured using clearly defined endpoints and workload conditions.

External payment provider latency must be reported separately from application processing time.

The 99.5% monthly availability objective cannot be proven by a short local load test. It requires an agreed measurement period and availability calculation.

22. Database Performance Testing
Database performance testing will evaluate PostgreSQL query efficiency and database resource usage.

22.1 Database Test Areas
Frequently executed SELECT queries.
JOIN operations.
Filtering.
Sorting.
Pagination.
Index effectiveness.
Transaction duration.
Connection pooling.
Concurrent reads.
Concurrent writes.
Lock contention.
Slow query identification.
22.2 Database Performance Validation
Use PostgreSQL execution-plan tools where appropriate.

Example:

EXPLAIN ANALYZE
SELECT *
FROM products
WHERE category_id = 10;
This is an illustrative query. The actual table and column names must match the approved database schema.

Performance tuning should be based on measured query plans and actual workload behaviour rather than adding indexes without evidence.

23. Microservice Performance Testing
The architecture uses synchronous HTTP communication between services. No message broker is part of the initial implementation. Notification events use the approved transactional outbox and worker-to-Notification-Service API flow.

Testing must evaluate:

Gateway request-routing latency.
Service-to-service request latency.
Database connection delays.
Downstream service timeouts.
Error propagation.
Retry behaviour where implemented.
Behaviour when a dependency becomes unavailable.
23.1 Important Reliability Conditions
Service requests must use configured timeouts.
Retry behaviour must be controlled.
Non-idempotent operations must not be blindly retried.
Duplicate requests must follow idempotency rules.
Downstream failures must be handled explicitly.
Uncertain payment outcomes must be reconciled before retry decisions.
Gateway errors must not expose sensitive internal details.
Because the initial architecture does not include a message broker, performance and reliability tests must consider synchronous service dependencies, configured timeouts, bounded retries, correlation IDs and idempotency. Notification tests must verify that an outbox record is committed with the originating business transaction and that the relay can safely retry delivery to Notification Service without duplicate notification effects.

23A. Microservice Boundary and Database Ownership Automation
Automated architecture tests must validate the approved 13-service design:

Authentication Service
User Service
Catalog Service (includes Category Management)
Inventory Service
Cart Service
Wishlist Service
Pricing Service
Promotion Service
Order Service
Payment Service
Return Service
Review Service
Notification Service
The API Gateway and Django Admin Portal are supporting components, not additional business microservices. EPIC-12 administrative dashboard/reporting tests must validate protected API aggregation; do not create or assume a separate Reporting Service.

For each service, verify:

It connects only with its own database/schema and service-specific credentials.
Its migrations run against its own database.
It does not query another service's tables or use cross-database foreign keys.
Cross-service identifiers are treated as references and validated through the owning service's API.
HTTP client calls use configured timeouts and propagate correlation IDs.
Retries are bounded and only used where safe; non-idempotent operations require idempotency protection.
API Gateway routing and internal service authentication are enforced.
Django Admin uses protected APIs and has no direct business-database connection.
The initial design has no mandatory message broker. Test the Notification transactional outbox: the originating service commits its business change and outbox event atomically; a worker delivers the event to Notification Service; retrying delivery must not create duplicate side effects.

24. Checkout Performance Testing
Checkout is a critical business workflow.

It involves multiple operations and service interactions.

The performance test should measure:

Cart retrieval.
Product and inventory validation.
Pricing calculation.
Tax calculation.
Shipping calculation.
Coupon validation.
Order creation.
Payment initiation.
The checkout API target is below one second, excluding external payment processing, as specified in the SRS.

The measurement boundary must be documented clearly. Provider checkout and payment confirmation latency must not be included in an application-only checkout metric unless the metric is explicitly defined to include them.

Performance testing must not bypass business validation or database transaction requirements to achieve an artificial response time.

25. Test Automation and Performance Reporting
Every automated and performance test run must produce a useful report.

25.1 Automation Report
The report should include:

Test suite name.
Test execution date.
Application version or source commit.
Total tests.
Passed tests.
Failed tests.
Skipped tests.
Execution duration.
Defect references.
Coverage information.
25.2 Performance Report
The report should include:

Test objective.
Test environment.
Dataset size.
Number of virtual users.
Spawn rate.
Test duration.
Request count.
Throughput.
Average response time.
p95 response time.
p99 response time.
Error rate.
CPU and memory usage.
Database metrics.
Bottlenecks.
Comparison against SRS targets.
Observations and recommendations.
25.3 Reporting Rules
Record actual measurements.
Do not report targets as achieved results.
Record failed and incomplete test runs.
Explain abnormal test conditions.
Separate application latency from provider latency.
Preserve useful test evidence.
Link reports to the source commit and application version.
26. Automation and Performance Risks
Risk	Impact	Mitigation
Unstable test data	Inconsistent test results	Use isolated and repeatable fixtures
Tests depend on execution order	Unreliable CI runs	Design independent tests
External provider instability	Flaky tests	Use mocks and controlled provider test environments
Shared test database state	Cross-test interference and boundary violations	Use service-specific test databases/credentials and isolated fixtures
Inadequate hardware	Misleading performance results	Record and control resource allocation
Excessive virtual users	Local machine exhaustion	Increase workload gradually
Incorrect workload design	Unrealistic performance results	Model realistic user behaviour
Uncontrolled retries	Duplicate operations	Apply idempotency and explicit retry policies
Poor test coverage	Missed defects	Map tests to approved user stories
Long-running CI pipeline	Delayed feedback	Separate test suites by execution purpose
27. Acceptance Criteria
Test automation and performance testing will be considered ready for local project validation when:

Pytest is configured.
Test discovery works.
Unit tests execute successfully.
API tests execute successfully.
Integration tests execute successfully.
Database tests use isolated test data.
Payment tests use mocks or Razorpay Test Mode.
Django Admin tests cover the implemented administrative workflows.
Automated reports are generated.
Code coverage reports can be generated.
Jenkins executes the configured automated test suites.
Docker-based test execution works for the required services.
Performance workload scenarios are defined.
Performance test configuration records the test conditions.
Database performance checks can be executed.
Concurrency scenarios validate data consistency.
Results are compared with the approved SRS targets.
Actual performance results are recorded without unsupported claims.
Outstanding test limitations are documented.
Critical automated regression scenarios are available for demonstration readiness.
28. Related Project Documents
This document must be read together with:

Software Requirements Specification.
Functional Requirements Document.
Non-Functional Requirements Document.
Use Case Specification Document.
Approved Epic and User Story Catalogue.
Requirements Traceability Matrix.
Testing Strategy and Test Plan.
Test Cases and Test Scenarios.
API Standards.
Authentication API Documentation.
Product API Documentation.
Cart API Documentation.
Order API Documentation.
Payment API Documentation.
Database Architecture Overview.
Database Schema Design.
Database Constraints.
Security Architecture.
Deployment Guide.
Docker Setup Documentation.
Jenkins Pipeline Documentation.
29. Document Approval
Field	Value
Document ID	EC-TAP-001
Version	1.1
Status	Updated – Project Review
Project	E-Commerce Backend API
Test Framework	Pytest
Performance Tool	Locust – Proposed
Review Required	Yes
Approval Required	Yes
Automation Implementation	Not Started
Performance Execution	Not Started
Production Testing	Deferred
End of Document




