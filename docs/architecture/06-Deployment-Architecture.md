# Deployment Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-DA-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices Architecture  
**API Version:** `/api/v1/`  
**Deployment Target:** Local Development and Demonstration  
**Containerization:** Docker and Docker Compose  
**CI Tool:** Jenkins  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the deployment architecture of the E-Commerce Backend API.

This document describes how application components are packaged, configured, deployed, connected, and executed in the local development environment.

It also defines the initial CI pipeline, database deployment, container communication, environment configuration, and future production deployment considerations.

## 1.2 Scope

The Deployment Architecture covers:

- Deployment architecture overview.
- Local development environment.
- Docker container architecture.
- Docker Compose configuration.
- API Gateway deployment.
- Backend microservice deployment.
- Django Admin deployment.
- PostgreSQL deployment.
- Internal networking.
- External integrations.
- Environment configuration.
- Jenkins CI pipeline.
- Testing and build verification.
- Logging and health checks.
- Backup considerations.
- Future production deployment.

## 1.3 Deployment Objectives

The deployment architecture must:

- Support independent backend service containers.
- Support separate PostgreSQL instances for database-owning services.
- Provide internal communication between containers.
- Provide a single customer-facing API entry point.
- Support Django Admin access through protected APIs.
- Support local Razorpay Test Mode integration.
- Support automated testing through Jenkins.
- Support reproducible local development.
- Keep production deployment outside the initial demonstration scope.

---

# 2. Deployment Architecture Overview

## 2.1 Deployment Strategy

The initial deployment uses Docker and Docker Compose.

The application is deployed locally for development, integration testing, and demonstration to the project lead.

Each backend microservice is packaged as an independent Docker container.

Each database-owning service uses a separate PostgreSQL container.

The API Gateway exposes the customer-facing API entry point.

The Django Admin Portal communicates with backend services through protected APIs.

## 2.2 Deployment Components

The deployment environment includes:

### Application Components

- FastAPI API Gateway.
- Authentication Service.
- User Service.
- Product Catalog Service.
- Category Service.
- Inventory Service.
- Cart Service.
- Wishlist Service.
- Order Service.
- Payment Service.
- Pricing Service.
- Promotion Service.
- Review Service.
- Return Service.
- Notification Service.
- Django Admin Portal.

### Database Components

- Authentication PostgreSQL.
- User PostgreSQL.
- Product PostgreSQL.
- Category PostgreSQL.
- Inventory PostgreSQL.
- Cart PostgreSQL.
- Wishlist PostgreSQL.
- Order PostgreSQL.
- Payment PostgreSQL.
- Pricing PostgreSQL.
- Promotion PostgreSQL.
- Review PostgreSQL.
- Return PostgreSQL.
- Notification PostgreSQL.

### Infrastructure Components

- Docker.
- Docker Compose.
- Jenkins.
- Git.
- GitHub.
- Local storage.
- External integration configuration.

---

# 3. High-Level Deployment Architecture Diagram

```mermaid
flowchart TB
    Customer[Customer]
    Admin[Administrator]
    Developer[Developer]

    subgraph Host["Local Development Machine"]
        subgraph Docker["Docker Environment"]
            Gateway[FastAPI API Gateway]

            subgraph Services["Microservice Containers"]
                Auth[Authentication Service]
                User[User Service]
                Product[Product Catalog Service]
                Category[Category Service]
                Inventory[Inventory Service]
                Cart[Cart Service]
                Wishlist[Wishlist Service]
                Order[Order Service]
                Payment[Payment Service]
                Pricing[Pricing Service]
                Promotion[Promotion Service]
                Review[Review Service]
                Return[Return Service]
                Notification[Notification Service]
            end

            Django[Django Admin Portal]

            subgraph Databases["PostgreSQL Containers"]
                AuthDB[(Authentication DB)]
                UserDB[(User DB)]
                ProductDB[(Product DB)]
                CategoryDB[(Category DB)]
                InventoryDB[(Inventory DB)]
                CartDB[(Cart DB)]
                WishlistDB[(Wishlist DB)]
                OrderDB[(Order DB)]
                PaymentDB[(Payment DB)]
                PricingDB[(Pricing DB)]
                PromotionDB[(Promotion DB)]
                ReviewDB[(Review DB)]
                ReturnDB[(Return DB)]
                NotificationDB[(Notification DB)]
            end
        end

        Jenkins[Jenkins CI]
        Git[Git Repository]
    end

    Razorpay[Razorpay Test Mode]
    Email[Email Testing Provider]

    Customer --> Gateway
    Admin --> Django
    Django --> Gateway

    Developer --> Git
    Git --> Jenkins
    Jenkins --> Docker

    Gateway --> Services
    Django --> Gateway

    Auth --> AuthDB
    User --> UserDB
    Product --> ProductDB
    Category --> CategoryDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Order --> OrderDB
    Payment --> PaymentDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Review --> ReviewDB
    Return --> ReturnDB
    Notification --> NotificationDB

    Payment --> Razorpay
    Notification --> Email
```

---

# 4. Local Development Deployment Architecture

## 4.1 Development Environment

The initial environment is designed for local development and project demonstration.

The developer runs the application components using Docker Compose.

The customer-facing API is exposed through the API Gateway.

The Django Admin Portal is exposed through its configured local port.

PostgreSQL containers are connected through internal Docker networks.

## 4.2 Development Environment Components

- Developer workstation.
- Git repository.
- Docker Engine.
- Docker Compose.
- FastAPI services.
- Django Admin.
- PostgreSQL containers.
- Jenkins.
- External test integrations.

## 4.3 Local Access

Example local endpoints:

- API Gateway: `http://localhost:8000`
- FastAPI Swagger Documentation: `http://localhost:8000/docs`
- Django Admin Portal: `http://localhost:8001/admin`
- Jenkins: `http://localhost:8080`

These are proposed development port assignments and can be adjusted to avoid conflicts.

---

# 5. Docker Container Architecture

## 5.1 Containerization Strategy

Each backend microservice runs inside its own Docker container.

The API Gateway runs as a separate container.

Django Admin runs as a separate container.

Each database-owning service runs with its own PostgreSQL container.

## 5.2 Container Responsibilities

### API Gateway Container

- Run FastAPI application.
- Route incoming API requests.
- Apply gateway security controls.
- Communicate with backend services.

### Backend Service Containers

- Run the corresponding FastAPI service.
- Execute business logic.
- Validate request and response data.
- Communicate with other services.
- Connect to their own PostgreSQL instance.

### Django Admin Container

- Run Django application.
- Provide administrative interface.
- Communicate with protected backend APIs.

### PostgreSQL Containers

- Store service-specific data.
- Maintain independent database state.
- Support service-specific migrations and backups.

### Jenkins Container

- Run CI pipelines.
- Execute automated tests.
- Build and verify application components.

---

# 6. Docker Compose Architecture

## 6.1 Purpose

Docker Compose is used to define and manage the local multi-container environment.

It simplifies:

- Container creation.
- Service startup.
- Service shutdown.
- Internal networking.
- Environment configuration.
- Database dependencies.
- Persistent volumes.

## 6.2 Docker Compose Services

The Docker Compose configuration will define:

- API Gateway.
- Backend microservices.
- Django Admin.
- PostgreSQL instances.
- Jenkins, if managed within the local Compose environment.

## 6.3 Docker Compose Configuration Example

The following is a conceptual configuration for the gateway, one backend service, and its database. The remaining services and databases should follow the same pattern.

```yaml
services:
  api-gateway:
    build:
      context: ./api_gateway
    container_name: ecommerce-api-gateway
    ports:
      - "8000:8000"
    environment:
      APP_ENV: development
      AUTH_SERVICE_URL: http://auth-service:8000
      ORDER_SERVICE_URL: http://order-service:8000
    depends_on:
      - auth-service
    networks:
      - ecommerce-network

  auth-service:
    build:
      context: ./services/auth_service
    container_name: ecommerce-auth-service
    environment:
      APP_ENV: development
      DATABASE_URL: ${AUTH_DATABASE_URL}
    depends_on:
      auth-db:
        condition: service_healthy
    networks:
      - ecommerce-network

  auth-db:
    image: postgres:18
    container_name: ecommerce-auth-db
    environment:
      POSTGRES_DB: auth_db
      POSTGRES_USER: auth_user
      POSTGRES_PASSWORD: ${AUTH_DB_PASSWORD}
    volumes:
      - auth-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U auth_user -d auth_db"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - ecommerce-network

networks:
  ecommerce-network:
    driver: bridge

volumes:
  auth-db-data:
```

This example is not the complete project Compose file.

Before using it, configure the actual service names, build contexts, ports, database URLs, credentials, and health checks consistently with the repository.

---

# 7. Database Deployment Architecture

## 7.1 Database Strategy

PostgreSQL is the primary database technology.

Each database-owning microservice uses its own PostgreSQL instance.

## 7.2 Database Containers

The initial architecture includes separate instances for:

- Authentication DB.
- User DB.
- Product DB.
- Category DB.
- Inventory DB.
- Cart DB.
- Wishlist DB.
- Order DB.
- Payment DB.
- Pricing DB.
- Promotion DB.
- Review DB.
- Return DB.
- Notification DB.

## 7.3 Database Deployment Rules

- Each service owns its database.
- Database containers use persistent Docker volumes.
- Database credentials are configured through environment variables.
- Database ports should not be publicly exposed.
- Only authorized services should connect to a database.
- Database health checks should be configured.
- Alembic migrations must run for the appropriate service database.
- Backups must be considered for persistent data.

## 7.4 Database Migration Deployment

Each database-owning service maintains its own Alembic migration history.

A service migration should be executed against the database owned by that service.

Migration execution must be controlled and verified before application changes depend on the new schema.

---

# 8. Docker Network Architecture

## 8.1 Network Strategy

Docker networks provide communication between application containers.

Customer-facing traffic enters through the API Gateway.

Backend service containers communicate over internal Docker networking.

Database containers should not be directly exposed to customer-facing networks.

## 8.2 Network Communication Rules

- API Gateway communicates with backend services.
- Django Admin communicates with protected APIs.
- Backend services communicate through HTTP.
- Each service connects to its own PostgreSQL container.
- External integrations use configured outbound connections.
- Database ports remain internal unless local administrative access is specifically required.

## 8.3 Network Diagram

```mermaid
flowchart TB
    Client[Customer Browser]
    Admin[Administrator Browser]

    subgraph PublicAccess["Exposed Local Application Ports"]
        Gateway[API Gateway :8000]
        Django[Django Admin :8001]
        Jenkins[Jenkins :8080]
    end

    subgraph InternalNetwork["Docker Internal Network"]
        Auth[Authentication Service]
        User[User Service]
        Product[Product Service]
        Inventory[Inventory Service]
        Cart[Cart Service]
        Order[Order Service]
        Payment[Payment Service]

        AuthDB[(Authentication DB)]
        UserDB[(User DB)]
        ProductDB[(Product DB)]
        InventoryDB[(Inventory DB)]
        CartDB[(Cart DB)]
        OrderDB[(Order DB)]
        PaymentDB[(Payment DB)]
    end

    Client --> Gateway
    Admin --> Django
    Django --> Gateway

    Gateway --> Auth
    Gateway --> User
    Gateway --> Product
    Gateway --> Inventory
    Gateway --> Cart
    Gateway --> Order
    Gateway --> Payment

    Auth --> AuthDB
    User --> UserDB
    Product --> ProductDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Order --> OrderDB
    Payment --> PaymentDB
```

---

# 9. Django Admin Deployment

## 9.1 Deployment Strategy

Django Admin is deployed as an independent application container.

It communicates with backend services through protected APIs.

## 9.2 Responsibilities

- Run Django application.
- Provide administrator login.
- Provide business management interfaces.
- Call the FastAPI API Gateway.
- Display service responses.
- Enforce administrative access policies.

## 9.3 Deployment Rules

- Django configuration must use environment variables.
- Django secret key must not be committed to GitHub.
- Production mode must disable debug settings.
- Administrative endpoints must be protected.
- Django Admin must not directly access service-owned databases.
- API communication must use configured service endpoints.

---

# 10. External Integration Deployment

## 10.1 Razorpay

The Payment Service communicates with Razorpay.

Initial environment:

- Razorpay Standard Checkout.
- Test Mode.
- INR.
- Credit Card and Debit Card only.
- Automatic Capture configuration.
- Webhook integration.

Provider credentials must be configured through environment variables or approved secret storage.

## 10.2 Email Integration

The Notification Service communicates with the selected email testing provider.

Responsibilities:

- Order notifications.
- Payment notifications.
- Refund notifications.
- Return notifications.

## 10.3 Shipping Integration

The relevant backend service communicates with the selected shipping simulator or provider.

The provider choice and configuration remain pending.

---

# 11. Environment Configuration

## 11.1 Environment Types

The initial project uses the following environment categories:

### Local Development

Used for active development and debugging.

### Testing

Used for automated tests and integration tests.

### Demonstration

Used for the project lead demonstration.

### Production

Deferred until the initial project demonstration and lead approval.

## 11.2 Environment Variables

Example configuration:

```env
APP_ENV=development
DEBUG=true

API_GATEWAY_PORT=8000
DJANGO_ADMIN_PORT=8001

JWT_SECRET_KEY=

AUTH_DATABASE_URL=
USER_DATABASE_URL=
PRODUCT_DATABASE_URL=
ORDER_DATABASE_URL=
PAYMENT_DATABASE_URL=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

EMAIL_PROVIDER_API_KEY=
```

The complete configuration must include all service-specific database URLs and integration settings.

## 11.3 Configuration Rules

- Keep secrets outside source code.
- Maintain `.env.example`.
- Exclude `.env` from Git.
- Use separate configurations for development and testing.
- Never reuse real production credentials in local development.
- Validate required configuration during application startup.

---

# 12. Jenkins CI Architecture

## 12.1 Purpose

Jenkins is used to automate the initial continuous integration workflow.

The CI pipeline verifies the codebase and executes automated tests.

## 12.2 CI Pipeline Stages

1. Source code checkout.
2. Dependency installation.
3. Code formatting and linting.
4. Static checks.
5. Unit testing.
6. Integration testing where configured.
7. Docker image build verification.
8. Test report generation.
9. Pipeline result reporting.

## 12.3 Jenkins Pipeline Diagram

```mermaid
flowchart TD
    A([Developer Pushes Code]) --> B[GitHub Repository]
    B --> C[Jenkins Pipeline Trigger]
    C --> D[Checkout Source Code]
    D --> E[Install Dependencies]
    E --> F[Run Code Quality Checks]
    F --> G{Quality Checks Passed?}

    G -- No --> H[Mark Pipeline Failed]
    H --> Z([End])

    G -- Yes --> I[Run Unit Tests]
    I --> J{Unit Tests Passed?}

    J -- No --> K[Publish Test Results]
    K --> Z

    J -- Yes --> L[Run Integration Tests]
    L --> M{Integration Tests Passed?}

    M -- No --> N[Publish Failure Results]
    N --> Z

    M -- Yes --> O[Build Docker Images]
    O --> P{Build Successful?}

    P -- No --> Q[Mark Build Failed]
    Q --> Z

    P -- Yes --> R[Publish Build and Test Reports]
    R --> S[Mark Pipeline Successful]
    S --> Z
```

## 12.4 CI Security

- Store credentials in Jenkins credential management.
- Do not expose secrets in pipeline logs.
- Restrict Jenkins administrator access.
- Use protected repository branches where appropriate.
- Restrict pipeline permissions.
- Avoid executing untrusted code with privileged deployment credentials.

## 12.5 Initial Pipeline Scope

The initial Jenkins pipeline focuses on build and test verification.

Production deployment automation is deferred.

---

# 13. Application Startup and Deployment Workflow

## 13.1 Initial Setup

1. Clone the project repository.
2. Configure local environment variables.
3. Build Docker images.
4. Start PostgreSQL containers.
5. Verify database health.
6. Execute service-specific Alembic migrations.
7. Start backend service containers.
8. Start API Gateway.
9. Start Django Admin.
10. Verify application health endpoints.
11. Execute API and integration tests.
12. Verify external test integrations.

## 13.2 Startup Workflow Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Clone Git Repository]
    B --> C[Configure Environment]
    C --> D[Build Docker Images]
    D --> E[Start PostgreSQL Containers]
    E --> F[Check Database Health]
    F --> G{Databases Healthy?}

    G -- No --> H[Inspect Database Logs]
    H --> Z([Stop])

    G -- Yes --> I[Run Alembic Migrations]
    I --> J{Migrations Successful?}

    J -- No --> K[Resolve Migration Errors]
    K --> Z

    J -- Yes --> L[Start Backend Services]
    L --> M[Start API Gateway]
    M --> N[Start Django Admin]
    N --> O[Run Health Checks]
    O --> P{Services Healthy?}

    P -- No --> Q[Inspect Service Logs]
    Q --> Z

    P -- Yes --> R[Run Integration Tests]
    R --> S[Verify Demo Workflows]
    S --> T([Ready for Demonstration])
```

---

# 14. Health Checks and Monitoring

## 14.1 Application Health Checks

Each service should expose an appropriate health endpoint.

Example:

`GET /health`

The health endpoint should indicate whether the application is running.

A separate readiness check should verify whether the service can safely accept requests, including required database connectivity.

## 14.2 Database Health Checks

PostgreSQL containers should use database readiness checks.

## 14.3 Logging

Each container should write application logs to standard output and standard error.

Docker logs can be used during local debugging.

## 14.4 Monitoring Requirements

Initial monitoring includes:

- Container status.
- Service health.
- Database availability.
- Application errors.
- Jenkins build results.
- Payment reconciliation results.

Advanced centralized monitoring is a future enhancement.

---

# 15. Data Persistence and Backup

## 15.1 Persistent Storage

PostgreSQL data must use Docker volumes.

Container recreation must not unintentionally delete database records.

## 15.2 Backup Strategy

For the local demonstration environment:

- Take database backups before major schema changes.
- Maintain a recoverable copy of important demo data.
- Verify backup restoration when required.
- Protect backup files from unauthorized access.

## 15.3 Production Considerations

Production deployment must include:

- Scheduled backups.
- Backup encryption.
- Retention policy.
- Restore testing.
- Disaster recovery planning.
- Database monitoring.

Production backup values and retention periods remain pending.

---

# 16. Resource Management

## 16.1 Local Resource Considerations

The selected architecture uses multiple microservices and separate PostgreSQL instances.

This can consume significant local memory, CPU, and disk resources.

## 16.2 Resource Management Strategy

- Start only the required service groups during development.
- Use Docker Compose profiles where appropriate.
- Monitor container resource usage.
- Avoid unnecessary duplicate containers.
- Use health checks to control startup dependencies.
- Stop unused services when not required.
- Keep database volumes persistent.

## 16.3 Deployment Staging

The architecture may be implemented and demonstrated in controlled stages.

The service boundaries and separate database ownership remain unchanged, even when not all containers are running simultaneously.

---

# 17. Production Deployment Architecture

## 17.1 Scope

Production deployment is not part of the initial lead demonstration.

The production architecture will be designed after the local implementation, testing, and lead approval.

## 17.2 Future Production Components

Potential production components include:

- Cloud infrastructure.
- HTTPS load balancer or reverse proxy.
- API Gateway deployment.
- Independently deployed microservices.
- Managed PostgreSQL instances or secured database infrastructure.
- Centralized secrets management.
- Secure object storage.
- Centralized logging and monitoring.
- Automated backup and recovery.
- CI/CD deployment pipeline.
- Production payment credentials.
- Production email and shipping integrations.

## 17.3 Production Deployment Principles

- Use HTTPS.
- Restrict network access.
- Separate environments.
- Protect production credentials.
- Use controlled database migrations.
- Configure backups.
- Monitor application health.
- Maintain rollback procedures.
- Apply least-privilege access.
- Test deployment procedures before release.

No specific cloud provider or production hosting platform is selected in this document.

---

# 18. Deployment Architecture Constraints

The initial deployment follows these decisions:

- Local development and demonstration first.
- Docker containerization.
- Docker Compose orchestration.
- FastAPI API Gateway.
- Independent FastAPI service containers.
- Separate PostgreSQL instances for database-owning services.
- Independent Django Admin container.
- Internal Docker networking.
- Jenkins CI pipeline.
- Razorpay Test Mode.
- Local file storage.
- Production deployment deferred.
- No message broker initially.

---

# 19. Deployment Acceptance Criteria

The Deployment Architecture is ready for approval when:

- Deployment components are identified.
- Docker container responsibilities are documented.
- Docker Compose strategy is documented.
- Database deployment is defined.
- Internal networking is defined.
- Django Admin deployment is documented.
- External integrations are identified.
- Environment configuration is documented.
- Jenkins CI stages are defined.
- Startup workflow is documented.
- Health checks are defined.
- Data persistence is addressed.
- Local resource considerations are documented.
- Production deployment is clearly identified as future scope.
- Deployment design is consistent with approved architecture decisions.

---

# 20. Document Approval

**Document ID:** EC-DA-001  
**Document Name:** Deployment Architecture Document  
**Version:** 1.0  
**Status:** Draft for Review  

**Prepared By:** Project Development Team  

**Reviewed By:** Pending  

**Approved By:** Pending  

**Approval Date:** Pending  

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.