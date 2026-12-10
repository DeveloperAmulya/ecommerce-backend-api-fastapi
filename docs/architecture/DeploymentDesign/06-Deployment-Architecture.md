# Deployment Architecture Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-DA-001
**Version:** 1.1
**Status:** Revised Draft for Review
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

It defines the deployment topology, Docker container architecture, database deployment, internal networking, environment configuration, Jenkins CI pipeline, application startup, and future production deployment considerations.

## 1.2 Scope

The Deployment Architecture covers:

* Deployment architecture overview.
* Local development environment.
* Docker container architecture.
* Docker Compose configuration.
* API Gateway deployment.
* Backend microservice deployment.
* Django Admin Portal deployment.
* PostgreSQL deployment.
* Database isolation and ownership.
* Internal Docker networking.
* External integrations.
* Environment configuration.
* Jenkins CI pipeline.
* Application startup workflow.
* Testing and build verification.
* Logging and health checks.
* Data persistence and backup considerations.
* Local resource management.
* Future production deployment considerations.

## 1.3 Deployment Objectives

The deployment architecture must:

* Support independent deployment of backend microservices.
* Support a single PostgreSQL server/container with separate logical databases for database-owning services.
* Maintain independent database ownership and credentials for each service.
* Provide internal communication between application containers.
* Provide a single customer-facing API entry point through the API Gateway.
* Support Django Admin access through protected APIs.
* Support Razorpay Test Mode or a controlled payment mock.
* Support automated testing through Jenkins.
* Support reproducible local development.
* Support persistent database storage.
* Keep production deployment outside the initial demonstration scope.

---

# 2. Deployment Architecture Overview

## 2.1 Deployment Strategy

The initial deployment uses Docker and Docker Compose.

The application is deployed locally for development, integration testing, and demonstration to the project lead.

Each backend business microservice is packaged as an independent application container.

The API Gateway runs as a separate infrastructure component.

The Django Admin Portal runs as a separate application container.

A single PostgreSQL server/container is used initially. It hosts separate logical databases for database-owning microservices.

Each database-owning service receives its own database credentials and permissions. Services must not directly access another service's database.

Jenkins is used for continuous integration, build verification, and automated testing.

Production deployment is deferred until the local implementation and project-lead review are completed.

## 2.2 Deployment Components

### Application Components

**Infrastructure Component**

* FastAPI API Gateway.

**Business Microservice Containers**

1. Authentication Service.
2. User Service.
3. Catalog Service.
4. Inventory Service.
5. Cart Service.
6. Wishlist Service.
7. Pricing Service.
8. Promotion Service.
9. Order Service.
10. Payment Service.
11. Return Service.
12. Review Service.
13. Notification Service.

**Administrative Application**

* Django Admin Portal.

### Database Components

The PostgreSQL server hosts separate logical databases:

* Authentication Database.
* User Database.
* Catalog Database.
* Inventory Database.
* Cart Database.
* Wishlist Database.
* Pricing Database.
* Promotion Database.
* Order Database.
* Payment Database.
* Return Database.
* Review Database.
* Notification Database.

These databases are logically separated, even though they initially run on the same PostgreSQL server/container.

### Infrastructure Components

* Docker Engine.
* Docker Compose.
* PostgreSQL.
* Jenkins.
* Git.
* GitHub.
* Docker volumes.
* Docker networks.
* External integration configuration.

---

# 3. High-Level Deployment Architecture

## 3.1 Deployment Architecture Diagram

```mermaid
flowchart TB

    Customer[Customer Browser]
    Admin[Administrator Browser]
    Developer[Developer]

    subgraph Host["Local Development Machine"]

        subgraph Docker["Docker Compose Environment"]

            Gateway["FastAPI API Gateway"]

            subgraph Services["13 Business Microservice Containers"]
                Auth["Authentication Service"]
                User["User Service"]
                Catalog["Catalog Service"]
                Inventory["Inventory Service"]
                Cart["Cart Service"]
                Wishlist["Wishlist Service"]
                Pricing["Pricing Service"]
                Promotion["Promotion Service"]
                Order["Order Service"]
                Payment["Payment Service"]
                Return["Return Service"]
                Review["Review Service"]
                Notification["Notification Service"]
            end

            Django["Django Admin Portal"]

            PostgreSQL[("PostgreSQL Server / Container")]

            subgraph LogicalDBs["Separate Logical Databases"]
                AuthDB[("Authentication DB")]
                UserDB[("User DB")]
                CatalogDB[("Catalog DB")]
                InventoryDB[("Inventory DB")]
                CartDB[("Cart DB")]
                WishlistDB[("Wishlist DB")]
                PricingDB[("Pricing DB")]
                PromotionDB[("Promotion DB")]
                OrderDB[("Order DB")]
                PaymentDB[("Payment DB")]
                ReturnDB[("Return DB")]
                ReviewDB[("Review DB")]
                NotificationDB[("Notification DB")]
            end
        end

        Jenkins["Jenkins CI"]
        Git["Git Repository"]
    end

    Razorpay["Razorpay Test Mode / Payment Mock"]
    Email["Email Testing Provider"]

    Customer --> Gateway
    Admin --> Django
    Django --> Gateway

    Developer --> Git
    Git --> Jenkins
    Jenkins -. "Build and Test" .-> Docker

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
    Gateway --> Notification

    Auth --> AuthDB
    User --> UserDB
    Catalog --> CatalogDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Order --> OrderDB
    Payment --> PaymentDB
    Return --> ReturnDB
    Review --> ReviewDB
    Notification --> NotificationDB

    AuthDB --- PostgreSQL
    UserDB --- PostgreSQL
    CatalogDB --- PostgreSQL
    InventoryDB --- PostgreSQL
    CartDB --- PostgreSQL
    WishlistDB --- PostgreSQL
    PricingDB --- PostgreSQL
    PromotionDB --- PostgreSQL
    OrderDB --- PostgreSQL
    PaymentDB --- PostgreSQL
    ReturnDB --- PostgreSQL
    ReviewDB --- PostgreSQL
    NotificationDB --- PostgreSQL

    Payment --> Razorpay
    Notification --> Email
```

## 3.2 Deployment Architecture Explanation

The customer accesses the system through the API Gateway.

The API Gateway routes requests to the appropriate business microservice.

The Django Admin Portal provides administrative functionality and communicates with backend services through protected APIs.

Each business microservice owns its application logic and logical database.

All logical databases are hosted on the initial shared PostgreSQL server/container.

The Payment Service communicates with Razorpay Test Mode or the controlled payment mock.

The Notification Service communicates with the selected email testing provider.

Jenkins executes the CI pipeline to verify code quality, automated tests, and Docker image builds.

---

# 4. Local Development Deployment Architecture

## 4.1 Development Environment

The initial environment is designed for local development and project demonstration.

The developer runs application components using Docker Compose.

The customer-facing API is exposed through the API Gateway.

The Django Admin Portal is exposed through its configured local port.

PostgreSQL is accessible internally through Docker networking.

Jenkins can run in a dedicated container or as a separately managed local installation.

## 4.2 Development Environment Components

* Developer workstation.
* Git repository.
* Docker Engine.
* Docker Compose.
* API Gateway.
* FastAPI microservices.
* Django Admin Portal.
* PostgreSQL server/container.
* Separate logical databases.
* Jenkins.
* External test integrations.

## 4.3 Local Access

Example local endpoints:

| Component                     | Example URL                   |
| ----------------------------- | ----------------------------- |
| API Gateway                   | `http://localhost:8000`       |
| FastAPI Swagger Documentation | `http://localhost:8000/docs`  |
| Django Admin Portal           | `http://localhost:8001/admin` |
| Jenkins                       | `http://localhost:8080`       |

These are proposed development port assignments and can be adjusted to avoid conflicts.

Internal microservices and PostgreSQL should use Docker service names and internal container ports instead of `localhost`.

---

# 5. Docker Container Architecture

## 5.1 Containerization Strategy

Docker is used to package and run the application components consistently.

The initial containerization strategy includes:

* One API Gateway container.
* Thirteen independent business microservice containers.
* One Django Admin Portal container.
* One PostgreSQL server/container.
* One optional Jenkins container.

Each microservice can be built and started independently.

The shared PostgreSQL container hosts separate logical databases. It does not remove the independent database ownership boundaries of the services.

## 5.2 API Gateway Container

Responsibilities:

* Run the FastAPI API Gateway.
* Route incoming customer API requests.
* Route administrative API requests.
* Apply gateway-level security controls.
* Forward requests to the appropriate backend services.
* Apply configured request timeouts.
* Propagate correlation IDs.
* Expose the customer-facing API entry point.

The API Gateway is an infrastructure component and is not counted among the thirteen business services.

## 5.3 Backend Microservice Containers

Each backend microservice container must:

* Run its corresponding FastAPI application.
* Execute its own business logic.
* Validate request and response data using Pydantic.
* Communicate with other services through internal REST APIs.
* Connect only to its own logical database.
* Maintain its own SQLAlchemy models.
* Maintain its own Alembic migration history.
* Expose appropriate health and readiness endpoints.

## 5.4 Django Admin Portal Container

Responsibilities:

* Run the Django application.
* Provide administrative login and interfaces.
* Communicate with the API Gateway through protected APIs.
* Display backend service responses.
* Enforce administrative access policies.

The Django Admin Portal must not directly access microservice-owned databases.

## 5.5 PostgreSQL Container

Responsibilities:

* Host separate logical databases.
* Maintain database persistence using Docker volumes.
* Support service-specific database users and permissions.
* Provide database readiness checks.
* Support independent service migrations.
* Support backup and restore operations.

The shared PostgreSQL server is an initial local-development infrastructure decision.

The logical database ownership model remains independent for every service.

## 5.6 Jenkins Container

Responsibilities:

* Run CI pipelines.
* Check out source code.
* Execute code-quality checks.
* Execute automated tests.
* Verify Docker image builds.
* Publish test reports.
* Report pipeline results.

Jenkins is not required to be running for normal application API requests.

---

# 6. Docker Compose Architecture

## 6.1 Purpose

Docker Compose is used to define and manage the local multi-container environment.

It simplifies:

* Container creation.
* Service startup and shutdown.
* Internal networking.
* Environment configuration.
* Database dependencies.
* Persistent volumes.
* Health checks.
* Local application execution.

## 6.2 Docker Compose Services

The Docker Compose configuration will define:

* API Gateway.
* Thirteen backend microservices.
* Django Admin Portal.
* PostgreSQL server/container.
* Optional Jenkins service.

## 6.3 Docker Compose Design Rules

* Each application component must have a clear container responsibility.
* Each microservice must have its own build context.
* Internal services should communicate using Docker service names.
* Database connections must use service-specific credentials.
* Database ports must not be unnecessarily exposed.
* PostgreSQL data must use persistent volumes.
* Application startup must account for database readiness.
* Health checks should be configured where appropriate.
* Environment variables must be used for configuration.
* Secrets must not be committed to Git.

## 6.4 Conceptual Docker Compose Configuration

The following example demonstrates the initial shared PostgreSQL deployment approach.

It is a conceptual configuration, not the complete project Compose file.

```yaml
services:

  api-gateway:
    build:
      context: ./api_gateway
    ports:
      - "8000:8000"
    environment:
      APP_ENV: development
      AUTH_SERVICE_URL: http://auth-service:8000
      USER_SERVICE_URL: http://user-service:8000
      CATALOG_SERVICE_URL: http://catalog-service:8000
      ORDER_SERVICE_URL: http://order-service:8000
    depends_on:
      auth-service:
        condition: service_healthy
    networks:
      - ecommerce-network

  auth-service:
    build:
      context: ./services/auth_service
    environment:
      APP_ENV: development
      DATABASE_URL: ${AUTH_DATABASE_URL}
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - ecommerce-network

  catalog-service:
    build:
      context: ./services/catalog_service
    environment:
      APP_ENV: development
      DATABASE_URL: ${CATALOG_DATABASE_URL}
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - ecommerce-network

  order-service:
    build:
      context: ./services/order_service
    environment:
      APP_ENV: development
      DATABASE_URL: ${ORDER_DATABASE_URL}
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - ecommerce-network

  postgres:
    image: postgres:18
    environment:
      POSTGRES_USER: ${POSTGRES_ADMIN_USER}
      POSTGRES_PASSWORD: ${POSTGRES_ADMIN_PASSWORD}
      POSTGRES_DB: postgres
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./infrastructure/postgres/init:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_ADMIN_USER} -d postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - ecommerce-network

  django-admin:
    build:
      context: ./admin_portal
    ports:
      - "8001:8000"
    environment:
      APP_ENV: development
      API_GATEWAY_URL: http://api-gateway:8000
    depends_on:
      - api-gateway
    networks:
      - ecommerce-network

networks:
  ecommerce-network:
    driver: bridge

volumes:
  postgres-data:
```

**Important configuration notes:**

1. The example includes only selected application services. The remaining services must be added using the same deployment pattern.
2. Database initialization scripts must create the required logical databases and service-specific users.
3. Each service must receive only its own database connection credentials.
4. Database initialization scripts run during initial database-volume initialization. Changes to existing databases require controlled database administration or migration procedures.
5. The actual repository build contexts, ports, environment variables, health checks, and dependencies must be verified before implementation.
6. The PostgreSQL image version must be pinned to the version selected for the project.
7. The Compose file must not expose PostgreSQL to the host unless local administrative access specifically requires it.

---

# 7. Database Deployment Architecture

## 7.1 Database Strategy

PostgreSQL is the primary database technology.

The initial local deployment uses one PostgreSQL server/container hosting separate logical databases for the thirteen database-owning business services.

This approach reduces local resource consumption while preserving independent database ownership.

A shared PostgreSQL server does not mean that services share tables or freely access one another's data.

## 7.2 Logical Database Allocation

| Microservice           | Logical Database  |
| ---------------------- | ----------------- |
| Authentication Service | Authentication DB |
| User Service           | User DB           |
| Catalog Service        | Catalog DB        |
| Inventory Service      | Inventory DB      |
| Cart Service           | Cart DB           |
| Wishlist Service       | Wishlist DB       |
| Pricing Service        | Pricing DB        |
| Promotion Service      | Promotion DB      |
| Order Service          | Order DB          |
| Payment Service        | Payment DB        |
| Return Service         | Return DB         |
| Review Service         | Review DB         |
| Notification Service   | Notification DB   |

Category data is managed by Catalog Service and stored in the Catalog Database.

There is no separate Category Database.

## 7.3 Database Deployment Rules

* Each database-owning service owns its logical database.
* Each service uses a dedicated database user.
* Database permissions must restrict access to the service's own database.
* No service may directly query another service's database.
* Database credentials must be provided through environment configuration.
* PostgreSQL must use persistent Docker volumes.
* PostgreSQL should not be exposed to customer-facing networks.
* Database health checks must be configured.
* Each service must maintain an independent Alembic migration history.
* Each service must run migrations against its own logical database.
* Database backups must be considered for persistent data.

## 7.4 Database Migration Deployment

Each database-owning service maintains its own Alembic migration history.

Migration execution must follow these rules:

1. Identify the service whose schema is changing.
2. Connect using that service's database credentials.
3. Execute the appropriate service-specific Alembic migration.
4. Verify migration success.
5. Start or update the application version that depends on the schema.
6. Verify the service's readiness.

A migration belonging to one service must not modify another service's database.

## 7.5 Future Database Scaling

Separate PostgreSQL servers or managed database instances may be considered in a future production architecture.

That change must preserve the existing service database ownership boundaries.

It is not required for the initial local-development demonstration.

---

# 8. Docker Network Architecture

## 8.1 Network Strategy

Docker networks provide communication between application containers.

Customer-facing traffic enters through the API Gateway.

The Django Admin Portal communicates with the API Gateway through its configured internal endpoint.

Backend microservices communicate through internal HTTP REST APIs.

Each microservice connects only to its own logical database.

The PostgreSQL container is not directly accessible from customer-facing application traffic.

## 8.2 Network Communication Rules

* Customer Browser → API Gateway.
* Administrator Browser → Django Admin Portal.
* Django Admin Portal → API Gateway.
* API Gateway → Backend microservices.
* Backend microservices → Other services through authenticated internal APIs.
* Each service → Its own logical database.
* Payment Service → Razorpay Test Mode or payment mock.
* Notification Service → Email testing provider.
* Jenkins → Git repository and build/test environment.

## 8.3 Network Diagram

```mermaid
flowchart TB

    Customer["Customer Browser"]
    Admin["Administrator Browser"]

    subgraph ExposedPorts["Locally Exposed Application Ports"]
        Gateway["API Gateway :8000"]
        Django["Django Admin :8001"]
        Jenkins["Jenkins :8080"]
    end

    subgraph DockerNetwork["Internal Docker Network"]

        Auth["Authentication Service"]
        User["User Service"]
        Catalog["Catalog Service"]
        Inventory["Inventory Service"]
        Cart["Cart Service"]
        Wishlist["Wishlist Service"]
        Pricing["Pricing Service"]
        Promotion["Promotion Service"]
        Order["Order Service"]
        Payment["Payment Service"]
        Return["Return Service"]
        Review["Review Service"]
        Notification["Notification Service"]

        PostgreSQL[("PostgreSQL Server")]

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
    Gateway --> Notification

    Auth --> PostgreSQL
    User --> PostgreSQL
    Catalog --> PostgreSQL
    Inventory --> PostgreSQL
    Cart --> PostgreSQL
    Wishlist --> PostgreSQL
    Pricing --> PostgreSQL
    Promotion --> PostgreSQL
    Order --> PostgreSQL
    Payment --> PostgreSQL
    Return --> PostgreSQL
    Review --> PostgreSQL
    Notification --> PostgreSQL
```

The shared PostgreSQL server hosts separate logical databases. The diagram does not represent shared table access.

---

# 9. Django Admin Deployment

## 9.1 Deployment Strategy

Django Admin is deployed as an independent application container.

It communicates with backend services through protected APIs exposed by the API Gateway.

It does not connect directly to the databases owned by the business microservices.

## 9.2 Responsibilities

* Run the Django application.
* Provide administrator login.
* Provide business management interfaces.
* Communicate with the FastAPI API Gateway.
* Display service responses.
* Enforce administrative access policies.
* Support authorized administrative operations.

## 9.3 Deployment Rules

* Django configuration must use environment variables.
* Django secret keys must not be committed to GitHub.
* Administrative access must be protected.
* Administrative API requests must be authenticated and authorized.
* Django Admin must not directly access service-owned databases.
* API communication must use configured gateway endpoints.
* Debug mode must be disabled in any future production deployment.

---

# 10. External Integration Deployment

## 10.1 Payment Integration

The Payment Service communicates with the selected payment integration.

Initial payment environment:

* Razorpay Test Mode or a controlled payment mock.
* INR currency.
* Simulated credit-card and debit-card payments.
* Test credentials only.
* Webhook integration where supported.
* Configured payment capture behavior based on approved requirements.

Payment provider credentials must be configured through environment variables or approved secret storage.

The application must not store real card numbers, CVV values, PINs, or OTPs.

The local demonstration must use provider test credentials and dummy test payment details.

## 10.2 Email Integration

The Notification Service communicates with the selected email testing provider.

Responsibilities include:

* Order notifications.
* Payment notifications.
* Return notifications.
* Refund notifications.
* Other approved customer notifications.

Email provider selection and credentials must be configured separately for each environment.

## 10.3 Shipping Integration

There is no separate Shipping Service in the approved initial thirteen-service architecture.

The deployment of any shipping simulator or external provider must follow the shipping-related responsibilities defined in the approved requirements and service design.

The provider choice and exact integration ownership must be confirmed before implementation.

---

# 11. Environment Configuration

## 11.1 Environment Types

### Local Development

Used for active development, debugging, and manual API testing.

### Automated Testing

Used for unit tests, integration tests, and CI verification.

### Demonstration

Used for the project-lead demonstration.

The demonstration environment may use the same local Docker Compose deployment with appropriate configuration and demo data.

### Production

Production deployment is deferred until the initial implementation and project-lead review are completed.

## 11.2 Environment Variables

Example configuration:

```env
APP_ENV=development
DEBUG=true

API_GATEWAY_PORT=8000
DJANGO_ADMIN_PORT=8001

POSTGRES_ADMIN_USER=
POSTGRES_ADMIN_PASSWORD=

AUTH_DATABASE_URL=
USER_DATABASE_URL=
CATALOG_DATABASE_URL=
INVENTORY_DATABASE_URL=
CART_DATABASE_URL=
WISHLIST_DATABASE_URL=
PRICING_DATABASE_URL=
PROMOTION_DATABASE_URL=
ORDER_DATABASE_URL=
PAYMENT_DATABASE_URL=
RETURN_DATABASE_URL=
REVIEW_DATABASE_URL=
NOTIFICATION_DATABASE_URL=

JWT_SECRET_KEY=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

EMAIL_PROVIDER_API_KEY=
```

The complete configuration must include all required service-specific credentials and integration settings.

The database URLs must use the corresponding service-specific database users and logical database names.

## 11.3 Configuration Rules

* Keep secrets outside source code.
* Maintain a `.env.example` file containing variable names and safe placeholders.
* Exclude `.env` files from Git.
* Use separate configurations for development and automated testing.
* Never reuse real production credentials in local development.
* Validate required configuration during application startup.
* Do not print passwords, tokens, or provider secrets in logs.
* Use Jenkins credential management for CI secrets.

---

# 12. Jenkins CI Architecture

## 12.1 Purpose

Jenkins is used to automate the initial continuous integration workflow.

The CI pipeline verifies the codebase and executes automated tests.

The initial pipeline focuses on build and test verification rather than production deployment.

## 12.2 CI Pipeline Stages

1. Source code checkout.
2. Dependency installation.
3. Code formatting checks.
4. Linting and static checks.
5. Unit testing.
6. Integration testing where configured.
7. Docker image build verification.
8. Test report generation.
9. Pipeline result reporting.

## 12.3 Jenkins Pipeline Diagram

```mermaid
flowchart TD

    A(["Developer Pushes Code"]) --> B["GitHub Repository"]
    B --> C["Jenkins Pipeline Trigger"]
    C --> D["Checkout Source Code"]
    D --> E["Install Dependencies"]
    E --> F["Run Formatting and Linting"]

    F --> G{"Quality Checks Passed?"}

    G -- No --> H["Mark Pipeline Failed"]
    H --> Z(["End"])

    G -- Yes --> I["Run Unit Tests"]
    I --> J{"Unit Tests Passed?"}

    J -- No --> K["Publish Test Results"]
    K --> Z

    J -- Yes --> L["Run Integration Tests"]
    L --> M{"Integration Tests Passed?"}

    M -- No --> N["Publish Failure Results"]
    N --> Z

    M -- Yes --> O["Build Docker Images"]
    O --> P{"Build Successful?"}

    P -- No --> Q["Mark Build Failed"]
    Q --> Z

    P -- Yes --> R["Publish Build and Test Reports"]
    R --> S["Mark Pipeline Successful"]
    S --> Z
```

## 12.4 Jenkins Security

* Store credentials in Jenkins credential management.
* Do not expose secrets in pipeline logs.
* Restrict Jenkins administrator access.
* Use protected repository branches where appropriate.
* Restrict pipeline permissions.
* Avoid executing untrusted code with privileged credentials.

## 12.5 Initial Pipeline Scope

The initial Jenkins pipeline focuses on build and test verification.

Automated production deployment is deferred.

---

# 13. Application Startup and Deployment Workflow

## 13.1 Initial Setup

The local application deployment follows this general workflow:

1. Clone the project repository.
2. Configure local environment variables.
3. Build required Docker images.
4. Start the PostgreSQL container.
5. Verify PostgreSQL health.
6. Initialize required logical databases and service-specific users.
7. Execute service-specific Alembic migrations.
8. Start backend microservice containers.
9. Start the API Gateway.
10. Start the Django Admin Portal.
11. Verify application health and readiness endpoints.
12. Execute API and integration tests.
13. Verify external test integrations.
14. Verify the end-to-end demonstration workflows.

## 13.2 Startup Workflow Diagram

```mermaid
flowchart TD

    A(["Start"]) --> B["Clone Git Repository"]
    B --> C["Configure Environment"]
    C --> D["Build Docker Images"]
    D --> E["Start PostgreSQL Container"]
    E --> F["Check PostgreSQL Health"]

    F --> G{"Database Healthy?"}

    G -- No --> H["Inspect Database Logs"]
    H --> Z(["Stop and Resolve"])

    G -- Yes --> I["Initialize Logical Databases and Users"]
    I --> J["Run Service-Specific Alembic Migrations"]

    J --> K{"Migrations Successful?"}

    K -- No --> L["Resolve Migration Errors"]
    L --> Z

    K -- Yes --> M["Start Backend Microservices"]
    M --> N["Verify Service Readiness"]
    N --> O["Start API Gateway"]
    O --> P["Start Django Admin Portal"]
    P --> Q["Run Application Health Checks"]

    Q --> R{"All Required Components Healthy?"}

    R -- No --> S["Inspect Service and Container Logs"]
    S --> Z

    R -- Yes --> T["Run Integration Tests"]
    T --> U["Verify Demonstration Workflows"]
    U --> V(["Ready for Demonstration"])
```

## 13.3 Startup and Dependency Rules

* PostgreSQL must be healthy before database-dependent services start.
* Logical databases and users must exist before service migrations execute.
* Each service must run its own migrations.
* Application readiness must be verified independently of container startup.
* API Gateway routing must be verified after the backend services are available.
* Django Admin must be verified through its protected API integration.
* A failed dependency must not be treated as a successful application startup.

---

# 14. Health Checks and Monitoring

## 14.1 Application Health Checks

Each service should expose an appropriate health endpoint.

Example:

`GET /health`

The health endpoint indicates whether the application process is running.

A separate readiness endpoint should verify whether the service is ready to accept requests, including required dependency and database connectivity checks.

Example:

`GET /ready`

Health and readiness checks must not expose credentials or sensitive internal information.

## 14.2 Database Health Checks

The PostgreSQL container must use database readiness checks.

Database readiness must be checked before application migrations and startup.

## 14.3 Logging

Each container should write application logs to standard output and standard error.

Docker logs can be used during local debugging.

Logs should include:

* Timestamp.
* Log level.
* Service name.
* Correlation ID where applicable.
* Relevant request or workflow identifier.
* Error details without sensitive data.

## 14.4 Monitoring Requirements

Initial monitoring includes:

* Container status.
* Service health.
* Service readiness.
* PostgreSQL availability.
* Application errors.
* API Gateway errors.
* Jenkins build results.
* Payment reconciliation results.
* Background worker execution and failure status.

Advanced centralized monitoring is a future enhancement.

---

# 15. Data Persistence and Backup

## 15.1 Persistent Storage

PostgreSQL data must use Docker volumes.

Container recreation must not unintentionally delete database records.

The PostgreSQL volume must be managed independently of temporary application containers.

## 15.2 Backup Strategy

For the local demonstration environment:

* Take database backups before major schema changes.
* Maintain a recoverable copy of important demonstration data.
* Verify backup restoration when required.
* Protect backup files from unauthorized access.
* Avoid committing database backups containing sensitive information to GitHub.

## 15.3 Production Considerations

Future production deployment must include:

* Scheduled backups.
* Backup encryption.
* Retention policy.
* Restore testing.
* Disaster recovery planning.
* Database monitoring.
* Access-controlled backup storage.

Production backup values and retention periods remain pending.

---

# 16. Resource Management

## 16.1 Local Resource Considerations

The architecture contains thirteen business microservices, an API Gateway, a Django Admin Portal, and a shared PostgreSQL server.

Running all containers simultaneously can consume significant local memory, CPU, and disk resources.

Using one PostgreSQL server/container with separate logical databases reduces the initial local infrastructure overhead.

## 16.2 Resource Management Strategy

* Start only the required service groups during development.
* Use Docker Compose profiles where appropriate.
* Monitor container resource usage.
* Avoid unnecessary duplicate containers.
* Use health checks to control startup dependencies.
* Stop unused services when not required.
* Keep database volumes persistent.
* Avoid unnecessary background processes.

## 16.3 Deployment Staging

The application may be implemented, tested, and demonstrated in controlled stages.

The thirteen service boundaries and separate logical database ownership rules remain unchanged even when not all containers are running simultaneously.

---

# 17. Production Deployment Architecture

## 17.1 Scope

Production deployment is not part of the initial project-lead demonstration.

The initial objective is a complete local-development demonstration and project-lead review.

Production architecture will be designed after local implementation, testing, and project-lead approval.

## 17.2 Future Production Components

Potential production components include:

* Cloud infrastructure.
* HTTPS load balancer or reverse proxy.
* API Gateway deployment.
* Independently deployed microservices.
* Managed PostgreSQL infrastructure.
* Centralized secrets management.
* Secure object storage where required.
* Centralized logging and monitoring.
* Automated backup and recovery.
* CI/CD deployment pipeline.
* Production payment credentials.
* Production email integration.
* Approved external integrations.

## 17.3 Production Deployment Principles

* Use HTTPS.
* Restrict network access.
* Separate environments.
* Protect production credentials.
* Use controlled database migrations.
* Configure backups.
* Monitor application health.
* Maintain rollback procedures.
* Apply least-privilege access.
* Test deployment procedures before release.

No specific cloud provider or production hosting platform is selected in this document.

---

# 18. Deployment Architecture Constraints and Decisions

The initial deployment follows these approved architectural decisions:

| Area                          | Decision                                     |
| ----------------------------- | -------------------------------------------- |
| Architecture                  | Microservices                                |
| Repository                    | Monorepo                                     |
| Deployment target             | Local development and demonstration          |
| API Gateway                   | Separate infrastructure component            |
| Business services             | 13 independent microservices                 |
| Category management           | Part of Catalog Service                      |
| Admin Portal                  | Separate Django application                  |
| Admin communication           | Protected APIs through API Gateway           |
| Database technology           | PostgreSQL                                   |
| Initial PostgreSQL deployment | One server/container                         |
| Database isolation            | Separate logical database per owning service |
| Database credentials          | Service-specific                             |
| Database migrations           | Independent Alembic histories                |
| ORM                           | SQLAlchemy 2.x                               |
| Database driver               | Psycopg 3                                    |
| Internal communication        | Synchronous HTTP REST initially              |
| HTTP client                   | HTTPX                                        |
| Containerization              | Docker                                       |
| Local orchestration           | Docker Compose                               |
| CI                            | Jenkins                                      |
| Payment testing               | Razorpay Test Mode or controlled mock        |
| Currency                      | INR                                          |
| Email testing                 | Selected email testing provider              |
| Message broker                | Not mandatory initially                      |
| Production deployment         | Deferred                                     |

## 18.1 Additional Deployment Rules

* No separate Category Service is deployed.
* No mandatory Reporting Service is deployed initially.
* Reporting capabilities are accessed through protected APIs and the Django Admin Portal where required.
* API Gateway is not counted as a business microservice.
* No service may directly access another service's database.
* Each service owns its own data and migrations.
* Durable background work must use persisted work or event records and controlled processing.
* In-memory background tasks alone must not be relied upon for critical business workflows.
* Inter-service calls must use configured timeouts.
* Retries must be safe and limited to appropriate transient or idempotent operations.
* Distributed workflows must support explicit states, idempotency, and recovery or compensation.
* Payment testing must not store real card details.

---

# 19. Deployment Acceptance Criteria

The Deployment Architecture is ready for approval when:

* Deployment components are identified.
* All thirteen business microservices are correctly represented.
* API Gateway responsibility is documented.
* Docker container responsibilities are documented.
* Docker Compose strategy is documented.
* PostgreSQL deployment strategy is defined.
* Separate logical database ownership is documented.
* Service-specific database credentials are defined.
* Independent Alembic migration execution is documented.
* Internal networking is defined.
* Django Admin deployment is documented.
* External integrations are identified.
* Environment configuration is documented.
* Jenkins CI stages are defined.
* Application startup workflow is documented.
* Health and readiness checks are defined.
* Data persistence is addressed.
* Backup considerations are documented.
* Local resource considerations are documented.
* Production deployment is clearly identified as future scope.
* Deployment design is consistent with the approved system architecture.

---

# 20. Document Approval

**Document ID:** EC-DA-001
**Document Name:** Deployment Architecture Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Change Control:**

Any change affecting approved business requirements, user stories, payment rules, service ownership, database ownership, or system architecture decisions must be reviewed and formally approved before implementation.
