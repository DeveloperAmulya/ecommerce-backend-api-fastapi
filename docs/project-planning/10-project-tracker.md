# PROJECT TRACKER
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-PT-001 |
| Version | 1.0 |
| Related Document | EC-PC-001 |
| Status | Initial Baseline – To Be Maintained |

---

## 1. Purpose

The Project Tracker is the central document for monitoring project planning, documentation, design, development, testing and local delivery progress.

It records planned work, ownership, dependencies, status, dates and evidence.

## 2. Project Status Definitions

| Status | Meaning |
|---|---|
| Not Started | Work has not started |
| In Progress | Work is underway |
| Blocked | Work is waiting for a dependency |
| Under Review | Work is awaiting review |
| Completed | Acceptance conditions are satisfied |
| Deferred | Work has been postponed |
| Cancelled | Work is no longer required after approval |

## 3. Project Overview

| Metric | Current Value |
|---|---|
| Project Name | E-Commerce Backend API |
| Business Model | Single Vendor |
| Total Epics | 18 |
| Total User Stories | 187 |
| Initial Delivery | Local Development |
| Production Deployment | Deferred |
| Project Start Date | To be entered |
| Target Completion Date | To be approved |
| Project Owner | To be entered |
| Project Lead | To be entered |

## 4. Project Initiation and Planning Tracker

| Task ID | Task | Deliverable | Status | Owner | Evidence |
|---|---|---|---|---|---|
| PI-001 | Confirm repository and project structure | Repository baseline | Completed – reported | Project Owner | GitHub repository |
| PI-002 | Prepare Project Charter | EC-PC-001 | In Progress | Project Owner | Project Charter |
| PI-003 | Prepare Project Objectives | EC-PO-001 | In Progress | Project Owner | Objectives document |
| PI-004 | Prepare Project Scope | EC-PS-001 | In Progress | Project Owner | Scope document |
| PI-005 | Prepare Stakeholder Register | EC-SR-001 | In Progress | Project Owner | Stakeholder document |
| PI-006 | Prepare Assumptions and Constraints | EC-AC-001 | In Progress | Project Owner | Assumptions document |
| PI-007 | Prepare Technology Stack | EC-TS-001 | In Progress | Project Owner | Technology document |
| PI-008 | Prepare Milestone Plan | EC-MP-001 | In Progress | Project Owner | Milestone document |
| PI-009 | Prepare Risk Register | EC-RR-001 | In Progress | Project Owner | Risk document |
| PI-010 | Prepare Project Execution Plan | EC-PEP-001 | In Progress | Project Owner | Execution document |
| PI-011 | Prepare Project Tracker | EC-PT-001 | In Progress | Project Owner | This document |
| PI-012 | Review planning documents | Planning baseline | Not Started | Project Owner / Lead | Review record |
| PI-013 | Lock planning documentation | Approved baseline | Not Started | Project Owner / Lead | Approval record |

Note: "Completed – reported" means the user confirmed the activity; it is not an independent repository verification.

## 5. Requirements Documentation Tracker

| Task ID | Task | Status | Evidence |
|---|---|---|---|
| REQ-001 | Prepare SRS | Content added – reported | Requirement file |
| REQ-002 | Define 18 Epics | Reviewed | Epic documentation |
| REQ-003 | Prepare User Stories | Reviewed | Epic documentation |
| REQ-004 | Finalize User Stories | Locked – confirmed | Approved backlog baseline |
| REQ-005 | Review business rules | To verify | Business Rules document |
| REQ-006 | Prepare use cases | Not Started | Use Case document |
| REQ-007 | Prepare RTM | Not Started | RTM document |
| REQ-008 | Review requirement consistency | Not Started | Review record |

## 6. System Design Tracker

| Task ID | Task | Expected Deliverable | Status |
|---|---|---|---|
| SD-001 | Define system architecture | Architecture document | Not Started |
| SD-002 | Prepare HLD | High-Level Design | Not Started |
| SD-003 | Prepare LLD | Low-Level Design | Not Started |
| SD-004 | Prepare component diagram | Component diagram | Not Started |
| SD-005 | Prepare sequence diagrams | Sequence diagrams | Not Started |
| SD-006 | Prepare ER diagram | ERD | Not Started |
| SD-007 | Define database schema | Schema document | Not Started |
| SD-008 | Define indexes and constraints | Database design | Not Started |
| SD-009 | Define API contracts | API specification | Not Started |
| SD-010 | Prepare security design | Security document | Not Started |
| SD-011 | Review system design | Design approval | Not Started |

## 7. Testing Documentation Tracker

| Task ID | Task | Expected Deliverable | Status |
|---|---|---|---|
| QA-001 | Define test strategy | Test Strategy | Not Started |
| QA-002 | Prepare test plan | Test Plan | Not Started |
| QA-003 | Prepare test scenarios | Test Scenarios | Not Started |
| QA-004 | Prepare test cases | Test Cases | Not Started |
| QA-005 | Map stories to tests | Test Traceability | Not Started |
| QA-006 | Define test data | Test Data Plan | Not Started |
| QA-007 | Define quality gates | Quality Gate Document | Not Started |

## 8. Development Environment Tracker

| Task ID | Task | Expected Result | Status |
|---|---|---|---|
| DEV-001 | Verify Python environment | Python ready | Not Started |
| DEV-002 | Configure virtual environment | Isolated dependencies | Not Started |
| DEV-003 | Configure FastAPI | API starts locally | Not Started |
| DEV-004 | Configure Pydantic | Validation works | Not Started |
| DEV-005 | Configure PostgreSQL | Database accessible | Not Started |
| DEV-006 | Configure Psycopg 3 | Database connectivity | Not Started |
| DEV-007 | Configure SQLAlchemy | ORM connectivity | Not Started |
| DEV-008 | Configure Alembic | Migrations execute | Not Started |
| DEV-009 | Configure Django | Admin portal starts | Not Started |
| DEV-010 | Configure Pytest | Tests execute | Not Started |
| DEV-011 | Configure Docker | Containers build | Not Started |
| DEV-012 | Configure Docker Compose | Local services run | Not Started |
| DEV-013 | Configure Jenkins | Pipeline executes | Not Started |
| DEV-014 | Verify Git workflow | Changes sync with GitHub | Not Started |

## 9. Development Progress Tracker

The following is a summary tracker for the 18 approved Epics. Individual story progress must be maintained in a separate detailed backlog tracker.

| Epic ID | Epic Name | Story Count | Status |
|---|---|---:|---|
| EPIC-01 | Authentication and Authorization | 14 | Not Started |
| EPIC-02 | User and Address Management | 10 | Not Started |
| EPIC-03 | Product Management | 15 | Not Started |
| EPIC-04 | Category Management | 8 | Not Started |
| EPIC-05 | Inventory Management | 10 | Not Started |
| EPIC-06 | Shopping Cart Management | 10 | Not Started |
| EPIC-07 | Wishlist Management | 6 | Not Started |
| EPIC-08 | Order Management | 12 | Not Started |
| EPIC-09 | Payment Management | 12 | Not Started |
| EPIC-10 | Coupon and Discount Management | 10 | Not Started |
| EPIC-11 | Product Reviews and Ratings | 8 | Not Started |
| EPIC-12 | Admin Dashboard and Reporting | 12 | Not Started |
| EPIC-13 | Pricing, Tax and Shipping | 9 | Not Started |
| EPIC-14 | Returns and Refunds | 10 | Not Started |
| EPIC-15 | Notification Management | 7 | Not Started |
| EPIC-16 | Application Architecture and Database Foundation | 10 | Not Started |
| EPIC-17 | Quality Assurance and Performance | 10 | Not Started |
| EPIC-18 | Deployment and DevOps | 14 | Not Started |
| **Total** | **18 Epics** | **187** | **Not Started** |

## 10. Local Release and Approval Tracker

| Task ID | Task | Status |
|---|---|---|
| REL-001 | Verify all required local services | Not Started |
| REL-002 | Run database migrations | Not Started |
| REL-003 | Execute automated tests | Not Started |
| REL-004 | Complete regression validation | Not Started |
| REL-005 | Validate Docker execution | Not Started |
| REL-006 | Validate Jenkins pipeline | Not Started |
| REL-007 | Prepare test report | Not Started |
| REL-008 | Prepare demonstration | Not Started |
| REL-009 | Conduct project-lead review | Not Started |
| REL-010 | Record feedback | Not Started |
| REL-011 | Record lead approval | Not Started |
| REL-012 | Decide production planning next step | Deferred until approval |

## 11. Weekly Progress Report Template

| Field | Details |
|---|---|
| Reporting Period | To be entered |
| Planned Activities | To be entered |
| Completed Activities | To be entered |
| Work In Progress | To be entered |
| Blockers | To be entered |
| Risks | To be entered |
| Defects | To be entered |
| Next Period Plan | To be entered |
| Lead Feedback | To be entered |

## 12. Change Request Tracker

| Change Request ID | Description | Impact | Approval | Status |
|---|---|---|---|---|
| CR-001 | To be entered | To be assessed | Pending | Not Started |

## 13. Project Completion Metrics

Track these metrics throughout the project:

- Total Epics.
- Total User Stories.
- Stories completed.
- Stories in progress.
- Stories blocked.
- Stories accepted.
- Test cases executed.
- Tests passed.
- Tests failed.
- Open critical defects.
- Open high-priority defects.
- Completed milestones.
- Open risks.
- Approved change requests.

Completion percentages should be calculated from verified accepted work, not merely from files created or code committed.

## 14. Tracker Maintenance Rules

1. Update task status when work changes.
2. Record actual completion dates.
3. Link deliverables to their document paths.
4. Link implementation work to User Story IDs.
5. Record blockers and dependencies.
6. Record review feedback.
7. Update risks when conditions change.
8. Preserve historical status where practical.
9. Do not mark work complete before its acceptance conditions are met.
10. Keep the tracker synchronized with GitHub documentation.

**Document Status:** Initial Baseline – To Be Reviewed and Maintained