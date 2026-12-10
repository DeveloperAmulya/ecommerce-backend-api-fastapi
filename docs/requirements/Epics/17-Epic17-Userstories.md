




































































































EPIC-17: Quality Assurance and Performance
Document ID: EC-QA-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Quality engineering across all services.

Testing must validate each microservice independently and verify inter-service contracts through controlled API/contract/integration tests. Unit tests must not depend on other services; integration tests use isolated PostgreSQL databases or schemas with service ownership respected. Payment tests use Razorpay Test Mode or mocks only; never use production payment credentials or real customer card data.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Ensure the application is correct, secure, maintainable and capable of meeting agreed performance targets.

Primary Actors: QA Engineer, Developer, System.

Epic Description:

This Epic establishes automated testing and code-quality validation across the E-Commerce Backend API.

The testing strategy covers individual business rules, API behavior, database persistence, authentication and authorization, transaction handling, concurrent inventory operations, payment integrations, regression scenarios and application performance.

Automated checks must be repeatable and integrated into the CI/CD pipeline.

2. Quality Engineering Principles
Principle ID	Principle
QA-PR-001	Critical business rules must have automated tests.
QA-PR-002	Tests must be repeatable and independent wherever practical.
QA-PR-003	Unit tests must not depend on external services.
QA-PR-004	Database integration tests must use PostgreSQL-compatible behavior.
QA-PR-005	Authentication and authorization must be tested independently.
QA-PR-006	Financial and inventory operations require strong correctness validation.
QA-PR-007	Payment tests must cover duplicate and invalid events.
QA-PR-008	Regression tests must protect previously verified functionality.
QA-PR-009	Performance targets must be defined before performance acceptance.
QA-PR-010	Static checks and code-quality checks must run consistently.
QA-PR-011	Tests must not use real customer credentials or production payment data.
QA-PR-012	CI failures must be visible and must not be silently ignored.
3. Detailed User Stories
US-QA-001: Unit Tests
User Story:

As a developer, I want unit tests so that individual business rules can be verified.

Definition of Ready (DoR):

Business rules are documented.
Service and utility responsibilities are defined.
Expected inputs and outputs are identified.
Error and boundary conditions are identified.
External dependencies that need mocking are known.
Definition of Done (DoD):

Unit tests are written for critical business logic.
Tests isolate the component being tested.
Success and failure scenarios are covered.
Boundary cases are covered.
Tests execute automatically using Pytest.
Coverage results are generated.
Tests pass consistently.
Acceptance Criteria:

Critical service logic has automated tests.
Each tested function has relevant positive scenarios.
Invalid input and business-rule violations are tested.
Boundary conditions are tested.
External services are mocked or replaced with controlled test doubles.
Tests do not require a live payment, email or shipping provider.
Test data is isolated between test cases.
Assertions verify business outcomes rather than only checking that functions execute.
Test failures clearly identify the affected behavior.
Critical service tests run as part of CI.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
module_name	String	Module under test
function_name	String	Function or service method
test_scenario	String	Scenario description
input_data	Object	Test input
expected_result	Object	Expected output
actual_result	Object	Actual output
test_status	Enum	PASSED / FAILED / SKIPPED
execution_time_ms	Decimal	Test execution time
Suggested Test Structure:

tests/
└── unit/
    ├── test_auth_service.py
    ├── test_user_service.py
    ├── test_product_service.py
    ├── test_inventory_service.py
    ├── test_cart_service.py
    ├── test_order_service.py
    ├── test_payment_service.py
    ├── test_coupon_service.py
    └── test_pricing_service.py
Dependencies: EPIC-16 and the corresponding business-feature stories.

US-QA-002: API Tests
User Story:

As a QA engineer, I want API tests so that endpoint behavior can be validated.

Definition of Ready (DoR):

API endpoints are implemented or contractually defined.
Request and response schemas are documented.
HTTP status-code expectations are agreed.
Authentication requirements are documented.
Positive and negative API scenarios are identified.
Definition of Done (DoD):

API tests are implemented using Pytest and HTTPX or FastAPI TestClient.
Success responses are validated.
Error responses are validated.
Authentication and request validation behavior are tested.
Response schemas are verified.
Tests run automatically in CI.
Acceptance Criteria:

Successful API requests return the expected status codes.
Response bodies match the documented schemas.
Invalid request data returns appropriate validation errors.
Missing required fields are tested.
Invalid resource identifiers are tested.
Unauthorized requests return appropriate responses.
Forbidden requests are tested.
Not-found and conflict scenarios are tested where applicable.
Pagination and filtering behavior are tested for relevant endpoints.
API tests use controlled test data.
Tests do not depend on production services.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
endpoint	String	API endpoint
http_method	String	GET / POST / PATCH / DELETE
request_payload	JSON	Request body
request_headers	JSON	Request headers
expected_status_code	Integer	Expected HTTP status
expected_response	JSON	Expected response structure
actual_status_code	Integer	Actual HTTP status
test_status	Enum	Test outcome
Suggested Test Structure:

tests/
└── api/
    ├── test_auth_api.py
    ├── test_users_api.py
    ├── test_products_api.py
    ├── test_inventory_api.py
    ├── test_cart_api.py
    ├── test_orders_api.py
    └── test_payments_api.py
Dependencies: EPIC-16 and the relevant API implementation stories.

US-QA-003: Database Integration Tests
User Story:

As a developer, I want database integration tests so that persistence behavior is verified.

Definition of Ready (DoR):

SQLAlchemy models are established.
PostgreSQL test database is available.
Alembic migrations can create the test schema.
Relationships and constraints are documented.
Test cleanup strategy is defined.
Definition of Done (DoD):

Database integration tests use PostgreSQL.
Persistence operations are tested.
Constraints and relationships are tested.
Transaction behavior is verified where applicable.
Tests clean up their data.
Database tests run automatically in CI.
Acceptance Criteria:

ORM entities can be inserted and retrieved successfully.
Updates persist correctly.
Delete and soft-delete behavior is verified where applicable.
Foreign-key constraints are tested.
Unique constraints are tested.
Check constraints are tested.
Relationship behavior is verified.
Database defaults are verified.
Migration-created schema is used for integration tests.
Test execution does not alter development or production data.
Tests validate actual PostgreSQL behavior rather than relying exclusively on SQLite substitutes.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
table_name	String	Database table
operation	String	INSERT / SELECT / UPDATE / DELETE
constraint_name	String	Constraint being validated
entity_id	UUID	Test entity reference
expected_behavior	String	Expected database behavior
actual_behavior	String	Observed behavior
test_status	Enum	Test outcome
Suggested Test Structure:

tests/
└── integration/
    └── database/
        ├── test_user_repository.py
        ├── test_product_repository.py
        ├── test_inventory_repository.py
        ├── test_order_repository.py
        └── test_payment_repository.py
Dependencies: US-FOUND-003, US-FOUND-004, US-FOUND-005, US-FOUND-006.

US-QA-004: Authentication Tests
User Story:

As a QA engineer, I want authentication tests so that security behavior is validated.

Definition of Ready (DoR):

JWT authentication implementation is defined.
Access and refresh token policies are documented.
Role and permission matrix is established.
Resource ownership rules are documented.
Authentication error responses are agreed.
Definition of Done (DoD):

JWT scenarios are tested.
Role-based authorization is tested.
Resource ownership is tested.
Token expiration and invalidation behavior is verified.
Security-related negative scenarios are covered.
Tests pass as part of CI.
Acceptance Criteria:

Valid access tokens are accepted.
Invalid tokens are rejected.
Expired tokens are rejected.
Missing tokens are rejected for protected endpoints.
Refresh-token behavior is tested.
Revoked or invalidated refresh tokens cannot be reused.
Customer access to admin-only operations is denied.
Unauthorized role access is denied.
Customers cannot access another customer's private resources.
Resource ownership is verified by backend authorization.
Authentication and authorization failures use the approved error responses.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
user_id	UUID	Test user
role	String	User role
access_token	String/Secret	Test access token
refresh_token	String/Secret	Test refresh token
token_expiry	DateTime	Token expiration
resource_owner_id	UUID	Actual resource owner
request_user_id	UUID	Requesting user
expected_access	Boolean	Expected authorization
actual_access	Boolean	Actual authorization
test_status	Enum	Test outcome
Tokens must be synthetic test credentials and must not be written into logs or test reports.

Suggested Test Structure:

tests/
└── security/
    ├── test_jwt_authentication.py
    ├── test_token_expiration.py
    ├── test_refresh_tokens.py
    ├── test_rbac.py
    └── test_resource_ownership.py
Dependencies: EPIC-01, EPIC-02, EPIC-12, EPIC-16.

US-QA-005: Transaction Tests
User Story:

As a developer, I want transaction tests so that failed operations roll back correctly.

Definition of Ready (DoR):

Transaction boundaries are documented.
SQLAlchemy session behavior is defined.
Database operations involved in each transaction are identified.
Failure scenarios are documented.
Expected commit and rollback behavior is agreed.
Definition of Done (DoD):

Commit behavior is tested.
Rollback behavior is tested.
Partial-write prevention is verified.
Integrity errors are handled.
Transaction tests use PostgreSQL.
Tests validate that failed operations leave no unintended partial state.
Acceptance Criteria:

Successful transactions commit expected changes.
Failed transactions roll back their uncommitted changes.
Multi-table operations are tested.
Constraint violations trigger appropriate rollback behavior.
Exceptions do not leave sessions in an unusable state.
Retryable transaction failures are handled according to policy.
Transaction boundaries do not include unnecessary external network calls.
Database state is verified after commit and rollback.
Tests cover relevant checkout, order and inventory operations.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
transaction_id	UUID	Test transaction reference
operation_name	String	Business operation
transaction_status	Enum	COMMITTED / ROLLED_BACK
failure_type	String	Failure category
affected_records	JSON	Records changed
expected_state	JSON	Expected database state
actual_state	JSON	Actual database state
test_status	Enum	Test outcome
Suggested Test Scenarios:

Order creation failure after order-item insertion.
Inventory reservation failure.
Duplicate unique-key insertion.
Multi-table write followed by an exception.
Rollback after a database integrity violation.
Dependencies: EPIC-05, EPIC-08, EPIC-09, EPIC-13, EPIC-14, EPIC-16.

US-QA-006: Concurrency Tests
User Story:

As a QA engineer, I want concurrency tests so that inventory overselling is prevented.

Definition of Ready (DoR):

Inventory model is implemented.
Available and reserved stock calculations are defined.
Concurrency-control strategy is selected.
Transaction isolation and locking behavior are documented.
Concurrent test scenarios are specified.
Definition of Done (DoD):

Concurrent inventory operations are tested.
Overselling scenarios are simulated.
Database locking behavior is verified.
Reservation and release operations are tested concurrently.
Final stock consistency is verified.
Concurrency tests execute against PostgreSQL.
Acceptance Criteria:

Multiple customers can attempt to purchase the same inventory concurrently.
Successful reservations cannot exceed available stock.
Inventory cannot become negative.
Reserved stock cannot exceed total stock.
Concurrent updates preserve inventory consistency.
Failed reservations return appropriate business errors.
Duplicate reservation requests are handled idempotently.
Concurrent reservation release is handled safely.
Final inventory values match the successful operations.
Tests verify behavior under the chosen PostgreSQL locking or atomic-update strategy.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
variant_id	UUID	Sellable variant
initial_stock	Integer	Initial total stock
reserved_stock	Integer	Initial reserved quantity
requested_quantity	Integer	Requested quantity
concurrent_requests	Integer	Concurrent request count
successful_reservations	Integer	Successful operations
failed_reservations	Integer	Rejected operations
final_available_stock	Integer	Final available stock
final_reserved_stock	Integer	Final reserved stock
overselling_detected	Boolean	Overselling indicator
test_status	Enum	Test outcome
Suggested Test Scenarios:

20 customers attempt to reserve 10 available units.
Multiple requests reserve the final available unit.
Two requests attempt to reserve more stock than remains.
Reservation expiry and release execute concurrently.
Duplicate requests use the same idempotency key.
Dependencies: EPIC-05, EPIC-08, EPIC-16.

US-QA-007: Payment Tests
User Story:

As a QA engineer, I want payment tests so that payment success, failure and webhook processing are verified.

Definition of Ready (DoR):

Payment lifecycle is documented.
Payment provider sandbox or mock integration is available.
Webhook verification requirements are defined.
Payment idempotency rules are documented.
Order and payment state transitions are established.
Definition of Done (DoD):

Payment success and failure scenarios are tested.
Webhook verification is tested.
Duplicate events are tested.
Invalid signatures are rejected.
Payment idempotency is verified.
Unknown payment outcomes are handled safely.
Tests execute without real financial transactions.
Acceptance Criteria:

Verified successful payments are processed correctly.
Verified failed payments are handled correctly.
Pending or unknown payment outcomes are not incorrectly treated as success.
Invalid webhook signatures are rejected.
Duplicate webhook event IDs are handled idempotently.
Repeated payment requests with the same idempotency key do not create unintended duplicate transactions.
Reuse of an idempotency key with a different request payload is rejected.
Payment amount and currency are verified against the authoritative order amount.
Invalid provider transaction references are rejected.
Payment processing failures do not produce inconsistent order or inventory states.
Refund-related payment scenarios are tested where applicable.
Provider timeout scenarios are handled without assuming that payment failed.
Required Fields / Test Metadata:

Field	Type	Purpose
test_id	String	Test identifier
payment_id	UUID	Payment record
order_id	UUID	Associated order
provider_event_id	String	Webhook event reference
provider_transaction_id	String	Provider transaction reference
payment_status	Enum	Payment state
amount	Decimal	Payment amount
currency	String	Currency
idempotency_key	String	Duplicate prevention key
webhook_signature_valid	Boolean	Signature validation result
expected_result	String	Expected processing outcome
actual_result	String	Actual processing outcome
test_status	Enum	Test outcome
Suggested Test Scenarios:

Verified successful payment.
Verified failed payment.
Duplicate successful webhook.
Invalid webhook signature.
Payment provider timeout.
Same idempotency key with changed payload.
Payment amount mismatch.
Refund provider timeout.
Dependencies: EPIC-08, EPIC-09, EPIC-14, EPIC-16.

US-QA-008: Regression Tests
User Story:

As a QA engineer, I want regression tests so that existing features are protected from changes.

Definition of Ready (DoR):

Existing feature acceptance criteria are available.
Critical user workflows are identified.
Existing automated tests are organized.
Test data and environment requirements are documented.
Regression execution policy is agreed.
Definition of Done (DoD):

Critical regression scenarios are automated.
Existing feature tests run after relevant changes.
Regression results are recorded.
Failed tests are investigated.
Regression suite runs in CI.
Test coverage is maintained as features evolve.
Acceptance Criteria:

Critical business workflows have regression tests.
Changes to one module trigger relevant dependent regression tests.
Checkout and order workflows remain functional after changes.
Authentication and ownership scenarios remain valid.
Inventory and payment invariants remain protected.
Existing API contracts are validated.
Failed regression tests block the configured CI quality gate.
Test results can be traced to the build or commit.
Regression tests do not depend on uncontrolled production data.
Required Fields / Test Metadata:

Field	Type	Purpose
regression_test_id	String	Regression identifier
feature_name	String	Feature under test
requirement_id	String	Related requirement
story_id	String	Related user story
scenario_name	String	Test scenario
build_number	String	CI build reference
commit_hash	String	Source revision
test_status	Enum	Test result
failure_reason	Text	Failure explanation
Suggested Critical Regression Workflows:

Customer registration and login.
Product browsing and filtering.
Cart and checkout.
Inventory reservation.
Order confirmation.
Payment success and failure.
Order cancellation.
Return and refund.
Admin authorization.
Customer resource ownership.
Dependencies: All implemented business Epics, EPIC-16.

US-QA-009: Performance Tests
User Story:

As a QA engineer, I want performance tests so that response-time targets can be measured.

Definition of Ready (DoR):

Critical API endpoints are identified.
Expected workload and traffic assumptions are documented.
Test environment is provisioned.
Performance metrics are selected.
Target latency, throughput and error-rate thresholds are agreed.
Test data volume is defined.
Definition of Done (DoD):

Performance test scenarios are implemented.
Load and concurrency profiles are configured.
Response times are measured.
Throughput and error rates are recorded.
Database behavior is monitored.
Results and bottlenecks are documented.
Tests are repeatable.
Acceptance Criteria:

Critical API endpoints are included in performance tests.
Defined test load and latency results are recorded.
Test scenarios include normal load and peak load.
Response-time percentiles are measured.
Throughput is recorded.
Error rate is recorded.
Database connection pool behavior is observed.
Database query performance is evaluated.
Performance bottlenecks are documented.
Tests use realistic data volumes and request patterns.
Performance acceptance is based on agreed thresholds.
Test results identify the environment and build under test.
Required Fields / Performance Metrics:

Field	Type	Purpose
test_run_id	UUID/String	Performance test run
endpoint	String	API endpoint
concurrent_users	Integer	Concurrent simulated users
request_count	Integer	Total requests
successful_requests	Integer	Successful requests
failed_requests	Integer	Failed requests
throughput_rps	Decimal	Requests per second
avg_response_ms	Decimal	Average latency
p50_response_ms	Decimal	Median latency
p95_response_ms	Decimal	95th percentile latency
p99_response_ms	Decimal	99th percentile latency
error_rate_percent	Decimal	Error percentage
db_connections	Integer	Database connection count
test_environment	String	Test environment
build_number	String	Tested build
Suggested Tools:

Locust or k6.
PostgreSQL query analysis.
Application logs and metrics.
Docker resource monitoring.
Proposed Initial Test Profiles:

Profile	Virtual Users	Duration	Purpose
Smoke load	5	5 minutes	Validate test setup
Normal load	25	15 minutes	Baseline behavior
Peak load	100	15 minutes	Peak-load behavior
Stress test	Gradually increase	Until threshold	Identify capacity limits
These are starting test profiles, not approved production capacity commitments.

Dependencies: EPIC-16, EPIC-18 and implemented critical API modules.

US-QA-010: Static Checks and Code-Quality Validation
User Story:

As a developer, I want static checks and code-quality validation so that maintainability issues are detected.

Definition of Ready (DoR):

Python coding conventions are agreed.
Linting and formatting tools are selected.
Type-checking expectations are documented.
Security scanning requirements are identified.
CI quality gates are defined.
Definition of Done (DoD):

Static analysis tools are configured.
Formatting and lint checks are automated.
Type checks are configured where applicable.
Security and dependency checks are executed.
CI reports quality-check results.
Quality-gate failures are visible.
Acceptance Criteria:

Configured quality checks run successfully.
Python formatting conventions are enforced.
Linting checks detect configured code-quality issues.
Type checking runs on the agreed scope.
Security checks detect configured unsafe patterns.
Dependency vulnerability scanning is performed.
Quality-check failures are visible in CI.
Critical configured violations block the build.
Tool versions and configurations are maintained in the repository.
Quality checks can be executed locally and in Jenkins.
Required Fields / Quality Metadata:

Field	Type	Purpose
check_id	String	Quality-check identifier
tool_name	String	Ruff, mypy, Bandit, etc.
tool_version	String	Tool version
check_type	Enum	FORMAT, LINT, TYPE, SECURITY, DEPENDENCY
file_path	String	File under analysis
issue_code	String	Detected issue code
severity	Enum	LOW, MEDIUM, HIGH, CRITICAL
build_number	String	CI build
commit_hash	String	Source revision
check_status	Enum	PASSED / FAILED
Suggested Tools:

Tool	Responsibility
Ruff	Linting and formatting
mypy or Pyright	Static type checking
Bandit	Python security checks
pip-audit	Python dependency vulnerability checks
pytest-cov	Test coverage
Jenkins	Automated quality pipeline
Dependencies: EPIC-16, EPIC-18.

4. Proposed Testing Structure
tests/
│
├── conftest.py
│
├── unit/
│   ├── test_auth_service.py
│   ├── test_product_service.py
│   ├── test_inventory_service.py
│   ├── test_cart_service.py
│   ├── test_order_service.py
│   ├── test_payment_service.py
│   └── test_pricing_service.py
│
├── api/
│   ├── test_auth_api.py
│   ├── test_products_api.py
│   ├── test_cart_api.py
│   ├── test_orders_api.py
│   └── test_payments_api.py
│
├── integration/
│   ├── database/
│   ├── test_checkout_flow.py
│   ├── test_inventory_flow.py
│   └── test_payment_flow.py
│
├── security/
│   ├── test_jwt.py
│   ├── test_rbac.py
│   └── test_ownership.py
│
├── concurrency/
│   └── test_inventory_concurrency.py
│
└── regression/
    └── test_critical_workflows.py
5. Proposed Quality Gates
Quality Gate	Proposed Requirement
Unit tests	All required tests pass
API tests	All required tests pass
Database tests	All required tests pass
Security tests	Critical authentication and authorization tests pass
Concurrency tests	No overselling or negative inventory
Payment tests	Idempotency and webhook verification pass
Regression tests	Critical regression suite passes
Static checks	No unapproved critical violations
Dependency checks	No unapproved critical vulnerabilities
Performance tests	Agreed targets are met
Coverage recommendation
Use coverage to identify untested code, not as the only measure of quality.

A proposed starting target is:

Overall coverage: 80% or higher.
Critical business services: 90% or higher.
Payment, inventory and pricing logic: prioritize branch and edge-case coverage.
These targets need approval and should be measured consistently.

6. CI Integration
The proposed Jenkins quality pipeline is:

Checkout source code.
Install locked dependencies.
Run formatting and lint checks.
Run static type checks.
Run security and dependency scans.
Start or connect to the PostgreSQL test database.
Run unit tests.
Run API and database integration tests.
Run security and regression tests.
Generate test and coverage reports.
Publish results.
Block the build if required quality gates fail.
Performance tests can run in a separate scheduled or release-validation pipeline rather than on every small commit.

7. Common Definition of Ready
Before a QA story begins:

Requirements and acceptance criteria are available.
Expected system behavior is documented.
Test environment is ready.
Required data and dependencies are identified.
Positive, negative and boundary scenarios are known.
Security implications are understood.
Expected results can be asserted.
8. Common Definition of Done
A QA story is complete only when:

Tests are implemented and reviewed.
Tests execute consistently.
Test data is isolated.
Relevant results are recorded.
Failures are investigated.
CI integration is completed where required.
Documentation is updated.
No critical test defects remain unresolved.
Acceptance criteria are demonstrated.
9. Review Status
EPIC-17: Approved User Story Baseline – Microservices Aligned

The 10 user stories are part of the approved baseline. Performance thresholds, coverage targets and CI quality gates remain measurable project configuration values and must be set before performance acceptance.

No story points, sprint assignments or implementation tasks are finalized in this document.




