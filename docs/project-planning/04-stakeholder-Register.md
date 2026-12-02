# STAKEHOLDER REGISTER
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-SR-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Draft – Pending Review |

---

## 1. Purpose

The Stakeholder Register identifies the individuals, groups and external parties that influence, participate in, use or review the project.

It defines their responsibilities, interests, influence and communication requirements.

## 2. Stakeholder Identification

| ID | Stakeholder | Role | Interest |
|---|---|---|---|
| STK-01 | Project Owner / Developer | Project execution | Successful project completion |
| STK-02 | Project Lead | Technical review and approval | Quality, architecture and delivery |
| STK-03 | Business Representative | Business requirements | Correct business workflows |
| STK-04 | Backend Developer | Backend implementation | Maintainable and reliable APIs |
| STK-05 | Database Designer | Database design | Data integrity and performance |
| STK-06 | QA Engineer | Quality validation | Correctness and defect prevention |
| STK-07 | DevOps Engineer | Local automation | Repeatable builds and execution |
| STK-08 | Customer | End user | Secure and convenient shopping |
| STK-09 | Administrator | Platform operator | Complete business control |
| STK-10 | Catalog Manager | Product operations | Product and category management |
| STK-11 | Inventory Manager | Stock operations | Accurate stock management |
| STK-12 | Order Manager | Order operations | Correct order processing |
| STK-13 | Customer Support Staff | Customer assistance | Customer and order support |
| STK-14 | Payment Provider | External service | Secure payment processing |
| STK-15 | Shipping Provider / Simulator | External service | Shipment and tracking updates |
| STK-16 | Email Provider | External service | Notification delivery |

One person may perform multiple project roles in the initial development.

## 3. Stakeholder Responsibilities

### STK-01 – Project Owner / Developer

Responsibilities:
- Define project direction.
- Maintain project documentation.
- Review and implement requirements.
- Maintain the GitHub repository.
- Coordinate project activities.
- Track risks and issues.
- Prepare demonstrations.
- Maintain technical documentation.

### STK-02 – Project Lead

Responsibilities:
- Review project scope.
- Review architecture and design.
- Evaluate technical implementation.
- Provide feedback.
- Review test results.
- Review the completed local application.
- Approve or request changes before production planning.

### STK-03 – Business Representative

Responsibilities:
- Validate business rules.
- Clarify order and payment workflows.
- Confirm pricing and tax requirements.
- Confirm cancellation, return and refund policies.
- Validate acceptance criteria.

### STK-04 – Backend Developer

Responsibilities:
- Implement FastAPI APIs.
- Develop services and repositories.
- Implement Pydantic schemas.
- Integrate database operations.
- Integrate external providers.
- Write automated tests.

### STK-05 – Database Designer

Responsibilities:
- Design entities and relationships.
- Prepare ER diagrams.
- Define constraints and indexes.
- Review normalization.
- Define migration strategy.
- Review query performance.

### STK-06 – QA Engineer

Responsibilities:
- Prepare test cases.
- Validate acceptance criteria.
- Perform API testing.
- Perform integration testing.
- Test concurrency-sensitive operations.
- Validate payment workflows.
- Report defects and regression results.

### STK-07 – DevOps Engineer

Responsibilities:
- Prepare Docker configuration.
- Maintain local service configuration.
- Configure Jenkins.
- Automate quality checks.
- Maintain local setup documentation.

### STK-08 – Customer

Responsibilities:
- Register and authenticate.
- Browse products.
- Manage cart and wishlist.
- Place orders.
- Make payments.
- Track orders.
- Request returns.
- Submit reviews.

### STK-09 – Administrator

Responsibilities:
- Manage platform operations.
- Manage staff permissions.
- Monitor business activities.
- Review audit records.
- Access authorized reports.

### STK-10 to STK-13 – Operational Staff

Responsibilities are limited to their assigned catalog, inventory, order or customer-support permissions.

### STK-14 to STK-16 – External Providers

Responsibilities:
- Payment provider: process payment and refund requests and provide verified transaction updates.
- Shipping provider/simulator: provide shipment and tracking information.
- Email provider: accept and process notification requests.

The application must not assume an external provider response is successful without appropriate verification.

## 4. Stakeholder Influence and Engagement

| Stakeholder | Influence | Interest | Engagement Strategy |
|---|---|---|---|
| Project Owner | High | High | Continuous involvement |
| Project Lead | High | High | Milestone reviews and approval |
| Business Representative | High | High | Requirement and workflow reviews |
| Development Team | High | High | Daily implementation coordination |
| QA Engineer | Medium | High | Test planning and release validation |
| DevOps Engineer | Medium | High | Environment and pipeline reviews |
| Customer | Medium | High | Validate customer workflows |
| Administrator | High | High | Validate admin workflows |
| External Providers | Medium | Medium | Integration documentation and sandbox testing |

## 5. Communication Plan

| Communication | Participants | Frequency | Output |
|---|---|---|---|
| Project progress review | Owner and Lead | At agreed milestones | Progress summary |
| Requirement review | Owner and Business Representative | During documentation | Approved requirements |
| Architecture review | Owner and Lead | At design milestones | Design feedback |
| Development review | Owner and Lead | At agreed intervals | Implementation status |
| QA review | Developer and QA | During testing | Test and defect reports |
| Demonstration | Owner and Lead | At local release | Demo feedback |
| Approval review | Owner and Lead | Before production planning | Approval record |

## 6. Stakeholder Approval Matrix

| Deliverable | Responsible | Reviewer / Approver |
|---|---|---|
| Project planning | Project Owner | Project Lead |
| Business requirements | Project Owner | Business Representative / Lead |
| Architecture | Project Owner | Project Lead |
| Database design | Project Owner | Project Lead |
| API design | Project Owner | Project Lead |
| Test strategy | Project Owner | Project Lead / QA Reviewer |
| Local implementation | Project Owner | Project Lead |
| Final local demonstration | Project Owner | Project Lead |

## 7. Stakeholder Register Maintenance

The register should be updated when:

- A stakeholder joins or leaves.
- Responsibilities change.
- A new external provider is selected.
- Approval authority changes.
- Project governance changes.

**Document Status:** Draft – Pending Review