# TECHNOLOGY STACK
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-TS-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Draft – Pending Technical Review |

---

## 1. Purpose

This document defines the technologies selected for the E-Commerce Backend API and describes their intended responsibilities.

It also defines the application architecture and integration boundaries.

## 2. Technology Stack Summary

| Layer | Technology | Responsibility |
|---|---|---|
| Programming Language | Python | Main backend development |
| API Framework | FastAPI | REST API implementation |
| Validation | Pydantic v2 | Request and response validation |
| Relational Database | PostgreSQL | Persistent application data |
| Database Driver | Psycopg 3 | PostgreSQL connectivity |
| ORM | SQLAlchemy 2.x | Database models and queries |
| Migration Tool | Alembic | Database schema versioning |
| Admin Framework | Django | Internal administration portal |
| API Standard | REST | Client-server communication |
| Testing | Pytest | Automated testing |
| HTTP Test Client | HTTPX | API testing |
| Containerization | Docker | Repeatable local environments |
| Multi-container Management | Docker Compose | Local service orchestration |
| CI/CD | Jenkins | Automated build and test workflow |
| Version Control | Git | Source code history |
| Repository Hosting | GitHub | Remote source repository |
| API Documentation | OpenAPI / Swagger UI | API contract documentation |
| Code Quality | Ruff | Linting and formatting |
| Type Checking | Mypy or Pyright | Static type analysis |
| Security Checks | Bandit and dependency audit tooling | Static security and dependency checks |

Exact package versions will be pinned in project dependency configuration when development setup begins.

## 3. Programming Language – Python

Python will be used for backend development.

Responsibilities:
- Business logic.
- API implementation.
- Database interaction.
- Integration handling.
- Validation and processing.
- Automated tests.
- Background tasks where required.

Engineering conventions:
- Type hints.
- Modular packages.
- Reusable functions and classes.
- Clear exception handling.
- PEP 8-compatible style.
- Dependency management.
- Structured logging.

## 4. API Framework – FastAPI

FastAPI will be the primary application framework.

Responsibilities:
- REST endpoint creation.
- HTTP request handling.
- Dependency injection.
- Authentication integration.
- API validation.
- OpenAPI generation.
- Error handling.
- Middleware.

API versioning:

`/api/v1/`

Example endpoint groups:

- `/api/v1/auth`
- `/api/v1/users`
- `/api/v1/products`
- `/api/v1/categories`
- `/api/v1/cart`
- `/api/v1/orders`
- `/api/v1/payments`

## 5. Validation – Pydantic v2

Pydantic will define validated data contracts.

Responsibilities:
- Request validation.
- Response serialization.
- Type validation.
- Custom field validation.
- Configuration validation where applicable.
- Consistent data transfer objects.

Database ORM models and API schemas will remain separate.

## 6. Database – PostgreSQL

PostgreSQL will store the application's relational data.

Expected data areas:

- Users and roles.
- Customer profiles and addresses.
- Products and variants.
- Categories.
- Inventory and stock movements.
- Carts and cart items.
- Wishlists.
- Orders and order items.
- Payments and refunds.
- Coupons and redemptions.
- Reviews and ratings.
- Notifications.
- Audit records.

Database engineering standards:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Appropriate indexes.
- Transactions.
- Row-level locking where required.
- Migration-based schema changes.
- Backup and restore validation for local data.

## 7. Database Access – SQLAlchemy 2.x

SQLAlchemy will provide ORM and SQL query functionality.

Responsibilities:

- Declarative database models.
- Relationship mapping.
- Query construction.
- Transaction handling.
- Session management.
- Repository implementation.

The project will maintain a separate service layer for business logic.

## 8. PostgreSQL Driver – Psycopg 3

Psycopg 3 will provide PostgreSQL connectivity through the SQLAlchemy PostgreSQL dialect.

The final synchronous or asynchronous database access strategy will be documented before implementation.

## 9. Database Migration – Alembic

Alembic will manage database schema changes.

Responsibilities:

- Initial schema creation.
- Incremental migrations.
- Schema version history.
- Upgrade and downgrade operations.
- Migration review.

Production-style migrations will be used instead of relying on automatic table creation at application startup.

## 10. Django Administration Portal

Django will provide the internal administration interface.

Responsibilities:

- Staff-facing user interface.
- Administrative navigation.
- Role-aware UI access.
- Business operation screens.
- Reporting presentation.

Architecture rule:

Django will call protected FastAPI endpoints for core business operations. It must not duplicate core business rules or independently write business records through a separate implementation path.

## 11. REST API Design

API conventions:

- Resource-oriented URLs.
- Correct HTTP methods.
- Standard HTTP status codes.
- Request validation.
- Consistent error response format.
- Pagination and filtering.
- Versioning.
- OpenAPI documentation.

Example:

`GET /api/v1/products`

`POST /api/v1/cart/items`

`POST /api/v1/orders`

## 12. Testing Stack

### Pytest

Primary test framework for:
- Unit tests.
- Service tests.
- Repository tests.
- API tests.
- Integration tests.
- Regression tests.

### HTTPX

HTTP client for API testing.

### PostgreSQL Test Database

Database integration tests should use PostgreSQL-compatible behavior rather than relying only on SQLite.

### Additional Tools

- Coverage reporting.
- Ruff.
- Mypy or Pyright.
- Bandit.
- Dependency vulnerability auditing.
- Locust or k6 for performance tests, subject to final selection.

## 13. Docker and Docker Compose

Docker will package application services.

Expected local services:

- FastAPI.
- Django.
- PostgreSQL.
- Background worker, if required.
- Optional local reverse proxy.

Docker Compose will coordinate local service execution and networking.

Persistent volumes will protect local database data across container restarts.

## 14. Jenkins CI/CD

Jenkins will automate agreed quality workflows.

Initial pipeline stages:

1. GitHub checkout.
2. Dependency installation.
3. Static checks.
4. Unit tests.
5. Integration tests.
6. Coverage reporting.
7. Docker image build.
8. Build result reporting.

Production deployment stages are deferred until approval.

## 15. Git and GitHub

Git will manage source history.

GitHub will host the project repository.

Expected practices:

- Meaningful commits.
- Feature branches where appropriate.
- Pull-request review if collaboration requires it.
- No secrets in Git.
- Documentation versioning.
- Approved baseline tags where appropriate.

## 16. Architecture Summary

Request flow:

Client → FastAPI Router → Dependencies → Pydantic Schema → Service → Repository → SQLAlchemy → Psycopg 3 → PostgreSQL

Admin flow:

Staff User → Django Admin Portal → Protected FastAPI API → Service Layer → Repository → PostgreSQL

## 17. Technology Selection Principles

Technology choices should be evaluated based on:

- Maintainability.
- Security.
- Reliability.
- Compatibility.
- Testability.
- Documentation quality.
- Local development support.
- Suitability for the agreed scope.

## 18. Pending Technical Decisions

- SQLAlchemy synchronous or asynchronous configuration.
- Final Python and dependency versions.
- Payment provider.
- Email provider.
- Shipping integration.
- Background task/worker technology.
- Jenkins hosting approach.
- Performance testing tool.
- Production technology decisions, deferred until lead approval.

**Document Status:** Draft – Pending Technical Review