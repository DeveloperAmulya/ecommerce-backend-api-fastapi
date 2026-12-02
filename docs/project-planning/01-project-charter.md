# PROJECT CHARTER
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-PC-001 |
| Document Name | Project Charter |
| Version | 1.0 |
| Project Name | E-Commerce Backend API |
| Project Type | Backend Application Development |
| Business Model | Single Vendor |
| Architecture | Modular Monolith |
| Initial Delivery Target | Local Development and Validation |
| Status | Draft – Pending Review |

---

## 1. Project Overview

The E-Commerce Backend API is a production-style backend application designed to support an online shopping platform operated by a single business/vendor.

The application will provide customers with the ability to register, authenticate, browse products, manage shopping carts and wishlists, place orders, make payments, track deliveries, request returns and refunds, and submit product reviews.

The platform will provide administrative capabilities for managing customers, products, categories, inventory, orders, payments, promotions, returns, and business reports.

The project will be developed using Python, FastAPI, Pydantic, PostgreSQL, SQLAlchemy, Psycopg 3, Django, Docker, Jenkins, Git and GitHub.

The initial project delivery will focus on local development, functional validation, automated testing, technical documentation, and demonstration to the project lead. Production deployment will be considered only after the local implementation is reviewed and approved.

## 2. Business Background

The project represents a centralized online shopping business.

A single company owns and operates the platform. There are no independent sellers or marketplace participants.

The business is responsible for:

- Maintaining the product catalog.
- Managing product categories and variants.
- Maintaining product prices.
- Managing inventory and stock availability.
- Processing customer orders.
- Managing payments and refunds.
- Configuring discounts and coupons.
- Managing shipping and delivery information.
- Handling customer returns and support.
- Monitoring business performance.

The system will centralize these activities through a backend application and an internal administration portal.

## 3. Project Purpose

The purpose of this project is to design and develop a complete backend application that demonstrates practical backend engineering skills expected from an experienced backend developer.

The implementation should demonstrate:

- REST API design.
- Python application development.
- FastAPI application architecture.
- Pydantic validation.
- Relational database design.
- PostgreSQL transaction management.
- SQLAlchemy ORM.
- Psycopg 3 database connectivity.
- Authentication and authorization.
- Business logic separation.
- Database concurrency handling.
- Payment and order lifecycle management.
- Automated testing.
- Containerization.
- CI/CD practices.
- Technical documentation.

## 4. Project Objectives

The project aims to:

1. Build a secure and maintainable single-vendor e-commerce backend.
2. Implement the approved functional requirements.
3. Establish a modular and layered backend architecture.
4. Design a normalized and reliable PostgreSQL database.
5. Implement secure customer and staff access.
6. Support complete shopping and order workflows.
7. Prevent inventory overselling through transaction-safe operations.
8. Integrate a payment provider using its supported sandbox environment.
9. Provide an internal Django administration portal.
10. Establish automated testing and code-quality checks.
11. Containerize the application for repeatable local execution.
12. Demonstrate the completed application to the project lead.

## 5. Project Scope Summary

The project includes:

- Authentication and authorization.
- Customer and address management.
- Product and category management.
- Inventory management.
- Shopping cart and wishlist.
- Order management.
- Payment management.
- Coupon and discount management.
- Pricing, tax and shipping.
- Product reviews and ratings.
- Returns and refunds.
- Notification management.
- Administration and reporting.
- Application architecture and database foundation.
- Quality assurance and performance testing.
- Deployment and DevOps preparation for the agreed local delivery target.

Detailed boundaries are defined in the separate Project Scope document.

## 6. Business Model

**Single-Vendor E-Commerce**

The platform will be operated by one business.

The company owns and controls all catalog, pricing, inventory, order fulfillment and customer operations.

The initial system will not support:

- Seller registration.
- Seller onboarding.
- Seller-specific dashboards.
- Seller commissions.
- Seller payouts.
- Marketplace order splitting.
- Independent seller inventory.

## 7. Project Architecture

The application will follow a Modular Monolith architecture.

### FastAPI Application

FastAPI will be the primary backend application responsible for:

- Customer-facing REST APIs.
- Authentication and authorization.
- Product and category operations.
- Cart and wishlist operations.
- Inventory and order operations.
- Payment and refund integration.
- Business rules and validations.
- Database operations.

### Django Administration Portal

Django will provide the internal administration interface.

It will consume protected FastAPI APIs for core business operations. Core business rules will remain in the FastAPI application to avoid duplicated business logic.

### Database

PostgreSQL will be the primary relational database.

SQLAlchemy 2.x and Psycopg 3 will provide ORM and database connectivity.

Alembic will manage database schema migrations.

### DevOps

Docker will provide a repeatable local application environment.

Jenkins will support automated build, test and quality-validation workflows.

Git and GitHub will provide source control and collaboration history.

## 8. Key Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Project Owner / Developer | Project execution and technical decisions |
| Project Lead | Review, feedback and approval |
| Business Representative | Business rules and process validation |
| QA Reviewer | Quality and test validation |
| End Customer | Uses shopping functionality |
| Administrator | Manages business operations |
| External Payment Provider | Payment processing |
| Shipping Provider / Simulator | Shipment and tracking integration |

For this portfolio project, multiple responsibilities may be performed by the same person.

## 9. Key Deliverables

1. Project planning documentation.
2. Approved Software Requirements Specification.
3. Approved Agile backlog.
4. Requirements Traceability Matrix.
5. System architecture documentation.
6. Database design and ER diagrams.
7. API design documentation.
8. FastAPI application.
9. Django administration portal.
10. Automated test suite.
11. Docker configuration.
12. Jenkins pipeline configuration.
13. Local execution and setup guide.
14. Test reports.
15. Final project demonstration and handover documentation.

## 10. Project Constraints

- The initial delivery target is local development and validation.
- The application will follow a single-vendor model.
- The approved technology stack will be used.
- PostgreSQL will be the primary database.
- FastAPI will own the main business logic.
- Django will provide the internal administration interface.
- User stories are treated as a locked baseline.
- Changes to approved requirements require formal change review.
- External payment integrations will initially use sandbox credentials.
- Production infrastructure and hosting are outside the initial delivery target.

## 11. Project Success Criteria

The project will be considered successful when:

- All agreed requirements are implemented or explicitly recorded as deferred.
- Critical customer workflows function correctly.
- Authentication and authorization work as expected.
- Inventory operations prevent overselling.
- Order and payment states are handled correctly.
- Payment and refund operations are idempotent.
- Database constraints and transactions protect business data.
- Automated tests pass against the agreed quality gates.
- The application runs in the local environment.
- Docker-based local execution works.
- Jenkins quality-validation workflow works.
- Technical documentation is complete.
- The project can be demonstrated to the project lead.
- Project-lead feedback and approval are recorded.

## 12. Delivery Approach

The project will follow an iterative Agile development approach.

Work will be organized using Epics and User Stories.

Each story will be implemented with:

- Requirement reference.
- Acceptance criteria.
- Dependencies.
- Implementation.
- Unit and integration tests.
- Code review.
- Documentation updates.
- Git commit and push.

## 13. Project Approval

| Approval Role | Name | Status | Date |
|---|---|---|---|
| Project Owner / Developer | To be entered | Pending | TBD |
| Project Lead | To be entered | Pending | TBD |

**Document Status:** Draft – Pending Review

**Document ID:** EC-PC-001