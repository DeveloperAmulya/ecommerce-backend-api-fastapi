# ASSUMPTIONS AND CONSTRAINTS
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-AC-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Draft – Pending Review |

---

## 1. Purpose

This document records the assumptions and constraints that influence project planning, architecture, development, testing and delivery.

Assumptions are conditions treated as valid for planning until confirmed.

Constraints are limitations that the project must respect.

## 2. Project Assumptions

### 2.1 Business Assumptions

| ID | Assumption | Impact if Incorrect |
|---|---|---|
| ASM-001 | The platform follows a single-vendor business model. | Business and database design may need changes. |
| ASM-002 | One company controls catalog, prices and inventory. | Ownership and permissions may change. |
| ASM-003 | Customers must authenticate before checkout. | Checkout workflow may change. |
| ASM-004 | One logical centralized inventory pool is used initially. | Inventory architecture may need extension. |
| ASM-005 | Product variants represent sellable inventory units. | SKU and stock design may change. |
| ASM-006 | Order records preserve product and pricing snapshots. | Historical reporting and order design may change. |
| ASM-007 | Customers can manage delivery addresses. | Checkout address workflow may change. |
| ASM-008 | Returns and refunds follow controlled approval workflows. | Operational workflow may change. |
| ASM-009 | Business policies are configurable where practical. | Configuration requirements may increase. |

### 2.2 Technical Assumptions

| ID | Assumption | Impact if Incorrect |
|---|---|---|
| ASM-010 | Python is the primary backend language. | Technology and implementation changes. |
| ASM-011 | FastAPI owns customer-facing and core business APIs. | Architecture changes. |
| ASM-012 | Django provides the internal admin interface. | Admin integration changes. |
| ASM-013 | Django uses protected FastAPI APIs for core business operations. | Integration design changes. |
| ASM-014 | PostgreSQL is the primary relational database. | Data layer changes. |
| ASM-015 | SQLAlchemy 2.x is used as the ORM. | Repository and model implementation changes. |
| ASM-016 | Psycopg 3 is used for PostgreSQL connectivity. | Connection configuration changes. |
| ASM-017 | Alembic manages schema migrations. | Database lifecycle changes. |
| ASM-018 | Docker supports repeatable local execution. | Environment setup changes. |
| ASM-019 | Jenkins supports CI and quality validation. | Automation approach changes. |
| ASM-020 | Pytest is the primary test framework. | Test tooling changes. |
| ASM-021 | External integrations provide sandbox or test modes where available. | Integration testing may require mocks or simulators. |

### 2.3 Delivery Assumptions

| ID | Assumption | Impact if Incorrect |
|---|---|---|
| ASM-022 | The first delivery is local, not production-hosted. | Infrastructure and security scope increases. |
| ASM-023 | The project owner performs most implementation activities. | Schedule and resource estimates change. |
| ASM-024 | The project lead can review major deliverables. | Approval schedule may be delayed. |
| ASM-025 | The approved backlog is the implementation baseline. | Formal change control is required. |
| ASM-026 | Required development tools can be installed locally. | Alternative setup may be needed. |

## 3. Business Constraints

| ID | Constraint |
|---|---|
| CON-001 | The initial business model must remain single-vendor. |
| CON-002 | Seller onboarding and seller payouts are excluded. |
| CON-003 | Customers cannot assign themselves administrative roles. |
| CON-004 | Checkout requires authentication. |
| CON-005 | Historical order records must not depend on mutable product data. |
| CON-006 | Payment success must be verified through a trusted provider response or verified webhook. |
| CON-007 | Raw card numbers and CVV must not be stored by the application. |
| CON-008 | Inventory operations must prevent overselling. |
| CON-009 | Refund amounts must not exceed the remaining refundable amount. |
| CON-010 | Approved user stories cannot be silently modified. |

## 4. Technical Constraints

| ID | Constraint |
|---|---|
| CON-011 | Python is the main programming language. |
| CON-012 | FastAPI is the primary backend framework. |
| CON-013 | Pydantic is used for request and response validation. |
| CON-014 | PostgreSQL is the primary database. |
| CON-015 | SQLAlchemy 2.x and Psycopg 3 are used for database access. |
| CON-016 | Alembic manages database schema changes. |
| CON-017 | Django provides the internal admin portal. |
| CON-018 | Docker is used for local containerization. |
| CON-019 | Jenkins is used for the agreed CI workflow. |
| CON-020 | GitHub is the source-control repository. |

## 5. Delivery Constraints

| ID | Constraint |
|---|---|
| CON-021 | Initial delivery is limited to local development and validation. |
| CON-022 | Production deployment is deferred until project-lead approval. |
| CON-023 | Live payment processing is excluded from initial development validation. |
| CON-024 | External service credentials must be kept outside source control. |
| CON-025 | Documentation must be reviewed before the development baseline is locked. |

## 6. Dependencies

| Dependency ID | Dependency | Impact |
|---|---|---|
| DEP-001 | Project requirement approval | Controls implementation scope |
| DEP-002 | Payment provider selection | Controls payment integration design |
| DEP-003 | Email provider selection | Controls notification integration |
| DEP-004 | Shipping approach selection | Controls shipment integration |
| DEP-005 | Database design approval | Controls model and migration implementation |
| DEP-006 | Local development environment | Required for application execution |
| DEP-007 | Project lead availability | Required for review and approval |
| DEP-008 | External sandbox availability | Required for integration testing |

## 7. Open Decisions

The following items remain subject to business or technical confirmation:

1. Payment provider selection.
2. Email provider selection.
3. Shipping integration or simulator.
4. Return window in days.
5. SQLAlchemy synchronous or asynchronous database access.
6. Inventory reservation duration.
7. Payment retry and unknown-status handling policies.
8. Exact tax and shipping configuration.
9. Local Jenkins hosting and execution approach.
10. Final local test and performance thresholds.

These decisions should be resolved in the relevant requirements, architecture or technical-design documents.

## 8. Change Management

If an assumption becomes invalid or a constraint changes:

- Record the issue.
- Identify impacted documents.
- Analyze functional and technical impact.
- Update the risk register if necessary.
- Obtain approval.
- Update the relevant baseline versions.

**Document Status:** Draft – Pending Review