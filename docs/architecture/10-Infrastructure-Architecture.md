# Infrastructure Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-IA-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices Architecture  
**Repository Strategy:** Monorepo  
**Containerization:** Docker  
**Container Orchestration:** Docker Compose  
**CI Tool:** Jenkins  
**Database:** PostgreSQL  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define the infrastructure architecture of the E-Commerce Backend API.

It describes the infrastructure components required to develop, run, test, integrate, and demonstrate the application.

The document identifies the responsibilities of infrastructure components and explains how they interact with application services.

## 1.2 Scope

This document covers:

- Development infrastructure.
- Docker architecture.
- Docker Compose configuration.
- Container management.
- Container networking.
- PostgreSQL infrastructure.
- Database persistence.
- Jenkins infrastructure.
- Git and GitHub integration.
- Environment configuration.
- Application configuration.
- File and image storage.
- Logging and monitoring.
- Backup and recovery.
- Resource management.
- Future production infrastructure.

## 1.3 Infrastructure Objectives

The infrastructure must:

- Support independent microservice execution.
- Support separate PostgreSQL instances.
- Provide reliable internal communication.
- Support local development and integration testing.
- Support automated testing through Jenkins.
- Maintain persistent database storage.
- Protect application secrets.
- Support reproducible development environments.
- Provide a controlled environment for the December 31 demonstration.

---

# 2. Infrastructure Architecture Overview

## 2.1 Infrastructure Components

The infrastructure consists of the following major components.

### Development Infrastructure

- Developer workstation.
- macOS environment.
- Python runtime.
- Git.
- GitHub.
- VS Code.
- Docker Engine.
- Docker Compose.

### Application Infrastructure

- FastAPI API Gateway.
- FastAPI backend microservices.
- Django Admin Portal.
- HTTPX inter-service communication.

### Database Infrastructure

- PostgreSQL instances.
- Docker volumes.
- Alembic migrations.
- Database health checks.

### CI Infrastructure

- Jenkins.
- GitHub repository integration.
- Automated test execution.
- Docker image build verification.

### External Infrastructure

- Razorpay Test Mode.
- Email testing provider.
- Shipping simulator or provider.

---

# 3. High-Level Infrastructure Architecture Diagram

```mermaid
flowchart TB
    Developer[Developer Workstation]

    subgraph Development["Development Environment"]
        VSCode[VS Code]
        Git[Git]
        GitHub[GitHub Repository]
        Python[Python Runtime]
    end

    subgraph ContainerInfrastructure["Docker Infrastructure"]
        Compose[Docker Compose]

        subgraph ApplicationContainers["Application Containers"]
            Gateway[FastAPI API Gateway]
            Services[Backend Microservices]
            Django[Django Admin Portal]
        end

        subgraph DatabaseContainers["Database Containers"]
            PostgreSQL[Separate PostgreSQL Instances]
        end

        subgraph Storage["Persistent Storage"]
            Volumes[Docker Volumes]
            LocalFiles[Local File Storage]
        end

        Network[Docker Internal Network]
    end

    subgraph CICD["CI Infrastructure"]
        Jenkins[Jenkins]
        Tests[Automated Tests]
        ImageBuild[Docker Image Build]
    end

    subgraph External["External Integrations"]
        Razorpay[Razorpay Test Mode]
        Email[Email Testing Provider]
        Shipping[Shipping Provider or Simulator]
    end

    Developer --> VSCode
    VSCode --> Git
    Git --> GitHub
    VSCode --> Python

    GitHub --> Jenkins
    Jenkins --> Tests
    Tests --> ImageBuild

    Compose --> ApplicationContainers
    Compose --> DatabaseContainers

    Gateway --> Network
    Services --> Network
    Django --> Network
    PostgreSQL --> Network

    PostgreSQL --> Volumes
    Services --> LocalFiles

    Services --> Razorpay
    Services --> Email
    Services --> Shipping
```

---

# 4. Developer Workstation Infrastructure

## 4.1 Development Environment

The developer workstation is the primary environment for application development and local testing.

The initial development environment uses macOS.

## 4.2 Development Tools

- macOS.
- VS Code.
- Python.
- FastAPI.
- Django.
- Git.
- GitHub.
- Docker Desktop or another compatible Docker Engine environment.
- Docker Compose.
- PostgreSQL client tools.
- Jenkins.

## 4.3 Responsibilities

- Write and maintain application code.
- Manage project documentation.
- Execute local development commands.
- Build Docker images.
- Start and stop containers.
- Run automated tests.
- Manage Git branches and commits.
- Push changes to GitHub.

## 4.4 Development Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Open Project in VS Code]
    B --> C[Create or Update Code]
    C --> D[Run Local Checks]
    D --> E[Execute Tests]
    E --> F{Tests Passed?}

    F -- No --> G[Fix Issues]
    G --> C

    F -- Yes --> H[Review Changes]
    H --> I[Git Add and Commit]
    I --> J[Push to GitHub]
    J --> K([End])
```

---

# 5. Docker Infrastructure Architecture

## 5.1 Purpose

Docker is used to package application services and their runtime dependencies into containers.

Each backend microservice runs independently.

## 5.2 Container Strategy

The following components are deployed as containers:

- API Gateway.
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
- PostgreSQL instances.
- Jenkins, if managed through Docker.

## 5.3 Container Responsibilities

Each application container must:

- Start the appropriate application.
- Load its configuration.
- Connect to required dependencies.
- Expose the appropriate internal port.
- Provide health-check information.
- Write logs to standard output and standard error.
- Shut down gracefully.

## 5.4 Docker Image Guidelines

- Use trusted base images.
- Pin dependency versions.
- Avoid embedding secrets in images.
- Use `.dockerignore`.
- Avoid running containers as root where possible.
- Keep images reasonably small.
- Rebuild images when dependencies or application code change.
- Use separate build contexts for independent services.

## 5.5 Dockerfile Organization

Each service should maintain its own Dockerfile.

Example:

```text
api_gateway/
    Dockerfile

services/
    auth_service/
        Dockerfile

    user_service/
        Dockerfile

    product_service/
        Dockerfile

admin_portal/
    Dockerfile
```

This is a proposed layout and must be reconciled with the existing repository structure before implementation.

---

# 6. Docker Compose Infrastructure

## 6.1 Purpose

Docker Compose manages the local multi-container application environment.

It provides a consistent method for starting and stopping services.

## 6.2 Responsibilities

- Define application containers.
- Define database containers.
- Configure networks.
- Configure persistent volumes.
- Load environment variables.
- Define health checks.
- Define service startup dependencies.
- Support staged application startup.

## 6.3 Compose Organization

The initial implementation may use:

- A root `compose.yaml`.
- A development override file if needed.
- Compose profiles for optional service groups.
- Separate configuration files only when they improve maintainability.

## 6.4 Proposed Compose Profiles

### Core Profile

Contains the minimum components required for basic API development.

### Commerce Profile

Contains the business services required for cart, checkout, orders, inventory, pricing, and promotions.

### Payment Profile

Contains Payment Service and its required dependencies.

### Admin Profile

Contains Django Admin and related configuration.

### CI Profile

Contains components required for automated testing and CI execution.

Profiles are startup controls. They do not change service ownership or database isolation decisions.

---

# 7. Container Networking Infrastructure

## 7.1 Network Strategy

Docker bridge networking is used for local container communication.

Each service communicates using its configured Docker service name and internal port.

## 7.2 Network Responsibilities

- API Gateway communicates with backend services.
- Backend services communicate with other services through HTTP.
- Each database-owning service connects to its own PostgreSQL instance.
- Django Admin communicates through protected APIs.
- External integrations use outbound connections.
- Database services are not exposed to customer-facing traffic.

## 7.3 Communication Rules

- Use Docker service names instead of hardcoded container IP addresses.
- Keep internal service ports separate from host-exposed ports.
- Expose only required local entry points.
- Avoid publishing database ports unnecessarily.
- Use appropriate network restrictions.
- Configure timeouts for service-to-service requests.

## 7.4 Network Diagram

```mermaid
flowchart TB
    Browser[Customer Browser]
    AdminBrowser[Administrator Browser]

    subgraph HostPorts["Host Exposed Ports"]
        Gateway[API Gateway]
        Django[Django Admin]
        Jenkins[Jenkins]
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

    Browser --> Gateway
    AdminBrowser --> Django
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

# 8. PostgreSQL Infrastructure

## 8.1 Database Technology

PostgreSQL is the primary database technology.

The project uses separate PostgreSQL instances for database-owning microservices.

## 8.2 Database Instances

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

## 8.3 Database Responsibilities

Each database instance provides:

- Persistent data storage.
- Service-specific schema.
- Database transactions within service ownership.
- Indexes and constraints.
- Database connection management.
- Backup and restoration support.

## 8.4 Database Access

Technology:

- SQLAlchemy 2.x.
- Psycopg 3.
- Alembic.

Database access flow:

```text
FastAPI Router
      |
      v
Service Layer
      |
      v
Repository Layer
      |
      v
SQLAlchemy 2.x
      |
      v
Psycopg 3
      |
      v
PostgreSQL
```

## 8.5 Database Security

- Use separate credentials for each service.
- Apply least-privilege permissions.
- Keep database credentials outside Git.
- Avoid public database exposure.
- Restrict network access.
- Maintain persistent volumes.
- Execute migrations against the correct service database.

---

# 9. Database Persistence and Storage Infrastructure

## 9.1 Docker Volumes

Docker volumes are used to preserve database data when containers are recreated.

Example volume names:

- `auth-db-data`
- `user-db-data`
- `product-db-data`
- `inventory-db-data`
- `order-db-data`
- `payment-db-data`

The remaining database instances should follow the same naming convention.

## 9.2 Storage Responsibilities

- PostgreSQL volumes store database files.
- Local file storage holds uploaded product images during initial development.
- Backup directories hold database backup files.
- Application logs are collected through container logging.

## 9.3 Data Persistence Rules

- Do not store persistent database data only inside a disposable container filesystem.
- Do not remove volumes during ordinary application restarts.
- Back up important data before destructive migrations.
- Test database restoration.
- Protect backup files.

## 9.4 File Storage

Initial implementation:

- Local filesystem storage.
- Product image metadata maintained by the responsible service.
- Safe file naming.
- File type and size validation.

Cloud object storage is a future enhancement.

---

# 10. Jenkins Infrastructure

## 10.1 Purpose

Jenkins provides continuous integration capabilities.

It automates code verification and test execution after changes are pushed to GitHub.

## 10.2 Jenkins Responsibilities

- Connect to the GitHub repository.
- Retrieve source code.
- Install dependencies.
- Execute code quality checks.
- Run unit tests.
- Run integration tests where configured.
- Build Docker images.
- Publish test results.
- Report pipeline status.

## 10.3 Jenkins Infrastructure Components

- Jenkins Controller.
- Jenkins Agent or execution environment.
- Pipeline configuration.
- Jenkins Credentials Store.
- GitHub integration.
- Test execution environment.
- Build artifacts and reports.

For the initial local setup, Jenkins may execute jobs on a configured local agent or an appropriately isolated container environment.

## 10.4 Jenkins Pipeline

```mermaid
flowchart TD
    A([Code Push]) --> B[GitHub Repository]
    B --> C[Jenkins Trigger]
    C --> D[Checkout Source]
    D --> E[Install Dependencies]
    E --> F[Lint and Static Checks]
    F --> G{Checks Passed?}

    G -- No --> H[Mark Build Failed]
    H --> Z([End])

    G -- Yes --> I[Run Unit Tests]
    I --> J{Tests Passed?}

    J -- No --> K[Publish Test Results]
    K --> Z

    J -- Yes --> L[Run Integration Tests]
    L --> M{Integration Passed?}

    M -- No --> N[Report Failure]
    N --> Z

    M -- Yes --> O[Build Docker Images]
    O --> P[Publish Build Reports]
    P --> Q[Mark Build Successful]
    Q --> Z
```

## 10.5 Jenkins Security

- Store credentials in Jenkins Credentials.
- Restrict administrator access.
- Do not expose secrets in logs.
- Use limited pipeline permissions.
- Avoid using privileged credentials for untrusted code.
- Protect the Jenkins configuration and build environment.

---

# 11. Git and GitHub Infrastructure

## 11.1 Repository Strategy

The project uses a Monorepo.

All backend services, API Gateway, Django Admin, infrastructure configuration, tests, and project documentation are maintained within the same repository.

## 11.2 Git Responsibilities

- Version control.
- Branch management.
- Commit history.
- Change tracking.
- Code review.
- Integration with Jenkins.

## 11.3 GitHub Responsibilities

- Centralized source code hosting.
- Pull requests.
- Branch protection where configured.
- Issue tracking.
- Documentation hosting.
- Jenkins integration.

## 11.4 Suggested Branch Strategy

- `main`: stable and reviewed code.
- `develop`: integration branch if used by the team.
- `feature/*`: individual feature development.
- `bugfix/*`: bug fixes.
- `hotfix/*`: urgent corrections.

The branch strategy should remain simple enough for the project's initial scope.

## 11.5 Repository Security

- Never commit secrets.
- Maintain `.gitignore`.
- Protect important branches.
- Review changes before merging.
- Use pull requests where appropriate.
- Scan for accidental credential exposure.

---

# 12. Environment Configuration Infrastructure

## 12.1 Environment Types

### Development

Used for local feature development.

### Testing

Used for automated and integration testing.

### Demonstration

Used for the project lead demonstration.

### Production

Deferred until after lead approval.

## 12.2 Configuration Components

Each service should maintain its own configuration for:

- Application environment.
- Database connection.
- Service URLs.
- Logging.
- Security.
- External integrations.
- Feature settings.

## 12.3 Environment Variable Example

```env
APP_ENV=development

DATABASE_URL=

JWT_SECRET_KEY=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

EMAIL_PROVIDER_API_KEY=
```

The complete project configuration must define separate database URLs and any service-specific settings.

## 12.4 Configuration Rules

- Use environment variables.
- Keep real secrets out of Git.
- Maintain `.env.example`.
- Use different credentials for different environments.
- Validate mandatory settings at startup.
- Avoid hardcoding service URLs in application code.

---

# 13. External Integration Infrastructure

## 13.1 Razorpay Infrastructure

The Payment Service communicates with Razorpay Standard Checkout.

Initial configuration:

- Test Mode.
- INR.
- Credit Card and Debit Card.
- Automatic Capture.
- Webhook integration.

The provider's test credentials and webhook configuration must be maintained outside source code.

## 13.2 Email Infrastructure

The Notification Service communicates with the selected email testing provider.

The provider's credentials must be configured securely.

## 13.3 Shipping Infrastructure

Shipping functionality will use a simulator or selected provider.

The final provider selection remains pending.

---

# 14. Logging and Monitoring Infrastructure

## 14.1 Logging Strategy

Application containers write logs to standard output and standard error.

Docker provides access to container logs during local development.

## 14.2 Required Log Information

- Timestamp.
- Service name.
- Log level.
- Correlation ID.
- Request ID.
- Operation name.
- Error category.
- Non-sensitive context.

## 14.3 Monitoring

Initial infrastructure monitoring includes:

- Container status.
- Database health.
- Service health.
- Application errors.
- Jenkins pipeline results.
- Payment reconciliation status.
- Resource utilization.

## 14.4 Future Monitoring

Potential future enhancements:

- Centralized log aggregation.
- Metrics collection.
- Distributed tracing.
- Alerting.
- Infrastructure dashboards.

---

# 15. Infrastructure Backup and Recovery

## 15.1 Backup Scope

The initial backup scope includes:

- PostgreSQL databases.
- Important application configuration.
- Required demonstration data.
- Important project artifacts.

## 15.2 Backup Strategy

- Use PostgreSQL backup tools.
- Keep backups outside disposable containers.
- Protect backup files.
- Back up before major database migrations.
- Verify restoration.
- Maintain a recoverable demonstration dataset.

## 15.3 Recovery Strategy

If a local database becomes corrupted:

1. Stop the affected service.
2. Inspect the database logs.
3. Identify the affected database volume.
4. Restore from a verified backup where necessary.
5. Run required migrations.
6. Restart the service.
7. Verify database connectivity.
8. Execute relevant tests.

Production disaster recovery procedures must be designed separately.

---

# 16. Infrastructure Resource Management

## 16.1 Resource Considerations

The architecture includes multiple application containers and separate PostgreSQL instances.

Running all containers simultaneously can create significant CPU, memory, and disk usage.

## 16.2 Resource Management Strategy

- Use Docker Compose profiles.
- Start required service groups only.
- Stop unused containers.
- Monitor Docker resource usage.
- Avoid unnecessary background processes.
- Use suitable database connection pool limits.
- Avoid excessive test parallelism.
- Maintain persistent data volumes.

## 16.3 Staged Startup

The local environment can be started in stages:

### Stage 1 – Infrastructure Foundation

- Required PostgreSQL instances.
- Shared configuration.
- Database health checks.

### Stage 2 – Core Application

- Authentication Service.
- User Service.
- Product Catalog Service.
- API Gateway.

### Stage 3 – Commerce Services

- Inventory Service.
- Cart Service.
- Wishlist Service.
- Pricing Service.
- Promotion Service.
- Order Service.

### Stage 4 – Supporting Services

- Payment Service.
- Review Service.
- Return Service.
- Notification Service.

### Stage 5 – Administration and CI

- Django Admin.
- Jenkins.
- Integration and demonstration checks.

This is a startup strategy, not a change to the approved microservice architecture.

---

# 17. Infrastructure Deployment Workflow

## 17.1 Initial Setup

1. Clone the GitHub repository.
2. Open the monorepo in VS Code.
3. Verify Python and Docker installations.
4. Configure environment variables.
5. Build Docker images.
6. Start the required PostgreSQL instances.
7. Verify database health.
8. Execute Alembic migrations.
9. Start the required backend services.
10. Start the API Gateway.
11. Start Django Admin.
12. Configure external test integrations.
13. Run automated tests.
14. Verify all required demonstration workflows.

## 17.2 Infrastructure Startup Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Clone Repository]
    B --> C[Verify Development Tools]
    C --> D[Configure Environment]
    D --> E[Build Docker Images]
    E --> F[Start Required Database Containers]
    F --> G[Verify Database Health]

    G --> H{Healthy?}
    H -- No --> I[Resolve Database Issues]
    I --> Z([Stop])

    H -- Yes --> J[Run Alembic Migrations]
    J --> K{Migrations Successful?}

    K -- No --> L[Resolve Migration Errors]
    L --> Z

    K -- Yes --> M[Start Backend Services]
    M --> N[Start API Gateway]
    N --> O[Start Django Admin]
    O --> P[Run Health Checks]

    P --> Q{All Required Services Healthy?}
    Q -- No --> R[Inspect Logs and Resolve Errors]
    R --> Z

    Q -- Yes --> S[Run Integration Tests]
    S --> T[Verify Demonstration Workflows]
    T --> U([Infrastructure Ready])
```

---

# 18. Production Infrastructure – Future Scope

Production infrastructure is not part of the initial December 31 demonstration.

The following components may be evaluated after lead approval:

- Cloud hosting provider.
- Production network architecture.
- Load balancer or reverse proxy.
- Production API Gateway deployment.
- Container orchestration platform.
- Managed PostgreSQL infrastructure.
- Centralized secrets management.
- Object storage.
- Production email integration.
- Production shipping integration.
- Monitoring and alerting.
- Backup and disaster recovery.
- Production CI/CD deployment.
- HTTPS and domain configuration.

The production hosting provider and infrastructure specifications are not selected in this document.

---

# 19. Infrastructure Architecture Constraints

The initial infrastructure follows these decisions:

- Monorepo.
- Docker.
- Docker Compose.
- FastAPI API Gateway.
- Independent FastAPI backend services.
- Django Admin container.
- Separate PostgreSQL instances for database-owning services.
- SQLAlchemy 2.x.
- Psycopg 3.
- Alembic.
- Synchronous HTTP communication.
- No message broker initially.
- Jenkins CI.
- Git and GitHub.
- Razorpay Test Mode.
- Local file storage.
- Local development and demonstration first.
- Production deployment deferred.

---

# 20. Infrastructure Acceptance Criteria

The Infrastructure Architecture Document is ready for approval when:

- Infrastructure components are identified.
- Developer workstation requirements are documented.
- Docker strategy is documented.
- Docker Compose strategy is documented.
- Container networking is defined.
- Database deployment is documented.
- Persistent storage is defined.
- Jenkins infrastructure is documented.
- GitHub integration is documented.
- Environment configuration is defined.
- External integrations are identified.
- Logging and monitoring requirements are documented.
- Backup and recovery considerations are documented.
- Resource management is documented.
- Production infrastructure is identified as future scope.
- The design is consistent with approved architecture decisions.

---

# 21. Document Approval

**Document ID:** EC-IA-001  
**Document Name:** Infrastructure Architecture Document  
**Version:** 1.0  
**Status:** Draft for Review  

**Prepared By:** Project Development Team  

**Reviewed By:** Pending  

**Approved By:** Pending  

**Approval Date:** Pending  

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.