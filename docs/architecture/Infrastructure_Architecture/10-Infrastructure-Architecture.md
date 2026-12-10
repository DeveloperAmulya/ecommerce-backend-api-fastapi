# Infrastructure Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-IA-001
**Version:** 1.1
**Status:** Revised Draft for Review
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

It describes the infrastructure components required to develop, run, test, integrate, and demonstrate the application locally.

The document identifies the responsibilities of infrastructure components and explains how they interact with the application's microservices.

## 1.2 Scope

This document covers:

* Developer workstation and development environment.
* Docker and Docker Compose infrastructure.
* Application container architecture.
* Container networking.
* PostgreSQL server and logical database infrastructure.
* Database persistence and migrations.
* Jenkins continuous integration infrastructure.
* Git and GitHub integration.
* Environment and application configuration.
* External test integrations.
* File and image storage.
* Logging and monitoring.
* Backup and recovery.
* Resource management.
* Local demonstration infrastructure.
* Future production infrastructure considerations.

## 1.3 Infrastructure Objectives

The infrastructure must:

* Support independent execution of the approved microservices.
* Support local development and integration testing.
* Provide reliable internal service communication.
* Use Docker Compose to manage the local environment.
* Use one PostgreSQL server/container initially, hosting separate logical databases for database-owning services.
* Maintain service-level database access isolation.
* Support automated testing through Jenkins.
* Maintain persistent database and file storage.
* Protect application secrets and credentials.
* Provide reproducible development and demonstration environments.
* Support the project lead demonstration planned for December 31, 2026.

## 1.4 Project Scope Boundary

The initial infrastructure target is a complete local-development demonstration.

Production deployment, cloud hosting, Kubernetes, production email integration, and production payment configuration are outside the initial implementation scope.

---

# 2. Infrastructure Architecture Overview

## 2.1 Infrastructure Components

### Development Infrastructure

* Developer workstation.
* macOS environment.
* Python runtime.
* VS Code.
* Git.
* GitHub.
* Docker Desktop or compatible Docker Engine.
* Docker Compose.
* PostgreSQL client tools.

### Application Infrastructure

The application infrastructure contains:

* FastAPI API Gateway.
* Authentication Service.
* User Service.
* Catalog Service.
* Inventory Service.
* Cart Service.
* Wishlist Service.
* Pricing Service.
* Promotion Service.
* Order Service.
* Payment Service.
* Return Service.
* Review Service.
* Notification Service.
* Django Admin Portal.

The API Gateway is an infrastructure component and is not counted as a business microservice.

### Database Infrastructure

* One PostgreSQL server/container initially.
* Thirteen separate logical databases.
* Service-specific database credentials.
* Docker persistent volume.
* SQLAlchemy 2.x.
* Psycopg 3.
* Independent Alembic migration histories.
* Database health checks.

### CI Infrastructure

* Jenkins.
* GitHub repository integration.
* Automated code-quality checks.
* Automated test execution.
* Docker image build verification.
* Build and test reports.

### External Integrations

* Razorpay Test Mode or a controlled payment mock.
* Email testing provider.

A separate Shipping Service or Shipping Provider integration is not included in the initial infrastructure architecture. Shipping configuration and charge calculation are handled by Pricing Service.

## 2.2 Infrastructure Responsibility Boundaries

| Component                 | Responsibility                                                |
| ------------------------- | ------------------------------------------------------------- |
| API Gateway               | Entry point for client API requests and routing               |
| Business microservices    | Own their respective business capabilities                    |
| PostgreSQL                | Hosts separate logical databases for database-owning services |
| Docker Compose            | Manages local containers, networks, and volumes               |
| Jenkins                   | Executes CI checks and automated tests                        |
| Django Admin Portal       | Administrative interface through protected APIs               |
| Notification Service      | Owns notification processing and email-provider integration   |
| Razorpay Test Mode / mock | Supports payment integration testing                          |

---

# 3. High-Level Infrastructure Architecture

## 3.1 Infrastructure Architecture Diagram

```mermaid
flowchart TB
    Developer[Developer Workstation]

    subgraph Development["Development Environment"]
        VSCode[VS Code]
        Git[Git]
        GitHub[GitHub Repository]
    end

    subgraph Docker["Docker Compose Infrastructure"]
        subgraph Applications["Application Containers"]
            Gateway[FastAPI API Gateway]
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
            Django[Django Admin Portal]
        end

        subgraph Database["PostgreSQL Container"]
            PG[(PostgreSQL Server)]
            LogicalDBs[(13 Logical Databases)]
        end

        Network[Docker Internal Network]
        DBVolume[(PostgreSQL Persistent Volume)]
        FileVolume[(Local File Storage Volume)]
    end

    subgraph CI["CI Infrastructure"]
        Jenkins[Jenkins]
        Tests[Automated Tests]
        ImageBuild[Docker Image Build]
    end

    subgraph External["External Test Integrations"]
        Razorpay[Razorpay Test Mode or Mock]
        Email[Email Testing Provider]
    end

    Developer --> VSCode
    VSCode --> Git
    Git --> GitHub
    GitHub --> Jenkins

    Jenkins --> Tests
    Tests --> ImageBuild

    Gateway --> Network
    Auth --> Network
    User --> Network
    Catalog --> Network
    Inventory --> Network
    Cart --> Network
    Wishlist --> Network
    Pricing --> Network
    Promotion --> Network
    Order --> Network
    Payment --> Network
    Return --> Network
    Review --> Network
    Notification --> Network
    Django --> Network

    Network --> PG
    PG --> LogicalDBs
    PG --> DBVolume

    Catalog --> FileVolume

    Payment --> Razorpay
    Notification --> Email
```

## 3.2 Architecture Notes

* Docker Compose manages the local application environment.
* Each business service runs as an independently configured application container.
* The PostgreSQL server runs initially as one container.
* Each database-owning service accesses only its assigned logical database.
* Services communicate through HTTP APIs.
* The API Gateway is the primary entry point for customer-facing API requests.
* Django Admin communicates through protected APIs and must not access service databases directly.
* Payment Service integrates with Razorpay Test Mode or a controlled mock.
* Notification Service owns the email-provider integration.

---

# 4. Developer Workstation Infrastructure

## 4.1 Development Environment

The developer workstation is the primary environment for application development and local testing.

The initial development environment uses macOS.

## 4.2 Development Tools

* macOS.
* VS Code.
* Python.
* FastAPI.
* Pydantic v2.
* Django.
* PostgreSQL client tools.
* SQLAlchemy 2.x.
* Psycopg 3.
* Alembic.
* Git.
* GitHub.
* Docker Desktop or compatible Docker Engine.
* Docker Compose.
* Jenkins.

## 4.3 Responsibilities

* Write and maintain application code.
* Maintain project documentation.
* Execute local development commands.
* Build and run Docker containers.
* Run automated tests.
* Execute database migrations.
* Manage Git branches and commits.
* Push reviewed changes to GitHub.
* Verify application and infrastructure health.

## 4.4 Development Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Open Project in VS Code]
    B --> C[Create or Update Code]
    C --> D[Run Code Quality Checks]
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

Docker packages application services and their runtime dependencies into containers.

Each backend microservice runs independently and has its own application configuration and runtime.

## 5.2 Container Strategy

The following components are planned as application containers:

| Container              | Responsibility                                              |
| ---------------------- | ----------------------------------------------------------- |
| API Gateway            | Routes client API requests                                  |
| Authentication Service | Authentication and token management                         |
| User Service           | User profiles and addresses                                 |
| Catalog Service        | Products and categories                                     |
| Inventory Service      | Stock and inventory reservations                            |
| Cart Service           | Shopping cart management                                    |
| Wishlist Service       | Wishlist management                                         |
| Pricing Service        | Product pricing, tax, and shipping charge calculations      |
| Promotion Service      | Coupons and discounts                                       |
| Order Service          | Order lifecycle and checkout orchestration                  |
| Payment Service        | Payment and refund transactions                             |
| Return Service         | Return workflow                                             |
| Review Service         | Product reviews and ratings                                 |
| Notification Service   | Notification processing and email integration               |
| Django Admin Portal    | Administrative interface                                    |
| PostgreSQL             | Shared PostgreSQL server hosting separate logical databases |
| Jenkins                | CI execution environment, if managed through Docker         |

The API Gateway and Django Admin Portal are application infrastructure components, not additional business microservices.

## 5.3 Container Responsibilities

Each application container must:

* Start the appropriate application.
* Load its configuration securely.
* Connect to required dependencies.
* Expose the appropriate internal port.
* Provide health-check information.
* Write logs to standard output and standard error.
* Handle shutdown gracefully.
* Avoid storing persistent application data in disposable container filesystems.

## 5.4 Docker Image Guidelines

* Use trusted base images.
* Pin dependency versions.
* Avoid embedding secrets in images.
* Use `.dockerignore`.
* Avoid running containers as root where possible.
* Keep images reasonably small.
* Rebuild images when dependencies or application code change.
* Use appropriate build contexts for independent services.

## 5.5 Dockerfile Organization

Each service should have an appropriate Dockerfile or a documented shared build strategy.

Illustrative structure:

```text
project-root/
├── api_gateway/
│   └── Dockerfile
├── services/
│   ├── auth_service/
│   │   └── Dockerfile
│   ├── user_service/
│   │   └── Dockerfile
│   ├── catalog_service/
│   │   └── Dockerfile
│   ├── inventory_service/
│   │   └── Dockerfile
│   └── ...
├── admin_portal/
│   └── Dockerfile
├── infrastructure/
├── tests/
├── docs/
└── compose.yaml
```

This is an illustrative structure. The actual Dockerfile locations must follow the repository structure approved for implementation.

---

# 6. Docker Compose Infrastructure

## 6.1 Purpose

Docker Compose manages the local multi-container application environment.

It provides a consistent method for starting, stopping, and managing application and infrastructure containers.

## 6.2 Responsibilities

* Define application containers.
* Define the PostgreSQL container.
* Configure Docker networks.
* Configure persistent volumes.
* Load environment variables.
* Define health checks.
* Define service startup dependencies.
* Configure container restart behavior where appropriate.
* Support staged application startup.

## 6.3 Compose Organization

The initial implementation may use:

* A root `compose.yaml`.
* A development override file if needed.
* Compose profiles for optional service groups.
* Separate configuration files only when they improve maintainability.

## 6.4 Proposed Compose Profiles

### Core Profile

Contains the minimum infrastructure and services required for basic API development, such as PostgreSQL, Authentication Service, User Service, Catalog Service, and API Gateway.

### Commerce Profile

Contains the services required for cart, inventory, pricing, promotion, and order workflows.

### Payment Profile

Contains Payment Service and the dependencies required for payment testing.

### Admin Profile

Contains Django Admin Portal and its API configuration.

### CI Profile

Contains components required for automated testing and CI execution.

Profiles control which containers are started. They do not change service ownership or database isolation decisions.

## 6.5 Startup Dependencies

Container startup order must not be treated as proof that a dependency is ready.

* Use health checks for PostgreSQL.
* Use service health checks where appropriate.
* Configure applications to handle temporary dependency unavailability.
* Apply connection retries with bounded attempts and appropriate delays.
* Run migrations through a controlled startup or deployment step rather than allowing multiple application replicas to race through migrations.

---

# 7. Container Networking Infrastructure

## 7.1 Network Strategy

Docker bridge networking is used for local container communication.

Each service communicates using its configured Docker Compose service name and internal port.

## 7.2 Network Responsibilities

* API Gateway communicates with backend services.
* Backend services communicate with other services through HTTP APIs.
* Each database-owning service connects to its assigned logical database on the PostgreSQL server.
* Django Admin communicates with backend services through protected APIs.
* External integrations use outbound connections.
* PostgreSQL is not exposed to customer-facing traffic.

## 7.3 Communication Rules

* Use Docker service names instead of hardcoded container IP addresses.
* Keep internal service ports separate from host-exposed ports.
* Expose only required local entry points.
* Avoid publishing database ports unnecessarily.
* Use appropriate network restrictions.
* Configure timeouts for service-to-service requests.
* Use authenticated internal service communication.
* Include correlation IDs in service requests where appropriate.

## 7.4 Network Diagram

```mermaid
flowchart TB
    Customer[Customer Browser]
    Admin[Administrator Browser]

    subgraph Host["Developer Workstation"]
        Gateway[API Gateway]
        Django[Django Admin Portal]
        Jenkins[Jenkins]

        subgraph Internal["Docker Internal Network"]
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

            PG[(PostgreSQL Container)]
        end
    end

    Customer --> Gateway
    Admin --> Django
    Django --> Gateway

    Gateway --> Auth
    Gateway --> User
    Gateway --> Catalog
    Gateway --> Inventory
    Gateway --> Cart
    Gateway --> Wishlist
    Gateway --> Pricing
    Gateway --> Promotion
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Return
    Gateway --> Review

    Auth --> PG
    User --> PG
    Catalog --> PG
    Inventory --> PG
    Cart --> PG
    Wishlist --> PG
    Pricing --> PG
    Promotion --> PG
    Order --> PG
    Payment --> PG
    Return --> PG
    Review --> PG
    Notification --> PG
```

**Important:** The diagram represents network connectivity to the PostgreSQL server. It does not mean that services share database access. Each service must connect only to its own logical database using its own credentials.

---

# 8. PostgreSQL Infrastructure

## 8.1 Database Technology

PostgreSQL is the primary database technology.

For the initial local-development environment, the project uses:

* One PostgreSQL server/container.
* Thirteen separate logical databases.
* Separate database credentials for each database-owning service.
* Service-level database access restrictions.

This approach supports database ownership and logical isolation while keeping local infrastructure manageable.

## 8.2 Logical Database Mapping

| Business Service       | Logical Database |
| ---------------------- | ---------------- |
| Authentication Service | auth_db          |
| User Service           | user_db          |
| Catalog Service        | catalog_db       |
| Inventory Service      | inventory_db     |
| Cart Service           | cart_db          |
| Wishlist Service       | wishlist_db      |
| Pricing Service        | pricing_db       |
| Promotion Service      | promotion_db     |
| Order Service          | order_db         |
| Payment Service        | payment_db       |
| Return Service         | return_db        |
| Review Service         | review_db        |
| Notification Service   | notification_db  |

Category data is maintained within `catalog_db` because category functionality belongs to Catalog Service.

There is no separate Category database.

## 8.3 Database Responsibilities

The PostgreSQL server provides:

* Persistent data storage.
* Separate logical databases.
* Database-level access control.
* Transactions within each service's database.
* Indexes and constraints.
* Database connection management.
* Backup and restoration support.

## 8.4 Database Access Technology

* SQLAlchemy 2.x.
* Psycopg 3.
* Alembic.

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
Assigned Logical Database
      |
      v
PostgreSQL Server
```

## 8.5 Database Access Rules

* Each service owns its logical database.
* Each service uses its own database credentials.
* A service must not read or modify another service's database directly.
* Cross-service data access must use the owning service's API.
* Each service maintains its own Alembic migration history.
* Migrations must target the correct service database.
* Database credentials must not be committed to Git.
* Use least-privilege database permissions.
* Restrict database network access.
* Persistent data must be stored in a Docker volume.

## 8.6 Database Server vs Logical Database

The initial infrastructure has one PostgreSQL server/container, but it does not use one shared application database.

Each business service has a separate logical database and service-specific credentials.

Separate PostgreSQL servers or managed database instances may be considered in a future production architecture if operational or scaling requirements justify them.

---

# 9. Database Persistence and File Storage Infrastructure

## 9.1 Docker Volumes

Docker volumes preserve database and file data when containers are recreated.

Initial volume:

* `postgres-data`

Additional local file storage may use:

* `catalog-media-data`

Backup files should be stored outside disposable application containers.

## 9.2 Storage Responsibilities

* PostgreSQL volume stores the PostgreSQL server's database files.
* The Catalog Service manages product image metadata.
* Local file storage holds uploaded product images during initial development.
* Backup directories hold database backup files.
* Application logs are collected through container logging.

## 9.3 Data Persistence Rules

* Do not store persistent database data only inside a disposable container filesystem.
* Do not remove volumes during ordinary application restarts.
* Back up important data before destructive migrations.
* Test database restoration.
* Protect backup files.
* Keep demonstration data recoverable.

## 9.4 File Storage

Initial implementation:

* Local filesystem or Docker volume storage.
* Product image metadata maintained by Catalog Service.
* Safe file naming.
* File type and size validation.
* File upload validation.
* Controlled access to uploaded files.

Cloud object storage is a future enhancement.

---

# 10. Jenkins Infrastructure

## 10.1 Purpose

Jenkins provides continuous integration capabilities.

It automates code verification and test execution after changes are pushed to GitHub.

## 10.2 Jenkins Responsibilities

* Connect to the GitHub repository.
* Retrieve source code.
* Install dependencies.
* Execute code-quality checks.
* Run unit tests.
* Run integration tests where configured.
* Build Docker images.
* Publish test results.
* Report pipeline status.

## 10.3 Jenkins Infrastructure Components

* Jenkins Controller.
* Jenkins Agent or execution environment.
* Pipeline configuration.
* Jenkins Credentials Store.
* GitHub integration.
* Test execution environment.
* Build artifacts and reports.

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

* Store credentials in Jenkins Credentials.
* Restrict administrator access.
* Do not expose secrets in logs.
* Use limited pipeline permissions.
* Avoid using privileged credentials for untrusted code.
* Protect Jenkins configuration and build environments.
* Do not store production secrets in the local demonstration pipeline.

---

# 11. Git and GitHub Infrastructure

## 11.1 Repository Strategy

The project uses a Monorepo.

All backend services, API Gateway, Django Admin Portal, infrastructure configuration, tests, and project documentation are maintained within the same repository.

## 11.2 Git Responsibilities

* Version control.
* Branch management.
* Commit history.
* Change tracking.
* Code review.
* Integration with Jenkins.

## 11.3 GitHub Responsibilities

* Centralized source code hosting.
* Pull requests.
* Branch protection where configured.
* Issue tracking.
* Documentation hosting.
* Jenkins integration.

## 11.4 Branch Strategy

The existing repository branch strategy should be followed.

A possible team workflow is:

* `master` or `main`: stable reviewed code.
* `feature/*`: individual feature development.
* `bugfix/*`: bug fixes.
* `hotfix/*`: urgent corrections.

A separate `develop` branch may be introduced if the team workflow requires it. The project should avoid unnecessary branch complexity.

## 11.5 Repository Security

* Never commit secrets.
* Maintain `.gitignore`.
* Protect important branches where configured.
* Review changes before merging.
* Use pull requests where appropriate.
* Scan for accidental credential exposure.

---

# 12. Environment Configuration Infrastructure

## 12.1 Environment Types

### Development

Used for local feature development and debugging.

### Testing

Used for automated tests and integration testing.

### Demonstration

Used for the project lead demonstration on December 31, 2026.

The demonstration environment should use controlled test data and test integrations.

### Production

Production deployment is deferred until after project lead review and approval.

## 12.2 Configuration Components

Each service should maintain its own configuration for:

* Application environment.
* Database connection.
* Internal service URLs.
* Logging.
* Security.
* External integrations.
* Feature settings.
* Health-check configuration.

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

The actual configuration must provide a separate database URL for each database-owning service.

Sensitive values must be provided through local environment configuration or an approved secrets mechanism, not hardcoded into application source code.

## 12.4 Configuration Rules

* Use environment variables.
* Keep real secrets out of Git.
* Maintain `.env.example` with placeholder values.
* Use different credentials for different environments.
* Validate mandatory settings at startup.
* Avoid hardcoding service URLs in application code.
* Do not include real payment credentials in the repository.
* Never store real card numbers, CVV, PIN, or OTP data.

---

# 13. External Integration Infrastructure

## 13.1 Payment Infrastructure

Payment Service communicates with Razorpay Test Mode or a controlled payment mock.

Initial configuration:

* Test Mode or controlled mock.
* INR.
* Credit-card and debit-card payment simulation.
* Payment status verification.
* Webhook integration where supported.
* Idempotent payment event processing.

Test credentials and webhook configuration must be maintained outside source code.

Real payment credentials and real card data are not required for the local demonstration.

## 13.2 Email Infrastructure

Notification Service communicates with the selected email testing provider.

Responsibilities:

* Notification processing.
* Email request handling.
* Provider communication.
* Notification status tracking.
* Retry handling for eligible failures.

The provider's credentials must be configured securely.

## 13.3 Shipping Responsibility

Shipping configuration and shipping charge calculation belong to Pricing Service in the initial architecture.

A separate Shipping Service or external Shipping Provider integration is not included in the initial infrastructure scope.

Any future shipping-provider integration must be evaluated as a separate architecture change.

---

# 14. Logging and Monitoring Infrastructure

## 14.1 Logging Strategy

Application containers write logs to standard output and standard error.

Docker provides access to container logs during local development.

## 14.2 Required Log Information

* Timestamp.
* Service name.
* Log level.
* Correlation ID.
* Request ID.
* Operation name.
* Error category.
* Non-sensitive context.

Sensitive information such as passwords, access tokens, payment secrets, CVV, and personal authentication data must not be logged.

## 14.3 Monitoring

Initial infrastructure monitoring includes:

* Container status.
* PostgreSQL health.
* Logical database connectivity.
* Service health.
* Application errors.
* Jenkins pipeline results.
* Payment reconciliation status.
* Resource utilization.

## 14.4 Future Monitoring

Potential future enhancements:

* Centralized log aggregation.
* Metrics collection.
* Distributed tracing.
* Alerting.
* Infrastructure dashboards.

These are not mandatory components for the initial local demonstration.

---

# 15. Infrastructure Backup and Recovery

## 15.1 Backup Scope

The initial backup scope includes:

* PostgreSQL databases.
* Important application configuration.
* Required demonstration data.
* Product image files where applicable.
* Important project artifacts.

## 15.2 Backup Strategy

* Use PostgreSQL backup tools.
* Back up the required logical databases or the PostgreSQL server as appropriate.
* Keep backups outside disposable containers.
* Protect backup files.
* Back up before major database migrations.
* Verify restoration.
* Maintain a recoverable demonstration dataset.

## 15.3 Recovery Strategy

If a local database becomes corrupted:

1. Stop the affected application services.
2. Inspect PostgreSQL logs.
3. Identify the affected logical database or server volume.
4. Restore from a verified backup where necessary.
5. Run required migrations after confirming the restored schema state.
6. Restart the affected services.
7. Verify database connectivity.
8. Execute relevant tests.

Production disaster recovery procedures must be designed separately.

---

# 16. Infrastructure Resource Management

## 16.1 Resource Considerations

The architecture includes multiple application containers and one PostgreSQL container hosting thirteen logical databases.

Running all application containers simultaneously can create significant CPU, memory, and disk usage.

## 16.2 Resource Management Strategy

* Use Docker Compose profiles.
* Start required service groups only.
* Stop unused containers.
* Monitor Docker resource usage.
* Avoid unnecessary background processes.
* Use suitable database connection pool limits.
* Avoid excessive test parallelism.
* Maintain persistent data volumes.
* Monitor the total PostgreSQL connection count across services.

## 16.3 Staged Startup

The local environment can be started in stages.

### Stage 1 – Infrastructure Foundation

* PostgreSQL container.
* Persistent volume.
* Logical database provisioning.
* Service-specific database credentials.
* Database health checks.

### Stage 2 – Core Application

* Authentication Service.
* User Service.
* Catalog Service.
* API Gateway.

### Stage 3 – Commerce Services

* Inventory Service.
* Cart Service.
* Wishlist Service.
* Pricing Service.
* Promotion Service.
* Order Service.

### Stage 4 – Supporting Services

* Payment Service.
* Review Service.
* Return Service.
* Notification Service.

### Stage 5 – Administration and CI

* Django Admin Portal.
* Jenkins.
* Integration testing.
* Demonstration checks.

This is a startup strategy, not a change to the approved microservice architecture.

---

# 17. Infrastructure Deployment Workflow

## 17.1 Initial Setup

1. Clone the GitHub repository.
2. Open the monorepo in VS Code.
3. Verify Python and Docker installations.
4. Configure environment variables.
5. Build Docker images.
6. Start the PostgreSQL container.
7. Verify PostgreSQL health.
8. Create or verify the thirteen logical databases and service-specific credentials.
9. Execute the appropriate Alembic migrations for each service.
10. Start the required backend services.
11. Start the API Gateway.
12. Start Django Admin Portal when required.
13. Configure external test integrations.
14. Run automated tests.
15. Verify the required demonstration workflows.

## 17.2 Infrastructure Startup Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Clone Repository]
    B --> C[Verify Development Tools]
    C --> D[Configure Environment]
    D --> E[Build Docker Images]
    E --> F[Start PostgreSQL Container]
    F --> G[Verify PostgreSQL Health]
    G --> H{Healthy?}

    H -- No --> I[Resolve Database Issues]
    I --> Z([Stop])

    H -- Yes --> J[Provision 13 Logical Databases]
    J --> K[Configure Service Credentials]
    K --> L[Run Service Alembic Migrations]
    L --> M{Migrations Successful?}

    M -- No --> N[Resolve Migration Errors]
    N --> Z

    M -- Yes --> O[Start Required Backend Services]
    O --> P[Start API Gateway]
    P --> Q[Start Django Admin if Required]
    Q --> R[Run Health Checks]
    R --> S{Required Services Healthy?}

    S -- No --> T[Inspect Logs and Resolve Errors]
    T --> Z

    S -- Yes --> U[Run Integration Tests]
    U --> V[Verify Demonstration Workflows]
    V --> W([Infrastructure Ready])
```

---

# 18. Production Infrastructure – Future Scope

Production infrastructure is not part of the initial December 31, 2026 demonstration.

The following components may be evaluated after project lead approval:

* Cloud hosting provider.
* Production network architecture.
* Load balancer or reverse proxy.
* Production API Gateway deployment.
* Container orchestration platform.
* Managed PostgreSQL infrastructure.
* Centralized secrets management.
* Object storage.
* Production email integration.
* Production payment configuration.
* Shipping-provider integration, if required.
* Monitoring and alerting.
* Backup and disaster recovery.
* Production CI/CD deployment.
* HTTPS and domain configuration.
* High availability and scaling strategy.

The production hosting provider and infrastructure specifications are not selected in this document.

---

# 19. Infrastructure Architecture Constraints

The initial infrastructure follows these approved decisions:

* Monorepo.
* Microservices architecture.
* Docker.
* Docker Compose.
* FastAPI API Gateway.
* Thirteen independent business microservices.
* Django Admin Portal.
* One PostgreSQL server/container initially.
* Thirteen separate logical databases.
* Service-specific database credentials and access.
* No cross-service database access.
* Category functionality belongs to Catalog Service.
* No separate Category Service or Category database.
* SQLAlchemy 2.x.
* Psycopg 3.
* Independent Alembic migration histories.
* Synchronous HTTP communication using HTTPX.
* No mandatory message broker initially.
* Jenkins CI.
* Git and GitHub.
* Razorpay Test Mode or controlled payment mock.
* Notification Service owns email-provider integration.
* Local file storage for initial development.
* Local development and demonstration first.
* Production deployment deferred.

Any infrastructure change that affects these approved architecture decisions must be reviewed before implementation.

---

# 20. Infrastructure Acceptance Criteria

The Infrastructure Architecture Document is ready for approval when:

* Infrastructure components are identified.
* Developer workstation requirements are documented.
* Docker strategy is documented.
* Docker Compose strategy is documented.
* Container networking is defined.
* All thirteen business services are represented consistently.
* PostgreSQL deployment is documented as one server/container with thirteen logical databases.
* Service-level database access isolation is defined.
* Category functionality is assigned to Catalog Service.
* Persistent storage is defined.
* Jenkins infrastructure is documented.
* GitHub integration is documented.
* Environment configuration is defined.
* External test integrations are identified.
* Logging and monitoring requirements are documented.
* Backup and recovery considerations are documented.
* Resource management is documented.
* Production infrastructure is identified as future scope.
* The design is consistent with the approved System Architecture and related architecture documents.

---

# 21. Document Approval

**Document ID:** EC-IA-001
**Document Name:** Infrastructure Architecture Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, service ownership, or architecture decisions must be reviewed and formally approved before implementation.
