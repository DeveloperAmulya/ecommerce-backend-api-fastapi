# EPIC-16: Application Architecture and Database Foundation

**Document ID:** EC-FOUND-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Establish a maintainable application foundation and reliable persistence layer before feature development.

**Primary Actors:** Development Team, System.

**Epic Description:**

This Epic establishes the application's architecture, configuration management, database connectivity, ORM conventions, migration management, dependency injection, exception handling, logging and health monitoring.

The foundation must support the development of all business modules without duplicating infrastructure or introducing inconsistent implementation patterns.

## 2. Technical Standards

| Area | Proposed Standard |
|---|---|
| Language | Python |
| Backend framework | FastAPI |
| Validation | Pydantic v2 |
| Database | PostgreSQL |
| ORM | SQLAlchemy 2.x |
| PostgreSQL driver | Psycopg 3 |
| Migration tool | Alembic |
| Configuration | Pydantic Settings |
| Testing | Pytest |
| Logging | Python logging with structured JSON output |
| Containerization | Docker and Docker Compose |
| API documentation | OpenAPI / Swagger |
| Version control | Git and GitHub |

## 3. Business and Technical Rules

| Rule ID | Rule |
|---|---|
| BR-FOUND-001 | Application modules must follow an agreed modular structure. |
| BR-FOUND-002 | Business logic must remain separate from HTTP route handlers. |
| BR-FOUND-003 | Database operations must use the approved SQLAlchemy conventions. |
| BR-FOUND-004 | Psycopg 3 must be used as the PostgreSQL driver. |
| BR-FOUND-005 | Database credentials must never be hardcoded or committed. |
| BR-FOUND-006 | Environment-specific configuration must be externally controlled. |
| BR-FOUND-007 | Database schema changes must be managed through Alembic migrations. |
| BR-FOUND-008 | Database sessions must have controlled creation and cleanup. |
| BR-FOUND-009 | API exceptions must follow a consistent response format. |
| BR-FOUND-010 | Logs must not contain passwords, tokens, secrets or sensitive payment information. |
| BR-FOUND-011 | Health endpoints must distinguish application liveness from dependency readiness. |
| BR-FOUND-012 | Database transactions must have explicit ownership and boundaries. |
| BR-FOUND-013 | Database migrations must be reviewed and tested before deployment. |
| BR-FOUND-014 | Feature modules must not introduce independent database connection-management patterns. |

## 4. Detailed User Stories

### US-FOUND-001: Establish Modular Project Structure

**User Story:**

As a developer, I want a modular project structure so that business capabilities remain separated.

**Definition of Ready (DoR):**
- Modular monolith architecture is agreed.
- Required business modules are identified.
- Layer responsibilities are documented.
- Naming conventions are defined.
- Import and dependency boundaries are agreed.

**Definition of Done (DoD):**
- Agreed directory structure is created.
- Business modules have separate packages.
- Common infrastructure is centralized.
- Routers, schemas, services and repositories have clear responsibilities.
- Application entry point is established.
- Imports and module initialization work correctly.
- Architecture documentation is updated.

**Acceptance Criteria:**
1. The application follows the agreed modular monolith architecture.
2. Each business capability has its own module.
3. Each module separates API, schema, service and repository responsibilities where applicable.
4. Shared infrastructure is not duplicated across modules.
5. Business logic is not implemented directly inside API route handlers.
6. Modules do not introduce circular dependencies.
7. Common configuration, database and exception handling components are centrally managed.
8. Application startup succeeds using the agreed entry point.
9. A new feature module can be added without restructuring existing modules.

**Proposed Project Structure:**

```text
ecommerce-backend-api-fastapi/
│
├── app/
│   ├── main.py
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   ├── logging.py
│   │   └── dependencies.py
│   │
│   ├── db/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── mixins.py
│   │
│   ├── modules/
│   │   ├── authentication/
│   │   ├── users/
│   │   ├── products/
│   │   ├── categories/
│   │   ├── inventory/
│   │   ├── cart/
│   │   ├── wishlist/
│   │   ├── orders/
│   │   ├── payments/
│   │   ├── coupons/
│   │   ├── reviews/
│   │   ├── notifications/
│   │   └── ...
│   │
│   └── common/
│       ├── enums.py
│       ├── constants.py
│       └── pagination.py
│
├── alembic/
│   └── versions/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── conftest.py
│
├── docs/
├── scripts/
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

**Required Fields / Configuration:**

| Name | Type | Purpose |
|---|---|---|
| APP_NAME | String | Application name |
| APP_VERSION | String | Application version |
| API_V1_PREFIX | String | API version prefix |
| ENVIRONMENT | String | Development, testing or production |
| DEBUG | Boolean | Debug mode |
| MODULE_NAME | String | Business module identifier |

**Suggested API:** No direct business endpoint. This is an application architecture foundation story.

**Dependencies:** None within the business feature modules. Establishes the foundation for EPIC-01 through EPIC-18.

---

### US-FOUND-002: Configuration Management

**User Story:**

As a developer, I want configuration management so that environment-specific settings are controlled safely.

**Definition of Ready (DoR):**
- Supported environments are identified.
- Required application settings are documented.
- Secret-management approach is agreed.
- Configuration naming conventions are defined.
- Local and production configuration requirements are identified.

**Definition of Done (DoD):**
- Centralized settings management is implemented.
- Pydantic Settings is configured.
- Environment variables are loaded and validated.
- `.env.example` contains placeholder values only.
- `.env` and secret files are excluded from Git.
- Missing or invalid mandatory configuration produces a clear startup error.
- Configuration tests are implemented.

**Acceptance Criteria:**
1. Application settings are maintained centrally.
2. Settings can differ between development, testing and production.
3. Database URL is obtained from configuration.
4. Secret keys and credentials are not hardcoded.
5. Actual `.env` files are excluded from source control.
6. `.env.example` documents required variables without real credentials.
7. Missing required configuration prevents unsafe application startup.
8. Invalid configuration values are rejected.
9. Debug mode cannot be unintentionally enabled in production.
10. Configuration values can be overridden through deployment environment variables.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| APP_NAME | String | Application name |
| ENVIRONMENT | String | Active environment |
| DEBUG | Boolean | Debug setting |
| DATABASE_URL | Secret/String | Database connection URL |
| JWT_SECRET_KEY | Secret | Authentication signing secret |
| JWT_ALGORITHM | String | JWT signing algorithm |
| ACCESS_TOKEN_EXPIRE_MINUTES | Integer | Access token expiration |
| REFRESH_TOKEN_EXPIRE_DAYS | Integer | Refresh token expiration |
| LOG_LEVEL | String | Logging level |
| CORS_ORIGINS | List[String] | Allowed origins |
| EMAIL_PROVIDER_API_KEY | Secret | Email provider credential |
| PAYMENT_PROVIDER_SECRET | Secret | Payment integration secret |

**Suggested Implementation:**
- `app/core/config.py`
- `.env`
- `.env.example`
- `.gitignore`
- Pydantic Settings

**Suggested API:** No direct API endpoint.

**Dependencies:** US-FOUND-001.

---

### US-FOUND-003: PostgreSQL Connectivity

**User Story:**

As a developer, I want PostgreSQL connectivity so that the application can persist data.

**Definition of Ready (DoR):**
- PostgreSQL installation or service is available.
- Database name and environment are agreed.
- Database user and permissions are defined.
- Connection configuration is established.
- Connectivity verification requirements are documented.

**Definition of Done (DoD):**
- Application connects to PostgreSQL.
- Database connection settings are centrally configured.
- Connection errors are handled safely.
- A verification query executes successfully.
- Connection cleanup is controlled.
- Integration tests validate database connectivity.

**Acceptance Criteria:**
1. Application can establish a connection to the configured PostgreSQL database.
2. Database connection uses the configured connection URL.
3. Application can execute a simple verification query.
4. Invalid credentials produce a controlled error.
5. Database unavailability does not cause uncontrolled application behavior.
6. Connections are released appropriately.
7. Tests verify successful and unsuccessful connectivity.
8. Production database credentials are not exposed in logs.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| DATABASE_URL | String/Secret | Database connection URL |
| DB_HOST | String | Database hostname |
| DB_PORT | Integer | Database port |
| DB_NAME | String | Database name |
| DB_USER | String | Database username |
| DB_PASSWORD | Secret | Database password |
| DB_POOL_SIZE | Integer | Connection pool size |
| DB_MAX_OVERFLOW | Integer | Additional pool connections |
| DB_POOL_TIMEOUT | Integer | Connection acquisition timeout |

**Suggested Verification Query:**

```sql
SELECT version();
SELECT current_database();
SELECT NOW();
```

**Suggested API:** No public business endpoint. Connectivity is verified through tests and the readiness endpoint in US-FOUND-010.

**Dependencies:** US-FOUND-002.

---

### US-FOUND-004: SQLAlchemy Database Models

**User Story:**

As a developer, I want SQLAlchemy database models so that relational entities can be represented.

**Definition of Ready (DoR):**
- ORM version is selected.
- Declarative mapping conventions are agreed.
- Common model conventions are documented.
- Primary-key and timestamp conventions are defined.
- Relationship and constraint guidelines are agreed.

**Definition of Done (DoD):**
- SQLAlchemy 2.x declarative mapping is configured.
- Common declarative Base is established.
- Model conventions are documented.
- Reusable mixins are implemented where appropriate.
- Model metadata is available to Alembic.
- Example model and mapping tests pass.

**Acceptance Criteria:**
1. Models use SQLAlchemy 2.x declarative mapping conventions.
2. A shared declarative Base is established.
3. Primary keys use the approved identifier strategy.
4. Foreign keys define explicit relationships and referential behavior.
5. Database constraints are defined at the database level where required.
6. Timestamp fields follow a consistent convention.
7. Models use appropriate PostgreSQL data types.
8. Numeric financial fields use precise decimal-compatible database types.
9. Relationships do not introduce accidental cascading deletion.
10. Models can be registered with Alembic metadata.
11. ORM models remain separate from Pydantic request and response schemas.

**Required Fields / Model Conventions:**

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last modification timestamp |
| is_active | BOOLEAN | Applicable entity activation |
| deleted_at | TIMESTAMPTZ | Optional soft-delete timestamp |
| created_by | UUID | Optional creator reference |
| updated_by | UUID | Optional last updater reference |

**Suggested Implementation:**
- `app/db/base.py`
- `app/db/mixins.py`
- `app/modules/<module>/models.py`

**Example Mapping Convention:**

```python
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
```

**Dependencies:** US-FOUND-001, US-FOUND-003.

---

### US-FOUND-005: Psycopg 3 Integration

**User Story:**

As a developer, I want Psycopg 3 integration so that PostgreSQL connectivity uses the selected driver.

**Definition of Ready (DoR):**
- Psycopg 3 version is selected.
- PostgreSQL connection approach is documented.
- SQLAlchemy driver configuration is agreed.
- Connection pooling strategy is identified.
- Dependency versions are recorded.

**Definition of Done (DoD):**
- Psycopg 3 is installed and configured.
- SQLAlchemy connects through the Psycopg 3 dialect.
- Driver configuration is validated.
- Database queries execute successfully.
- Driver exceptions are handled appropriately.
- Integration tests verify connectivity and transaction behavior.

**Acceptance Criteria:**
1. Application uses Psycopg 3 rather than the Psycopg 2 driver.
2. SQLAlchemy connection configuration explicitly selects the Psycopg 3 driver.
3. Database connections work correctly.
4. Application can execute parameterized queries.
5. Transaction commit and rollback behavior is verified.
6. Connection pool behavior is validated.
7. Driver errors are handled without exposing sensitive connection information.
8. Dependency configuration records the selected driver version.

**Required Configuration Fields:**

| Field | Type | Purpose |
|---|---|---|
| DATABASE_URL | String/Secret | SQLAlchemy database URL |
| DB_POOL_SIZE | Integer | Connection pool size |
| DB_MAX_OVERFLOW | Integer | Maximum overflow connections |
| DB_POOL_RECYCLE | Integer | Connection recycling interval |
| DB_POOL_TIMEOUT | Integer | Connection acquisition timeout |
| DB_CONNECT_TIMEOUT | Integer | Connection timeout |

**Suggested Driver URL:**

```text
postgresql+psycopg://username:password@localhost:5432/ecommerce_db
```

**Dependencies:** US-FOUND-002, US-FOUND-003.

---

### US-FOUND-006: Alembic Database Migrations

**User Story:**

As a developer, I want Alembic migrations so that database changes are version-controlled.

**Definition of Ready (DoR):**
- SQLAlchemy models and metadata are established.
- Database connection is available.
- Migration naming conventions are agreed.
- Migration review requirements are documented.
- Development and testing database environments are available.

**Definition of Done (DoD):**
- Alembic is initialized and configured.
- Alembic uses the application's SQLAlchemy metadata.
- Migration files are version-controlled.
- Upgrade and downgrade behavior is tested where supported.
- Migration status can be verified.
- Schema changes are applied successfully in a test database.

**Acceptance Criteria:**
1. Database schema changes are managed through Alembic.
2. Migration scripts are stored in the repository.
3. Alembic can detect supported model changes.
4. Migration scripts can be reviewed before execution.
5. Migrations can be applied using the upgrade command.
6. Current migration revision can be inspected.
7. Downgrade behavior is defined and tested for reversible migrations.
8. Existing data is preserved during compatible schema changes.
9. Destructive migrations require explicit review.
10. Application deployment does not silently create or alter production schema using ORM table-creation shortcuts.

**Required Fields / Migration Metadata:**

| Field | Type | Purpose |
|---|---|---|
| revision | String | Current migration revision |
| down_revision | String | Previous migration revision |
| branch_labels | String | Optional migration branch |
| depends_on | String | Optional migration dependency |
| message | String | Migration description |
| created_at | DateTime | Optional tracking metadata |

**Suggested Commands:**

```bash
alembic init alembic

alembic revision --autogenerate -m "create initial schema"

alembic upgrade head

alembic current

alembic history

alembic downgrade -1
```

**Dependencies:** US-FOUND-003, US-FOUND-004, US-FOUND-005.

---

### US-FOUND-007: Dependency Injection

**User Story:**

As a developer, I want dependency injection so that database sessions and services are managed consistently.

**Definition of Ready (DoR):**
- FastAPI dependency conventions are defined.
- Database session lifecycle is documented.
- Service and repository responsibilities are established.
- Transaction ownership is agreed.
- Dependency overrides for testing are considered.

**Definition of Done (DoD):**
- Shared dependency providers are implemented.
- Database session lifecycle is managed.
- Services and repositories receive required dependencies consistently.
- Resources are cleaned up after request processing.
- Dependency overrides work in tests.
- Session and transaction behavior is verified.

**Acceptance Criteria:**
1. Database sessions are provided through a shared dependency.
2. A request receives a properly managed session.
3. Session cleanup happens after request processing.
4. Services do not create uncontrolled global database sessions.
5. Dependencies can be overridden during testing.
6. Database transaction boundaries are explicit.
7. Exceptions do not leave sessions in an unusable state.
8. Shared dependencies are reusable across feature modules.
9. External resources are managed using appropriate lifecycle patterns.

**Required Fields / Objects:**

| Name | Type | Purpose |
|---|---|---|
| db | AsyncSession or Session | Database session |
| request | Request | Current HTTP request |
| current_user | User context | Authenticated user, where applicable |
| settings | Settings | Application configuration |
| repository | Repository instance | Data-access dependency |
| service | Service instance | Business-service dependency |

**Suggested Implementation:**
- `app/core/dependencies.py`
- `app/db/session.py`
- Module-specific dependency providers where needed.

**Dependencies:** US-FOUND-001, US-FOUND-003, US-FOUND-004, US-FOUND-005.

---

### US-FOUND-008: Common Exception Handling

**User Story:**

As a developer, I want a common exception-handling mechanism so that API errors remain consistent.

**Definition of Ready (DoR):**
- API response conventions are agreed.
- Standard error structure is defined.
- Business and infrastructure exception categories are identified.
- HTTP status code mapping is documented.
- Sensitive-error disclosure rules are established.

**Definition of Done (DoD):**
- Custom application exception hierarchy is implemented.
- Global FastAPI exception handlers are configured.
- Validation and unexpected errors are handled consistently.
- Error responses follow the approved schema.
- Internal error details are logged safely.
- Automated tests cover exception scenarios.

**Acceptance Criteria:**
1. Known application exceptions return standardized responses.
2. Validation errors follow a consistent response structure.
3. Authentication and authorization errors use appropriate HTTP status codes.
4. Resource-not-found errors return HTTP 404 where applicable.
5. Conflicts return HTTP 409 where applicable.
6. Unexpected server errors return a generic HTTP 500 response.
7. Internal stack traces and database details are not exposed to clients in production.
8. Error responses contain a stable error code.
9. Correlation or request ID is included where available.
10. Exception handling does not silently suppress unexpected failures.

**Required Response Fields:**

| Field | Type | Purpose |
|---|---|---|
| success | Boolean | Operation result |
| error_code | String | Stable application error code |
| message | String | Safe client-facing message |
| details | Object/List | Optional validation details |
| request_id | String | Request correlation identifier |
| timestamp | DateTime | Error timestamp |

**Suggested Exception Types:**

- `AppException`
- `ValidationException`
- `ResourceNotFoundException`
- `ConflictException`
- `AuthenticationException`
- `AuthorizationException`
- `BusinessRuleException`
- `DatabaseException`

**Suggested Implementation:**
- `app/core/exceptions.py`
- `app/main.py` for global handler registration.

**Dependencies:** US-FOUND-001, US-FOUND-002.

---

### US-FOUND-009: Structured Logging

**User Story:**

As a developer, I want structured logging so that application behavior can be investigated.

**Definition of Ready (DoR):**
- Logging framework and output format are selected.
- Log levels are defined.
- Request correlation strategy is documented.
- Sensitive-data masking requirements are defined.
- Production log collection approach is identified.

**Definition of Done (DoD):**
- Centralized logging configuration is implemented.
- Structured logs are produced.
- Request identifiers are included where applicable.
- Errors include useful diagnostic context.
- Sensitive information is masked or excluded.
- Logging behavior is verified through tests.

**Acceptance Criteria:**
1. Application logs follow a consistent structured format.
2. Logs contain timestamps and severity levels.
3. Relevant request context is included.
4. Errors include useful diagnostic information.
5. Passwords, access tokens, refresh tokens and secrets are never logged.
6. Raw card numbers and CVV information are never logged.
7. Database credentials and sensitive connection strings are excluded.
8. Log levels can be configured by environment.
9. Logs can distinguish application errors from external provider failures.
10. Logging failures do not silently hide critical application errors.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| timestamp | DateTime | Log timestamp |
| level | String | INFO, WARNING, ERROR, etc. |
| logger | String | Logger name |
| message | String | Log message |
| request_id | String | Request correlation |
| method | String | HTTP method |
| path | String | API path |
| status_code | Integer | HTTP response code |
| duration_ms | Decimal/Integer | Request duration |
| user_id | UUID | Optional user reference |
| exception_type | String | Optional exception name |

**Suggested Implementation:**
- `app/core/logging.py`
- Middleware for request correlation and timing.
- Structured JSON logging in deployed environments.

**Dependencies:** US-FOUND-001, US-FOUND-002, US-FOUND-008.

---

### US-FOUND-010: Health-Check Endpoint

**User Story:**

As a developer, I want a health-check endpoint so that application readiness can be monitored.

**Definition of Ready (DoR):**
- Liveness and readiness behavior are defined.
- Required infrastructure dependencies are identified.
- Database verification query is agreed.
- Health response structure is documented.
- Deployment health-check requirements are identified.

**Definition of Done (DoD):**
- Liveness endpoint is implemented.
- Readiness endpoint is implemented.
- Database readiness check is available.
- Appropriate HTTP status codes are returned.
- Health checks are tested.
- Health responses do not expose sensitive configuration or infrastructure details.

**Acceptance Criteria:**
1. Liveness endpoint indicates whether the application process is running.
2. Readiness endpoint indicates whether the application can serve requests.
3. Readiness verifies required dependencies, including PostgreSQL.
4. Database unavailability causes readiness to report an unhealthy state.
5. Liveness does not fail solely because an external dependency is unavailable.
6. Health responses use a consistent structure.
7. Health endpoints do not expose passwords, credentials or connection strings.
8. Health checks return appropriate status codes.
9. Docker or deployment health checks can use the endpoints.

**Required Response Fields:**

| Field | Type | Purpose |
|---|---|---|
| status | String | healthy / unhealthy |
| service | String | Application service name |
| timestamp | DateTime | Health-check time |
| checks | Object | Dependency health results |
| database | String | Database status |
| version | String | Application version |

**Suggested APIs:**

```http
GET /health/live
GET /health/ready
```

**Example Liveness Response:**

```json
{
  "status": "healthy",
  "service": "ecommerce-api",
  "version": "1.0.0"
}
```

**Example Readiness Response:**

```json
{
  "status": "healthy",
  "checks": {
    "database": "healthy"
  }
}
```

**Dependencies:** US-FOUND-002, US-FOUND-003, US-FOUND-005, US-FOUND-007.

---

## 5. Cross-Story Dependencies

| Story | Depends On |
|---|---|
| US-FOUND-001 | None |
| US-FOUND-002 | US-FOUND-001 |
| US-FOUND-003 | US-FOUND-002 |
| US-FOUND-004 | US-FOUND-001, US-FOUND-003 |
| US-FOUND-005 | US-FOUND-002, US-FOUND-003 |
| US-FOUND-006 | US-FOUND-003, US-FOUND-004, US-FOUND-005 |
| US-FOUND-007 | US-FOUND-003, US-FOUND-004, US-FOUND-005 |
| US-FOUND-008 | US-FOUND-001, US-FOUND-002 |
| US-FOUND-009 | US-FOUND-001, US-FOUND-002, US-FOUND-008 |
| US-FOUND-010 | US-FOUND-002, US-FOUND-003, US-FOUND-005, US-FOUND-007 |

## 6. Common Definition of Ready

Before development starts:
- Architecture and responsibilities are agreed.
- Acceptance criteria are reviewed.
- Required packages and versions are identified.
- Configuration and security expectations are documented.
- Database and migration conventions are established.
- Testing requirements are understood.
- Dependencies are identified.

## 7. Common Definition of Done

A story is complete only when:
- Implementation follows agreed conventions.
- Code is reviewed.
- Relevant automated tests pass.
- Configuration and security requirements are satisfied.
- Database changes include migrations where required.
- Documentation is updated.
- No secrets are committed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 8. Review Status

**EPIC-16: Pending User Review**

All 10 stories, project structure, database conventions, implementation recommendations and acceptance criteria are detailed proposals.

The database execution model, configuration strategy, migration policy and health-check requirements should be finalized before feature implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.