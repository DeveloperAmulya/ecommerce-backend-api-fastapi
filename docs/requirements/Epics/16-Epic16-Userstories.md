




































































































EPIC-16: Application Architecture and Database Foundation
Document ID: EC-FOUND-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Platform foundation across all microservices.

The system consists of 13 independently deployable business services: Authentication, User, Catalog (including Category), Inventory, Cart, Wishlist, Pricing, Promotion, Order, Payment, Return, Review and Notification. API Gateway and Django Admin Portal are supporting components, not additional business services. Each service owns its logical database, credentials, schema and Alembic migrations. A single local PostgreSQL server/container may host 13 separate logical databases with service-specific roles; no cross-service database access, cross-database foreign keys or shared transactions. Initial service-to-service communication is authenticated REST/HTTP using HTTPX, explicit timeouts, correlation IDs, safe retries and idempotency. Do not introduce a mandatory message broker for the initial demo.

1. Epic Overview
Business Objective: Establish a maintainable application foundation and reliable persistence layer before feature development.

Primary Actors: Development Team, System.

Epic Description:

This Epic establishes the application's architecture, configuration management, database connectivity, ORM conventions, migration management, dependency injection, exception handling, logging and health monitoring.

The foundation must support 13 independently deployable business services with consistent internal patterns while preserving service ownership and database boundaries.

2. Technical Standards
Area	Proposed Standard
Language	Python
Backend framework	FastAPI (one independently deployable application per business service)
Validation	Pydantic v2
Database	PostgreSQL
ORM	SQLAlchemy 2.x
PostgreSQL driver	Psycopg 3
Migration tool	Alembic
Configuration	Pydantic Settings
Testing	Pytest
Logging	Python logging with structured JSON output
Containerization	Docker and Docker Compose
Inter-service communication	REST/JSON over HTTP using HTTPX, with timeouts and correlation IDs
API Gateway	Gateway component for external API routing; infrastructure, not a business service
Admin portal	Django Admin Portal using protected APIs only
API documentation	OpenAPI / Swagger per service
Version control	Git and GitHub
2.1 Service and Logical Database Ownership
Business Service	Logical Database
Authentication Service	auth_db
User Service	user_db
Catalog Service (products, categories, variants)	catalog_db
Inventory Service	inventory_db
Cart Service	cart_db
Wishlist Service	wishlist_db
Pricing Service	pricing_db
Promotion Service	promotion_db
Order Service	order_db
Payment Service	payment_db
Return Service	return_db
Review Service	review_db
Notification Service	notification_db
For local development, these may be separate logical databases on one PostgreSQL server/container. Each service must use a service-specific database role and connection configuration. Foreign keys are permitted only within the owning service's database; IDs from other services are logical references validated through APIs. Alembic migration history is maintained independently by each service.

3. Business and Technical Rules
Rule ID	Rule
BR-FOUND-001	Each independently deployable microservice must follow a consistent internal modular structure.
BR-FOUND-002	Business logic must remain separate from HTTP route handlers.
BR-FOUND-003	Database operations must use the approved SQLAlchemy conventions.
BR-FOUND-004	Psycopg 3 must be used as the PostgreSQL driver.
BR-FOUND-005	Database credentials must never be hardcoded or committed.
BR-FOUND-006	Environment-specific configuration must be externally controlled.
BR-FOUND-007	Database schema changes must be managed through Alembic migrations.
BR-FOUND-008	Database sessions must have controlled creation and cleanup.
BR-FOUND-009	API exceptions must follow a consistent response format.
BR-FOUND-010	Logs must not contain passwords, tokens, secrets or sensitive payment information.
BR-FOUND-011	Health endpoints must distinguish application liveness from dependency readiness.
BR-FOUND-012	Database transactions must have explicit ownership and boundaries.
BR-FOUND-013	Database migrations must be reviewed and tested before deployment.
BR-FOUND-014	Each service must use its own configured database connection/session lifecycle; modules within that service must reuse the service's approved connection-management pattern.
4. Detailed User Stories
US-FOUND-001: Establish Microservices Project Structure
User Story:

As a developer, I want a microservices project structure so that business capabilities can be developed and deployed independently.

Definition of Ready (DoR):

Microservices architecture and service boundaries are agreed.
Required business modules are identified.
Layer responsibilities are documented.
Naming conventions are defined.
Import and dependency boundaries are agreed.
Definition of Done (DoD):

Agreed directory structure is created.
Business modules have separate packages.
Common conventions and tooling are documented; each service owns its runtime configuration, database connection and migration lifecycle.
Routers, schemas, services and repositories have clear responsibilities.
Application entry point is established.
Imports and module initialization work correctly.
Architecture documentation is updated.
Acceptance Criteria:

The application is organized as the approved set of independently deployable microservices.
Each business capability is assigned to its owning microservice; related capabilities may share one service where the approved architecture specifies it (for example, Category within Catalog Service).
Each module separates API, schema, service and repository responsibilities where applicable.
Shared infrastructure is not duplicated across modules.
Business logic is not implemented directly inside API route handlers.
Modules do not introduce circular dependencies.
Common conventions are documented consistently, while configuration, database sessions and exception handling are instantiated and owned within each service.
Application startup succeeds using the agreed entry point.
A service can be developed and deployed independently without bypassing another service's API or database boundary.
Proposed Project Structure:

ecommerce-backend-api/
├── services/
│   ├── auth_service/
│   ├── user_service/
│   ├── catalog_service/       # Products, categories, variants, image metadata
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
├── api_gateway/
├── admin_portal/              # Django; calls protected APIs only
├── infrastructure/
│   └── postgres/              # Local database initialization/roles
├── tests/
│   ├── contract/
│   ├── integration/
│   └── end_to_end/
├── scripts/
├── docs/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── pyproject.toml              # Repository-level tooling where appropriate
└── README.md
Each service contains its own application package, API routes, Pydantic schemas, business services, repositories, SQLAlchemy models, database/session configuration, Alembic migrations and service-level tests. Business logic must not be imported across service boundaries; use versioned API contracts instead.

Required Fields / Configuration:

Name	Type	Purpose
APP_NAME	String	Application name
APP_VERSION	String	Application version
API_V1_PREFIX	String	API version prefix
ENVIRONMENT	String	Development, testing or production
DEBUG	Boolean	Debug mode
MODULE_NAME	String	Business module identifier
Suggested API: No direct business endpoint. This is an application architecture foundation story.

Dependencies: None within the business feature modules. Establishes the foundation for EPIC-01 through EPIC-18.

US-FOUND-002: Configuration Management
User Story:

As a developer, I want configuration management so that environment-specific settings are controlled safely.

Definition of Ready (DoR):

Supported environments are identified.
Required application settings are documented.
Secret-management approach is agreed.
Configuration naming conventions are defined.
Local and production configuration requirements are identified.
Definition of Done (DoD):

Centralized settings management is implemented.
Pydantic Settings is configured.
Environment variables are loaded and validated.
.env.example contains placeholder values only.
.env and secret files are excluded from Git.
Missing or invalid mandatory configuration produces a clear startup error.
Configuration tests are implemented.
Acceptance Criteria:

Application settings are maintained centrally.
Settings can differ between development, testing and production.
Database URL is obtained from configuration.
Secret keys and credentials are not hardcoded.
Actual .env files are excluded from source control.
.env.example documents required variables without real credentials.
Missing required configuration prevents unsafe application startup.
Invalid configuration values are rejected.
Debug mode cannot be unintentionally enabled in production.
Configuration values can be overridden through deployment environment variables.
Required Fields:

Field	Type	Purpose
APP_NAME	String	Application name
ENVIRONMENT	String	Active environment
DEBUG	Boolean	Debug setting
DATABASE_URL	Secret/String	Database connection URL
JWT_SIGNING_KEY	Secret	Authentication Service only; never copied to other services
JWT_ALGORITHM	String	Approved token-signing algorithm used by Auth Service and verifiers
ACCESS_TOKEN_EXPIRE_MINUTES	Integer	Access token expiration, configured by Auth Service
REFRESH_TOKEN_EXPIRE_DAYS	Integer	Refresh token expiration, configured by Auth Service
LOG_LEVEL	String	Logging level
CORS_ORIGINS	List[String]	Allowed origins
EMAIL_PROVIDER_API_KEY	Secret	Email provider credential
PAYMENT_PROVIDER_SECRET	Secret	Payment integration secret
Suggested Implementation:

app/core/config.py
.env
.env.example
.gitignore
Pydantic Settings
Suggested API: No direct API endpoint.

Dependencies: US-FOUND-001.

US-FOUND-003: PostgreSQL Connectivity
User Story:

As a developer, I want PostgreSQL connectivity so that the application can persist data.

Definition of Ready (DoR):

PostgreSQL installation or service is available.
Database name and environment are agreed.
Database user and permissions are defined.
Connection configuration is established.
Connectivity verification requirements are documented.
Definition of Done (DoD):

Application connects to PostgreSQL.
Database connection settings are centrally configured.
Connection errors are handled safely.
A verification query executes successfully.
Connection cleanup is controlled.
Integration tests validate database connectivity.
Acceptance Criteria:

Application can establish a connection to the configured PostgreSQL database.
Database connection uses the configured connection URL.
Application can execute a simple verification query.
Invalid credentials produce a controlled error.
Database unavailability does not cause uncontrolled application behavior.
Connections are released appropriately.
Tests verify successful and unsuccessful connectivity.
Production database credentials are not exposed in logs.
Required Fields:

Field	Type	Purpose
DATABASE_URL	String/Secret	Database connection URL
DB_HOST	String	Database hostname
DB_PORT	Integer	Database port
DB_NAME	String	Database name
DB_USER	String	Database username
DB_PASSWORD	Secret	Database password
DB_POOL_SIZE	Integer	Connection pool size
DB_MAX_OVERFLOW	Integer	Additional pool connections
DB_POOL_TIMEOUT	Integer	Connection acquisition timeout
Suggested Verification Query:

SELECT version();
SELECT current_database();
SELECT NOW();
Suggested API: No public business endpoint. Connectivity is verified through tests and the readiness endpoint in US-FOUND-010.

Dependencies: US-FOUND-002.

US-FOUND-004: SQLAlchemy Database Models
User Story:

As a developer, I want SQLAlchemy database models so that relational entities can be represented.

Definition of Ready (DoR):

ORM version is selected.
Declarative mapping conventions are agreed.
Common model conventions are documented.
Primary-key and timestamp conventions are defined.
Relationship and constraint guidelines are agreed.
Definition of Done (DoD):

SQLAlchemy 2.x declarative mapping is configured.
Common declarative Base is established.
Model conventions are documented.
Reusable mixins are implemented where appropriate.
Model metadata is available to Alembic.
Example model and mapping tests pass.
Acceptance Criteria:

Models use SQLAlchemy 2.x declarative mapping conventions.
A shared declarative Base is established.
Primary keys use the approved identifier strategy.
Foreign keys define explicit relationships and referential behavior.
Database constraints are defined at the database level where required.
Timestamp fields follow a consistent convention.
Models use appropriate PostgreSQL data types.
Numeric financial fields use precise decimal-compatible database types.
Relationships do not introduce accidental cascading deletion.
Models can be registered with Alembic metadata.
ORM models remain separate from Pydantic request and response schemas.
Required Fields / Model Conventions:

Field	Suggested Type	Purpose
id	UUID	Primary key
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last modification timestamp
is_active	BOOLEAN	Applicable entity activation
deleted_at	TIMESTAMPTZ	Optional soft-delete timestamp
created_by	UUID	Optional creator reference
updated_by	UUID	Optional last updater reference
Suggested Implementation:

app/db/base.py
app/db/mixins.py
app/modules/<module>/models.py
Example Mapping Convention:

class Base(DeclarativeBase):
    pass


class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )

    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )
Dependencies: US-FOUND-001, US-FOUND-003.

US-FOUND-005: Psycopg 3 Integration
User Story:

As a developer, I want Psycopg 3 integration so that PostgreSQL connectivity uses the selected driver.

Definition of Ready (DoR):

Psycopg 3 version is selected.
PostgreSQL connection approach is documented.
SQLAlchemy driver configuration is agreed.
Connection pooling strategy is identified.
Dependency versions are recorded.
Definition of Done (DoD):

Psycopg 3 is installed and configured.
SQLAlchemy connects through the Psycopg 3 dialect.
Driver configuration is validated.
Database queries execute successfully.
Driver exceptions are handled appropriately.
Integration tests verify connectivity and transaction behavior.
Acceptance Criteria:

Application uses Psycopg 3 rather than the Psycopg 2 driver.
SQLAlchemy connection configuration explicitly selects the Psycopg 3 driver.
Database connections work correctly.
Application can execute parameterized queries.
Transaction commit and rollback behavior is verified.
Connection pool behavior is validated.
Driver errors are handled without exposing sensitive connection information.
Dependency configuration records the selected driver version.
Required Configuration Fields:

Field	Type	Purpose
DATABASE_URL	String/Secret	SQLAlchemy database URL
DB_POOL_SIZE	Integer	Connection pool size
DB_MAX_OVERFLOW	Integer	Maximum overflow connections
DB_POOL_RECYCLE	Integer	Connection recycling interval
DB_POOL_TIMEOUT	Integer	Connection acquisition timeout
DB_CONNECT_TIMEOUT	Integer	Connection timeout
Suggested Driver URL:

postgresql+psycopg://username:password@localhost:5432/ecommerce_db
Dependencies: US-FOUND-002, US-FOUND-003.

US-FOUND-006: Alembic Database Migrations
User Story:

As a developer, I want Alembic migrations so that database changes are version-controlled.

Definition of Ready (DoR):

SQLAlchemy models and metadata are established.
Database connection is available.
Migration naming conventions are agreed.
Migration review requirements are documented.
Development and testing database environments are available.
Definition of Done (DoD):

Alembic is initialized and configured.
Alembic uses the application's SQLAlchemy metadata.
Migration files are version-controlled.
Upgrade and downgrade behavior is tested where supported.
Migration status can be verified.
Schema changes are applied successfully in a test database.
Acceptance Criteria:

Database schema changes are managed through Alembic.
Migration scripts are stored in the repository.
Alembic can detect supported model changes.
Migration scripts can be reviewed before execution.
Migrations can be applied using the upgrade command.
Current migration revision can be inspected.
Downgrade behavior is defined and tested for reversible migrations.
Existing data is preserved during compatible schema changes.
Destructive migrations require explicit review.
Application deployment does not silently create or alter production schema using ORM table-creation shortcuts.
Required Fields / Migration Metadata:

Field	Type	Purpose
revision	String	Current migration revision
down_revision	String	Previous migration revision
branch_labels	String	Optional migration branch
depends_on	String	Optional migration dependency
message	String	Migration description
created_at	DateTime	Optional tracking metadata
Suggested Commands:

alembic init alembic

alembic revision --autogenerate -m "create initial schema"

alembic upgrade head

alembic current

alembic history

alembic downgrade -1
Dependencies: US-FOUND-003, US-FOUND-004, US-FOUND-005.

US-FOUND-007: Dependency Injection
User Story:

As a developer, I want dependency injection so that database sessions and services are managed consistently.

Definition of Ready (DoR):

FastAPI dependency conventions are defined.
Database session lifecycle is documented.
Service and repository responsibilities are established.
Transaction ownership is agreed.
Dependency overrides for testing are considered.
Definition of Done (DoD):

Shared dependency providers are implemented.
Database session lifecycle is managed.
Services and repositories receive required dependencies consistently.
Resources are cleaned up after request processing.
Dependency overrides work in tests.
Session and transaction behavior is verified.
Acceptance Criteria:

Database sessions are provided through a shared dependency.
A request receives a properly managed session.
Session cleanup happens after request processing.
Services do not create uncontrolled global database sessions.
Dependencies can be overridden during testing.
Database transaction boundaries are explicit.
Exceptions do not leave sessions in an unusable state.
Shared dependencies are reusable across feature modules.
External resources are managed using appropriate lifecycle patterns.
Required Fields / Objects:

Name	Type	Purpose
db	AsyncSession or Session	Database session
request	Request	Current HTTP request
current_user	User context	Authenticated user, where applicable
settings	Settings	Application configuration
repository	Repository instance	Data-access dependency
service	Service instance	Business-service dependency
Suggested Implementation:

app/core/dependencies.py
app/db/session.py
Module-specific dependency providers where needed.
Dependencies: US-FOUND-001, US-FOUND-003, US-FOUND-004, US-FOUND-005.

US-FOUND-008: Common Exception Handling
User Story:

As a developer, I want a common exception-handling mechanism so that API errors remain consistent.

Definition of Ready (DoR):

API response conventions are agreed.
Standard error structure is defined.
Business and infrastructure exception categories are identified.
HTTP status code mapping is documented.
Sensitive-error disclosure rules are established.
Definition of Done (DoD):

Custom application exception hierarchy is implemented.
Global FastAPI exception handlers are configured.
Validation and unexpected errors are handled consistently.
Error responses follow the approved schema.
Internal error details are logged safely.
Automated tests cover exception scenarios.
Acceptance Criteria:

Known application exceptions return standardized responses.
Validation errors follow a consistent response structure.
Authentication and authorization errors use appropriate HTTP status codes.
Resource-not-found errors return HTTP 404 where applicable.
Conflicts return HTTP 409 where applicable.
Unexpected server errors return a generic HTTP 500 response.
Internal stack traces and database details are not exposed to clients in production.
Error responses contain a stable error code.
Correlation or request ID is included where available.
Exception handling does not silently suppress unexpected failures.
Required Response Fields:

Field	Type	Purpose
success	Boolean	Operation result
error_code	String	Stable application error code
message	String	Safe client-facing message
details	Object/List	Optional validation details
request_id	String	Request correlation identifier
timestamp	DateTime	Error timestamp
Suggested Exception Types:

AppException
ValidationException
ResourceNotFoundException
ConflictException
AuthenticationException
AuthorizationException
BusinessRuleException
DatabaseException
Suggested Implementation:

app/core/exceptions.py
app/main.py for global handler registration.
Dependencies: US-FOUND-001, US-FOUND-002.

US-FOUND-009: Structured Logging
User Story:

As a developer, I want structured logging so that application behavior can be investigated.

Definition of Ready (DoR):

Logging framework and output format are selected.
Log levels are defined.
Request correlation strategy is documented.
Sensitive-data masking requirements are defined.
Production log collection approach is identified.
Definition of Done (DoD):

Centralized logging configuration is implemented.
Structured logs are produced.
Request identifiers are included where applicable.
Errors include useful diagnostic context.
Sensitive information is masked or excluded.
Logging behavior is verified through tests.
Acceptance Criteria:

Application logs follow a consistent structured format.
Logs contain timestamps and severity levels.
Relevant request context is included.
Errors include useful diagnostic information.
Passwords, access tokens, refresh tokens and secrets are never logged.
Raw card numbers and CVV information are never logged.
Database credentials and sensitive connection strings are excluded.
Log levels can be configured by environment.
Logs can distinguish application errors from external provider failures.
Logging failures do not silently hide critical application errors.
Required Fields:

Field	Type	Purpose
timestamp	DateTime	Log timestamp
level	String	INFO, WARNING, ERROR, etc.
logger	String	Logger name
message	String	Log message
request_id	String	Request correlation
method	String	HTTP method
path	String	API path
status_code	Integer	HTTP response code
duration_ms	Decimal/Integer	Request duration
user_id	UUID	Optional user reference
exception_type	String	Optional exception name
Suggested Implementation:

app/core/logging.py
Middleware for request correlation and timing.
Structured JSON logging in deployed environments.
Dependencies: US-FOUND-001, US-FOUND-002, US-FOUND-008.

US-FOUND-010: Health-Check Endpoint
User Story:

As a developer, I want a health-check endpoint so that application readiness can be monitored.

Definition of Ready (DoR):

Liveness and readiness behavior are defined.
Required infrastructure dependencies are identified.
Database verification query is agreed.
Health response structure is documented.
Deployment health-check requirements are identified.
Definition of Done (DoD):

Liveness endpoint is implemented.
Readiness endpoint is implemented.
Database readiness check is available.
Appropriate HTTP status codes are returned.
Health checks are tested.
Health responses do not expose sensitive configuration or infrastructure details.
Acceptance Criteria:

Liveness endpoint indicates whether the application process is running.
Readiness endpoint indicates whether the application can serve requests.
Readiness verifies required dependencies, including PostgreSQL.
Database unavailability causes readiness to report an unhealthy state.
Liveness does not fail solely because an external dependency is unavailable.
Health responses use a consistent structure.
Health endpoints do not expose passwords, credentials or connection strings.
Health checks return appropriate status codes.
Docker or deployment health checks can use the endpoints.
Required Response Fields:

Field	Type	Purpose
status	String	healthy / unhealthy
service	String	Application service name
timestamp	DateTime	Health-check time
checks	Object	Dependency health results
database	String	Database status
version	String	Application version
Suggested APIs:

GET /health/live
GET /health/ready
Example Liveness Response:

{
  "status": "healthy",
  "service": "ecommerce-api",
  "version": "1.0.0"
}
Example Readiness Response:

{
  "status": "healthy",
  "checks": {
    "database": "healthy"
  }
}
Dependencies: US-FOUND-002, US-FOUND-003, US-FOUND-005, US-FOUND-007.

5. Cross-Story Dependencies
Story	Depends On
US-FOUND-001	None
US-FOUND-002	US-FOUND-001
US-FOUND-003	US-FOUND-002
US-FOUND-004	US-FOUND-001, US-FOUND-003
US-FOUND-005	US-FOUND-002, US-FOUND-003
US-FOUND-006	US-FOUND-003, US-FOUND-004, US-FOUND-005
US-FOUND-007	US-FOUND-003, US-FOUND-004, US-FOUND-005
US-FOUND-008	US-FOUND-001, US-FOUND-002
US-FOUND-009	US-FOUND-001, US-FOUND-002, US-FOUND-008
US-FOUND-010	US-FOUND-002, US-FOUND-003, US-FOUND-005, US-FOUND-007
6. Common Definition of Ready
Before development starts:

Architecture and responsibilities are agreed.
Acceptance criteria are reviewed.
Required packages and versions are identified.
Configuration and security expectations are documented.
Database and migration conventions are established.
Testing requirements are understood.
Dependencies are identified.
7. Common Definition of Done
A story is complete only when:

Implementation follows agreed conventions.
Code is reviewed.
Relevant automated tests pass.
Configuration and security requirements are satisfied.
Database changes include migrations where required.
Documentation is updated.
No secrets are committed.
No critical or high-severity defects remain.
Git changes are committed and pushed.
Acceptance criteria are demonstrated.
8. Review Status
EPIC-16: Approved User Story Baseline – Microservices Aligned

The 10 user stories are part of the approved baseline. The microservices topology, service-owned database model, per-service migrations and local configuration conventions are defined in the architecture alignment section; implementation details must remain consistent with them.

No story points, sprint assignments or implementation tasks are finalized in this document.




