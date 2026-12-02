# Docker Setup Documentation
## E-Commerce Backend API – Online Shopping Management System

**Document ID:** EC-DS-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Project ID:** EC-001  
**Containerization:** Docker  
**Orchestration:** Docker Compose  
**Architecture:** Microservices  
**Deployment Target:** Local Development and Demonstration

---

# 1. Document Purpose

This document defines the Docker setup and containerization strategy for the E-Commerce Backend API.

It describes how application services, the Django Admin Portal, and PostgreSQL database instances will be packaged and executed using Docker.

Docker Compose will manage the local multi-container environment.

The document covers:

- Docker installation and configuration.
- Dockerfile standards.
- FastAPI service containerization.
- Django Admin containerization.
- PostgreSQL containerization.
- Docker Compose configuration.
- Container networking.
- Persistent storage.
- Environment configuration.
- Health checks.
- Database migrations.
- Container startup and shutdown.
- Logging and troubleshooting.

# 2. Docker Architecture Overview

Docker provides an isolated runtime environment for each application component.

Each container runs an application or supporting infrastructure component.

Docker Compose manages the containers, networks, volumes, and service dependencies.

## 2.1 Main Containers

| Container | Responsibility |
|---|---|
| API Gateway | Routes external API requests |
| Authentication Service | Authentication and authorization |
| User Service | Customer and address management |
| Catalog Service | Product and category management |
| Inventory Service | Stock management |
| Cart Service | Shopping cart management |
| Wishlist Service | Wishlist management |
| Order Service | Order management |
| Payment Service | Payment operations |
| Pricing Service | Pricing, GST and shipping |
| Promotion Service | Coupons and discounts |
| Review Service | Reviews and ratings |
| Return Service | Returns and refunds |
| Notification Service | Notifications and email |
| Django Admin | Administrative portal |
| PostgreSQL Containers | Persistent service-owned databases |
| Jenkins | CI pipeline execution |

The actual list of containers will follow the approved service boundaries and deployment phases.

# 3. Docker Installation and Prerequisites

## 3.1 Required Software

| Software | Purpose |
|---|---|
| Docker Desktop | Docker runtime on macOS |
| Docker Engine | Container execution |
| Docker CLI | Container management commands |
| Docker Compose | Multi-container orchestration |
| Visual Studio Code | Project development |
| Git | Source control |

## 3.2 Installation Verification

Verify Docker installation:

```bash
docker --version
```

Verify Docker Compose:

```bash
docker compose version
```

Verify Docker is running:

```bash
docker info
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

List Docker images:

```bash
docker images
```

Docker Desktop must be running before executing container commands.

# 4. Dockerfile Standards

Each independently containerized application service should have an appropriate Dockerfile.

A Dockerfile defines:

- Base image.
- Working directory.
- Dependency installation.
- Source code copying.
- Environment configuration.
- Exposed application port.
- Application startup command.

## 4.1 Dockerfile Best Practices

1. Use an official Python base image.
2. Pin application dependencies.
3. Use a consistent Python version across compatible services.
4. Avoid installing unnecessary system packages.
5. Use a non-root application user where practical.
6. Avoid copying local virtual environments into images.
7. Use `.dockerignore`.
8. Do not copy secret-bearing `.env` files into images.
9. Keep images reasonably small.
10. Use explicit startup commands.
11. Ensure application processes receive termination signals correctly.
12. Prefer reproducible builds.

## 4.2 Example FastAPI Dockerfile

The following is a template. The final paths and dependency installation commands must match the approved monorepo structure.

```dockerfile
FROM python:3.13-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The module path `app.main:app` is an example. Each service must use its actual application entry point.

## 4.3 Example `.dockerignore`

```text
.git
.gitignore
.env
.env.*
!.env.example

__pycache__
*.py[cod]
.pytest_cache
.mypy_cache
.ruff_cache

.venv
venv
virtualenv

.coverage
htmlcov

.idea
.vscode

.DS_Store
```

Review the ignore rules against the actual build context so required source files and dependency manifests are not excluded.

# 5. FastAPI Service Containerization

Each FastAPI service must be independently buildable and runnable.

The container should:

- Install the service's dependencies.
- Load its own configuration.
- Connect to its assigned PostgreSQL instance.
- Expose its internal application port.
- Provide a health endpoint.
- Write logs to standard output and standard error.
- Handle graceful shutdown.

## 5.1 Service Configuration

Each service must have its own configuration for:

- Service name.
- Application environment.
- Database connection.
- Internal service URLs.
- JWT verification settings where applicable.
- Logging level.
- External integration credentials where applicable.

## 5.2 Service Communication

Services communicate through synchronous HTTP.

Inside a Docker Compose network, a service should connect to another service using its Compose service name and internal port.

Example:

```text
http://catalog-service:8000
http://inventory-service:8000
http://order-service:8000
```

These are illustrative internal addresses. Actual service names and ports must match the final Compose configuration.

Do not use `localhost` to refer to another container. Inside a container, `localhost` refers to that same container.

# 6. Django Admin Containerization

The Django Admin Portal must run in its own application container.

Responsibilities include:

- Install Django dependencies.
- Load Django settings.
- Connect to approved service APIs.
- Expose the configured admin application port.
- Collect static files as required.
- Support application health verification.

The Django Admin Portal must communicate with backend services through the API Gateway or approved protected service APIs.

It must not directly access other services' PostgreSQL databases.

## 6.1 Example Django Startup Command

```bash
python manage.py runserver 0.0.0.0:8001
```

This command is intended only for local development.

A production deployment must use a production-appropriate WSGI or ASGI application server and separately configured static-file serving.

# 7. PostgreSQL Containerization

Each database-owning service will use a separate PostgreSQL instance, according to the approved architecture decision.

Each database container must have:

- PostgreSQL image.
- Database name.
- Database username.
- Database password supplied securely.
- Persistent volume.
- Internal network access.
- Health check.
- Backup and recovery considerations.

## 7.1 Database Isolation

A service must access only its own database.

For example:

```text
Authentication Service → Authentication Database
User Service           → User Database
Catalog Service        → Catalog Database
Inventory Service      → Inventory Database
Order Service          → Order Database
Payment Service        → Payment Database
```

This illustrates ownership boundaries, not a complete finalized database allocation list.

Services must not directly read or modify another service's database.

## 7.2 Example PostgreSQL Compose Service

```yaml
services:
  catalog-db:
    image: postgres:18
    container_name: ecommerce-catalog-db

    environment:
      POSTGRES_DB: catalog_db
      POSTGRES_USER: catalog_user
      POSTGRES_PASSWORD: ${CATALOG_DB_PASSWORD}

    volumes:
      - catalog_db_data:/var/lib/postgresql

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U catalog_user -d catalog_db"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  catalog_db_data:
```

This is an illustrative service fragment, not the complete project Compose file. The PostgreSQL image major version and volume mount path must be verified against the selected image's official documentation before implementation.

Do not use the example password as a real credential.

# 8. Docker Compose Configuration

Docker Compose will manage the local application environment.

The Compose configuration should define:

- Application services.
- Database services.
- Networks.
- Persistent volumes.
- Environment variables.
- Health checks.
- Service dependencies.
- Port mappings.
- Restart policies where appropriate.

## 8.1 Proposed Compose Structure

```text
infrastructure/
└── docker/
    ├── docker-compose.yml
    ├── docker-compose.override.yml
    ├── .env.example
    │
    ├── gateway/
    │   └── Dockerfile
    │
    ├── services/
    │   ├── authentication/
    │   │   └── Dockerfile
    │   ├── user/
    │   │   └── Dockerfile
    │   ├── catalog/
    │   │   └── Dockerfile
    │   ├── inventory/
    │   │   └── Dockerfile
    │   └── ...
    │
    └── admin_portal/
        └── Dockerfile
```

This is a proposed organization. It must be reconciled with the existing repository structure before implementation. Do not replace existing project folders without reviewing them.

## 8.2 Docker Compose Service Example

```yaml
services:
  api-gateway:
    build:
      context: ../../api_gateway
      dockerfile: Dockerfile

    ports:
      - "8000:8000"

    environment:
      APP_ENV: local

    depends_on:
      catalog-service:
        condition: service_healthy

    networks:
      - ecommerce-network

  catalog-service:
    build:
      context: ../../services/catalog
      dockerfile: Dockerfile

    environment:
      APP_ENV: local
      DATABASE_URL: ${CATALOG_DATABASE_URL}

    depends_on:
      catalog-db:
        condition: service_healthy

    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 15s
      timeout: 5s
      retries: 5

    networks:
      - ecommerce-network

  catalog-db:
    image: postgres:18

    environment:
      POSTGRES_DB: catalog_db
      POSTGRES_USER: catalog_user
      POSTGRES_PASSWORD: ${CATALOG_DB_PASSWORD}

    volumes:
      - catalog_db_data:/var/lib/postgresql

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U catalog_user -d catalog_db"]
      interval: 10s
      timeout: 5s
      retries: 5

    networks:
      - ecommerce-network

networks:
  ecommerce-network:
    driver: bridge

volumes:
  catalog_db_data:
```

This example demonstrates the configuration pattern only. Before implementation, verify build contexts, health endpoint availability, database URL configuration, image version, and persistent-volume paths.

# 9. Docker Networking

Docker networking enables containers to communicate with each other.

## 9.1 Network Strategy

The project will use a dedicated Docker Compose network for application communication.

Expected communication:

- API Gateway to backend services.
- Backend services to their own databases.
- Backend services to other approved internal service APIs.
- Django Admin to the API Gateway or approved protected APIs.
- Jenkins to the required build and test resources.

## 9.2 Network Security

1. Avoid exposing database ports to the host unless local debugging requires it.
2. Do not expose internal service ports unnecessarily.
3. Expose the API Gateway as the main external application entry point.
4. Protect administrative endpoints.
5. Do not treat Docker network membership alone as authentication.
6. Authenticate service-to-service requests where required.
7. Use request timeouts and controlled error handling.

# 10. Docker Volumes and Persistent Storage

Docker volumes provide persistent storage beyond an individual container's lifecycle.

## 10.1 Database Volumes

Each PostgreSQL instance must use a dedicated persistent volume.

Example:

```yaml
volumes:
  authentication_db_data:
  user_db_data:
  catalog_db_data:
  inventory_db_data:
  order_db_data:
  payment_db_data:
```

The complete volume list must match the database-owning services.

## 10.2 File Storage

The initial local deployment may use a persistent local volume or mounted directory for product images and uploaded files.

The storage location must be configurable.

A future production deployment should evaluate object storage or another durable storage service.

## 10.3 Volume Safety

- Do not remove database volumes during normal shutdown.
- Do not use `docker compose down -v` unless intentional database deletion is approved.
- Verify backups before destructive maintenance.
- Test restore procedures before production use.

# 11. Environment Variables

Containers must receive configuration through environment variables or approved secret mechanisms.

Example configuration template:

```env
APP_ENV=local

CATALOG_DB_HOST=catalog-db
CATALOG_DB_PORT=5432
CATALOG_DB_NAME=catalog_db
CATALOG_DB_USER=catalog_user
CATALOG_DB_PASSWORD=replace_with_local_secret

RAZORPAY_KEY_ID=replace_with_test_key
RAZORPAY_KEY_SECRET=replace_with_test_secret
```

Rules:

1. `.env` must not be committed to GitHub.
2. `.env.example` must contain placeholder values only.
3. Secrets must not be included in Docker images.
4. Jenkins must use its Credentials facility for CI secrets.
5. Production secrets must be configured separately.
6. Configuration must be validated when a service starts.

# 12. Database Migrations Using Alembic

Alembic manages SQLAlchemy schema changes.

Migrations must be executed for the correct service-owned database.

## 12.1 Migration Workflow

1. Confirm the target database is healthy.
2. Confirm the correct database URL.
3. Inspect the current migration revision.
4. Generate or review the migration.
5. Execute the migration.
6. Verify the resulting schema.
7. Run database and application tests.

## 12.2 Common Alembic Commands

```bash
alembic current
```

Displays the current migration revision.

```bash
alembic history
```

Displays migration history.

```bash
alembic upgrade head
```

Applies migrations up to the latest revision.

```bash
alembic downgrade -1
```

Downgrades by one revision, only when the migration supports a safe downgrade.

Each service must use its own Alembic configuration and migration history where it owns a separate database schema.

Do not assume one migration command updates all service databases.

# 13. Health Checks and Service Dependencies

A healthy deployment requires more than running containers.

## 13.1 Health Check Types

**Liveness check**

Confirms that the application process is running.

**Readiness check**

Confirms that the application is ready to accept requests and that required dependencies are available.

## 13.2 Database Health

PostgreSQL health checks should verify database readiness using `pg_isready`.

## 13.3 Application Health

Backend services should provide health endpoints.

Example:

```text
GET /health
GET /ready
```

The actual endpoints must be consistent with the API standards and implementation.

## 13.4 Startup Dependencies

Recommended startup sequence:

1. Docker network and volumes.
2. PostgreSQL containers.
3. Database readiness checks.
4. Database migrations.
5. Backend services.
6. API Gateway.
7. Django Admin Portal.
8. Smoke tests.

Compose `depends_on` can control startup ordering and health-based conditions, but it does not replace application-level retry and connection recovery logic.

# 14. Docker Compose Profiles

The project may use Compose profiles to start selected groups of containers.

Proposed profiles:

| Profile | Purpose |
|---|---|
| core | Gateway and essential backend services |
| commerce | Commerce-related services |
| payment | Payment Service and payment dependencies |
| admin | Django Admin Portal |
| ci | Jenkins-related local CI resources |

Profiles are deployment conveniences. They must not change the approved business architecture or service ownership.

The exact profile membership will be finalized after reviewing service dependencies and local resource requirements.

# 15. Docker Commands

## 15.1 Build Images

```bash
docker compose build
```

## 15.2 Start Services

```bash
docker compose up -d
```

## 15.3 Start and Build

```bash
docker compose up --build -d
```

## 15.4 Stop Services

```bash
docker compose stop
```

## 15.5 Stop and Remove Containers

```bash
docker compose down
```

This normally preserves named volumes unless volume removal is explicitly requested.

## 15.6 View Running Containers

```bash
docker compose ps
```

## 15.7 View Logs

```bash
docker compose logs
```

Follow logs:

```bash
docker compose logs -f
```

View one service:

```bash
docker compose logs -f catalog-service
```

## 15.8 Restart a Service

```bash
docker compose restart catalog-service
```

## 15.9 Execute a Command in a Container

```bash
docker compose exec catalog-service sh
```

The shell may differ depending on the selected image.

## 15.10 Validate Compose Configuration

```bash
docker compose config
```

Review the resolved configuration before starting the deployment. Avoid sharing its output if it contains resolved secrets.

# 16. Container Logging

Application containers should write logs to standard output and standard error.

Docker can collect these logs.

Example:

```bash
docker logs -f ecommerce-catalog-service
```

The logging strategy must support:

- Application startup.
- Application shutdown.
- API errors.
- Database connection errors.
- Internal HTTP communication errors.
- Migration failures.
- Payment integration events.
- Health check failures.

Logs must not contain passwords, access tokens, card data, CVV, PIN or OTP.

# 17. Docker Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Container exits immediately | Application startup error | Inspect container logs |
| Database connection refused | Database not ready or wrong host | Check database health and connection settings |
| Port already allocated | Another process uses the port | Check port usage and adjust the local mapping |
| Image build fails | Invalid Dockerfile or dependency error | Inspect build output |
| Environment variable missing | Incorrect configuration | Verify the environment template and supplied variables |
| Service cannot reach another service | Incorrect service name or network | Verify Compose network and service DNS |
| Migration fails | Incorrect database URL or schema conflict | Inspect migration and database state |
| Container restarts repeatedly | Application crash or failed health check | Inspect logs and health status |
| Data disappears | Incorrect volume configuration or deletion | Verify volume mappings and backup state |

Useful commands:

```bash
docker compose ps
docker compose logs -f
docker inspect <container_name>
docker volume ls
docker network ls
docker system df
```

Avoid running Docker cleanup commands that delete persistent data unless the consequences are understood.

# 18. Docker Security Best Practices

1. Use trusted base images.
2. Keep base images and dependencies updated.
3. Avoid running containers as root where practical.
4. Do not include secrets in images.
5. Restrict exposed ports.
6. Use isolated application networks.
7. Use separate database credentials.
8. Avoid unnecessary Linux capabilities.
9. Keep `.dockerignore` updated.
10. Scan images and dependencies as part of future security hardening.
11. Keep database volumes protected.
12. Do not assume that container isolation replaces application authentication and authorization.

# 19. Docker Acceptance Criteria

The Docker setup will be considered ready for local demonstration when:

1. Docker installation is verified.
2. Docker Compose configuration is valid.
3. Required Dockerfiles are available.
4. Required application images build successfully.
5. PostgreSQL containers start successfully.
6. Persistent database volumes work correctly.
7. Database health checks pass.
8. Required database migrations execute successfully.
9. FastAPI service containers start successfully.
10. API Gateway can communicate with required services.
11. Django Admin Portal starts successfully.
12. Service-to-service communication works.
13. Environment configuration is loaded correctly.
14. Application logs are accessible.
15. Containers can be stopped and restarted safely.
16. Database data remains available after normal container restarts.
17. Smoke tests pass.

# 20. Related Documentation

- Deployment Guide.
- Deployment Architecture.
- Infrastructure Architecture.
- System Architecture Overview.
- High-Level Architecture.
- Low-Level Design.
- Component Architecture.
- Security Architecture.
- Database Architecture Overview.
- Database Schema Design.
- API Standards.
- Jenkins Pipeline Documentation.

# 21. Document Approval

| Field | Value |
|---|---|
| Document ID | EC-DS-001 |
| Version | 1.0 |
| Status | Draft for Review |
| Project | E-Commerce Backend API |
| Prepared For | Local Deployment |
| Review Required | Yes |
| Approval Required | Yes |
| Implementation Status | Not Started |
| Production Deployment | Deferred |

**End of Document**