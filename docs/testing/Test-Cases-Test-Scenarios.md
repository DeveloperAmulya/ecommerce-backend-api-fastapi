# Test Cases and Test Scenarios
## E-Commerce Backend API – Online Shopping Management System

**Document ID:** EC-TCS-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Project ID:** EC-001  
**Architecture:** Microservices  
**Backend Framework:** FastAPI  
**Admin Portal:** Django  
**Testing Framework:** Pytest  
**Database:** PostgreSQL  
**API Version:** `/api/v1/`

---

# 1. Document Purpose

This document defines the test scenarios and test cases for the E-Commerce Backend API.

It identifies the conditions under which the application must be tested and specifies the expected behaviour for valid, invalid, boundary and exceptional inputs.

The document covers the 18 approved project Epics and provides test coverage for:

- Functional requirements.
- REST API endpoints.
- Authentication and authorization.
- Business workflows.
- Database operations.
- Microservice integration.
- Payment and refund operations.
- Admin operations.
- Error handling.
- Security-related scenarios.

Each test case must be traceable to its corresponding approved Epic, user story and acceptance criteria.

# 2. Testing Scope

The following testing types are covered:

1. Positive Testing
2. Negative Testing
3. Boundary Value Testing
4. Functional Testing
5. API Testing
6. Authentication Testing
7. Authorization Testing
8. Database Testing
9. Integration Testing
10. Transaction Testing
11. Concurrency Testing
12. Payment Testing
13. Webhook Testing
14. Admin Portal Testing
15. Regression Testing
16. Security Testing

# 3. Test Case Format

Every test case must follow a consistent format.

| Field | Description |
|---|---|
| Test Case ID | Unique identifier |
| Epic ID | Related project Epic |
| User Story ID | Related approved user story |
| Test Scenario | Scenario being validated |
| Test Description | Purpose of the test |
| Preconditions | Conditions required before execution |
| Test Data | Input data required |
| Execution Steps | Steps to execute |
| Expected Result | Expected application behaviour |
| Actual Result | Observed application behaviour |
| Priority | Test execution priority |
| Status | Not Run, Pass, Fail or Blocked |
| Defect ID | Related defect, if any |

## 3.1 Test Case Naming Convention

Use the following format:

`TC-[EPIC-ID]-[NUMBER]`

Examples:

- `TC-EPIC-01-001`
- `TC-EPIC-01-002`
- `TC-EPIC-02-001`
- `TC-EPIC-09-001`

These are proposed test case identifiers. They are not replacements for the approved user story IDs.

## 3.2 Test Scenario Naming Convention

Use:

`TS-[EPIC-ID]-[NUMBER]`

Example:

`TS-EPIC-09-001`

# 4. Test Priority

| Priority | Description |
|---|---|
| P0 | Critical business workflow or security validation |
| P1 | High-impact functional validation |
| P2 | Normal functional validation |
| P3 | Low-impact or optional validation |

Test priority is separate from the priority assigned to an approved user story or defect.

# 5. EPIC-01 – Authentication and Authorization

**Testing Objective:** Verify registration, login, token handling, password operations, authentication and authorization controls.

## 5.1 Registration Scenarios

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-01-001 | Register with valid customer details | Positive | Customer account is created | P0 |
| TC-EPIC-01-002 | Register with an already registered email | Negative | Duplicate registration is rejected | P1 |
| TC-EPIC-01-003 | Register with invalid email format | Negative | Validation error is returned | P1 |
| TC-EPIC-01-004 | Register without a required field | Negative | Required-field validation is returned | P1 |
| TC-EPIC-01-005 | Register with a password below minimum length | Boundary | Password validation fails | P1 |
| TC-EPIC-01-006 | Register with a password at the minimum boundary | Boundary | Behaviour follows password policy | P1 |
| TC-EPIC-01-007 | Register with an invalid password format | Negative | Password policy validation is returned | P1 |

## 5.2 Login Scenarios

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-01-008 | Login with valid credentials | Positive | Authentication succeeds | P0 |
| TC-EPIC-01-009 | Login with incorrect password | Negative | Authentication is rejected | P0 |
| TC-EPIC-01-010 | Login with an unregistered email | Negative | Authentication is rejected | P1 |
| TC-EPIC-01-011 | Login with missing credentials | Negative | Validation error is returned | P1 |
| TC-EPIC-01-012 | Login with inactive account | Negative | Access follows account status policy | P1 |

## 5.3 Token and Authorization Scenarios

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-01-013 | Access protected API using valid access token | Positive | Request is authorized | P0 |
| TC-EPIC-01-014 | Access protected API without token | Negative | Unauthorized response is returned | P0 |
| TC-EPIC-01-015 | Access API using expired token | Negative | Authentication is rejected | P0 |
| TC-EPIC-01-016 | Refresh token using valid refresh token | Positive | New access token is issued | P1 |
| TC-EPIC-01-017 | Refresh using invalid refresh token | Negative | Refresh request is rejected | P1 |
| TC-EPIC-01-018 | Logout and reuse invalidated token where revocation is supported | Negative | Revoked credentials cannot be used | P1 |
| TC-EPIC-01-019 | Customer accesses administrator endpoint | Authorization | Access is forbidden | P0 |
| TC-EPIC-01-020 | Modify JWT claims or signature | Security | Invalid token is rejected | P0 |

# 6. EPIC-02 – User and Address Management

**Testing Objective:** Validate customer profile operations, address management and customer ownership.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-02-001 | Retrieve own customer profile | Positive | Correct profile is returned | P1 |
| TC-EPIC-02-002 | Update profile using valid data | Positive | Profile is updated | P1 |
| TC-EPIC-02-003 | Update profile using invalid data | Negative | Validation error is returned | P1 |
| TC-EPIC-02-004 | Retrieve another customer's profile | Authorization | Access is denied | P0 |
| TC-EPIC-02-005 | Create address with valid details | Positive | Address is created | P1 |
| TC-EPIC-02-006 | Create address with missing required fields | Negative | Validation error is returned | P1 |
| TC-EPIC-02-007 | Update an existing address | Positive | Address is updated | P1 |
| TC-EPIC-02-008 | Delete an address belonging to another customer | Authorization | Operation is rejected | P0 |
| TC-EPIC-02-009 | Retrieve address list | Positive | Only authorized customer's addresses are returned | P1 |
| TC-EPIC-02-010 | Set or change default address | Functional | Default-address rules are respected | P1 |

# 7. EPIC-03 – Product Management

**Testing Objective:** Validate product creation, retrieval, updates, deletion or status management, search and product data validation.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-03-001 | Create product with valid data | Positive | Product is created | P1 |
| TC-EPIC-03-002 | Create product without product name | Negative | Validation error is returned | P1 |
| TC-EPIC-03-003 | Create product with invalid price | Negative | Price validation fails | P1 |
| TC-EPIC-03-004 | Create product with negative quantity | Negative | Invalid quantity is rejected | P1 |
| TC-EPIC-03-005 | Retrieve existing product | Positive | Correct product is returned | P1 |
| TC-EPIC-03-006 | Retrieve nonexistent product | Negative | Not-found response is returned | P2 |
| TC-EPIC-03-007 | Update product information | Positive | Product is updated | P1 |
| TC-EPIC-03-008 | Update product using invalid category reference | Negative | Invalid reference is rejected | P1 |
| TC-EPIC-03-009 | Search products using valid keyword | Functional | Matching products are returned | P1 |
| TC-EPIC-03-010 | Search products using unmatched keyword | Negative | Empty result is returned appropriately | P2 |
| TC-EPIC-03-011 | Filter products by category | Functional | Matching products are returned | P1 |
| TC-EPIC-03-012 | Sort products by supported field | Functional | Results follow requested order | P2 |
| TC-EPIC-03-013 | Request product list with invalid pagination values | Negative | Validation error or documented default is applied | P2 |
| TC-EPIC-03-014 | Upload unsupported image format | Negative | File validation fails | P2 |
| TC-EPIC-03-015 | Customer attempts product creation | Authorization | Access is forbidden | P0 |

# 8. EPIC-04 – Category Management

**Testing Objective:** Validate category creation, retrieval, updates, deletion and product-category relationships.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-04-001 | Create category with valid data | Positive | Category is created | P1 |
| TC-EPIC-04-002 | Create category with duplicate unique value | Negative | Duplicate is rejected where uniqueness applies | P1 |
| TC-EPIC-04-003 | Create category without required name | Negative | Validation error is returned | P1 |
| TC-EPIC-04-004 | Retrieve category | Positive | Correct category is returned | P2 |
| TC-EPIC-04-005 | Update category | Positive | Category is updated | P1 |
| TC-EPIC-04-006 | Delete category associated with products | Negative | Approved deletion policy is enforced | P1 |
| TC-EPIC-04-007 | Retrieve products for a category | Functional | Associated products are returned | P2 |
| TC-EPIC-04-008 | Customer attempts category administration | Authorization | Access is forbidden | P0 |

# 9. EPIC-05 – Inventory Management

**Testing Objective:** Verify stock availability, inventory updates, reservations and consistency.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-05-001 | Retrieve available stock | Positive | Correct availability is returned | P1 |
| TC-EPIC-05-002 | Update stock with valid quantity | Positive | Inventory is updated | P1 |
| TC-EPIC-05-003 | Update stock with negative quantity | Negative | Invalid update is rejected | P1 |
| TC-EPIC-05-004 | Reserve available stock | Positive | Stock is reserved correctly | P0 |
| TC-EPIC-05-005 | Reserve more than available stock | Negative | Reservation is rejected | P0 |
| TC-EPIC-05-006 | Purchase the last available unit | Boundary | Stock does not become negative | P0 |
| TC-EPIC-05-007 | Concurrent purchase of the last unit | Concurrency | Only valid stock allocation succeeds | P0 |
| TC-EPIC-05-008 | Release a valid reservation | Positive | Reserved quantity is released | P1 |
| TC-EPIC-05-009 | Duplicate stock reservation request | Idempotency | Duplicate allocation is prevented | P0 |
| TC-EPIC-05-010 | Customer attempts inventory administration | Authorization | Access is forbidden | P0 |

# 10. EPIC-06 – Shopping Cart Management

**Testing Objective:** Verify cart operations, quantity changes, product availability and cart calculations.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-06-001 | Retrieve empty cart | Positive | Empty cart is returned | P2 |
| TC-EPIC-06-002 | Add available product to cart | Positive | Cart item is created | P0 |
| TC-EPIC-06-003 | Add nonexistent product | Negative | Product is rejected | P1 |
| TC-EPIC-06-004 | Add unavailable product | Negative | Product cannot be added for purchase | P0 |
| TC-EPIC-06-005 | Add product with zero quantity | Boundary | Invalid quantity is rejected | P1 |
| TC-EPIC-06-006 | Add product with negative quantity | Negative | Invalid quantity is rejected | P1 |
| TC-EPIC-06-007 | Update cart item quantity | Positive | Quantity is updated | P1 |
| TC-EPIC-06-008 | Update quantity beyond allowed stock | Negative | Request is rejected | P0 |
| TC-EPIC-06-009 | Remove cart item | Positive | Item is removed | P1 |
| TC-EPIC-06-010 | Retrieve another customer's cart | Authorization | Access is denied | P0 |

# 11. EPIC-07 – Wishlist Management

**Testing Objective:** Validate wishlist creation, retrieval, item addition and removal.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-07-001 | Retrieve wishlist | Positive | Customer wishlist is returned | P2 |
| TC-EPIC-07-002 | Add existing product to wishlist | Positive | Product is added | P2 |
| TC-EPIC-07-003 | Add nonexistent product | Negative | Request is rejected | P2 |
| TC-EPIC-07-004 | Add duplicate product | Negative | Duplicate behaviour follows approved rule | P2 |
| TC-EPIC-07-005 | Remove wishlist item | Positive | Item is removed | P2 |
| TC-EPIC-07-006 | Access another customer's wishlist | Authorization | Access is denied | P0 |

# 12. EPIC-08 – Order Management

**Testing Objective:** Validate checkout, order creation, order details, order lifecycle and customer cancellation.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-08-001 | Create order using valid checkout data | Positive | Order is created in the approved initial state | P0 |
| TC-EPIC-08-002 | Checkout with empty cart | Negative | Checkout is rejected | P0 |
| TC-EPIC-08-003 | Checkout without authentication | Authorization | Request is rejected | P0 |
| TC-EPIC-08-004 | Checkout with unavailable stock | Negative | Order cannot proceed incorrectly | P0 |
| TC-EPIC-08-005 | Checkout with invalid address | Negative | Validation error is returned | P1 |
| TC-EPIC-08-006 | Verify order item price snapshot | Functional | Order preserves the approved checkout price | P0 |
| TC-EPIC-08-007 | Retrieve own order | Positive | Correct order is returned | P1 |
| TC-EPIC-08-008 | Retrieve another customer's order | Authorization | Access is denied | P0 |
| TC-EPIC-08-009 | Cancel order before dispatch | Positive | Cancellation follows approved rules | P0 |
| TC-EPIC-08-010 | Cancel order after dispatch | Negative | Cancellation is rejected or handled by the approved post-dispatch policy | P1 |
| TC-EPIC-08-011 | Duplicate checkout request | Idempotency | Duplicate order creation is prevented according to the approved contract | P0 |
| TC-EPIC-08-012 | Verify order status history | Functional | Authorized status history is returned | P2 |

# 13. EPIC-09 – Payment Management

**Testing Objective:** Validate Razorpay integration, payment attempts, capture verification, webhooks, refunds and reconciliation.

All payment tests must follow approved Payment Business Rules PBR-01 through PBR-20.

## 13.1 Payment Initiation

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-09-001 | Initiate payment for valid order | Positive | Payment is initiated for the backend-calculated amount | P0 |
| TC-EPIC-09-002 | Initiate payment for nonexistent order | Negative | Request is rejected | P1 |
| TC-EPIC-09-003 | Initiate payment for another customer's order | Authorization | Access is denied | P0 |
| TC-EPIC-09-004 | Attempt payment using incorrect currency | Negative | Non-INR currency is rejected | P0 |
| TC-EPIC-09-005 | Submit amount different from backend order amount | Security | Client-supplied amount is not trusted | P0 |
| TC-EPIC-09-006 | Initiate more than three payment attempts | Boundary | Application attempt limit is enforced | P0 |
| TC-EPIC-09-007 | Initiate payment after the 15-minute completion window | Boundary | Expired payment policy is enforced | P0 |

## 13.2 Payment Verification

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-09-008 | Verify successfully captured payment | Positive | Payment becomes CAPTURED and order confirmation follows approved rules | P0 |
| TC-EPIC-09-009 | Verify failed payment | Negative | Payment is recorded as failed | P0 |
| TC-EPIC-09-010 | Verify payment with invalid provider details | Security | Verification is rejected | P0 |
| TC-EPIC-09-011 | Close checkout without completing payment | Negative | Actual provider status is checked; closure alone is not treated as failure | P0 |
| TC-EPIC-09-012 | Verify uncertain payment status | Negative | Payment remains appropriately unresolved until reconciliation | P0 |

## 13.3 Webhook Testing

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-09-013 | Receive valid signed webhook | Positive | Event is verified and processed | P0 |
| TC-EPIC-09-014 | Receive invalid webhook signature | Security | Event is rejected | P0 |
| TC-EPIC-09-015 | Receive duplicate webhook | Idempotency | Event is not applied twice | P0 |
| TC-EPIC-09-016 | Receive out-of-order webhook | Integration | Valid state transition rules are enforced | P0 |
| TC-EPIC-09-017 | Receive late successful payment after expiry | Boundary | Automatic full refund workflow is triggered; order is not reactivated | P0 |
| TC-EPIC-09-018 | Receive duplicate successful capture for an order | Business Rule | Additional successful capture is automatically refunded | P0 |

## 13.4 Refund and Reconciliation Testing

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-09-019 | Customer requests refund | Positive | Request follows administrator approval rules | P1 |
| TC-EPIC-09-020 | Unauthorized administrator initiates refund | Authorization | Operation is rejected | P0 |
| TC-EPIC-09-021 | Request refund greater than refundable amount | Boundary | Refund is rejected | P0 |
| TC-EPIC-09-022 | Initiate approved partial refund | Positive | Refund amount is within allowed limits and has approval | P1 |
| TC-EPIC-09-023 | Reconcile unresolved payment | Integration | Provider status is checked and recorded | P0 |
| TC-EPIC-09-024 | Reconcile duplicate or late payment | Business Rule | Required automatic refund is identified and processed | P0 |

# 14. EPIC-10 – Coupon and Discount Management

**Testing Objective:** Verify coupon creation, validation, application, expiry and discount calculations.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-10-001 | Create coupon with valid data | Positive | Coupon is created | P1 |
| TC-EPIC-10-002 | Apply valid coupon | Positive | Discount is calculated correctly | P1 |
| TC-EPIC-10-003 | Apply expired coupon | Negative | Coupon is rejected | P1 |
| TC-EPIC-10-004 | Apply inactive coupon | Negative | Coupon is rejected | P1 |
| TC-EPIC-10-005 | Apply coupon below minimum order value | Boundary | Coupon is rejected | P1 |
| TC-EPIC-10-006 | Apply coupon at minimum order value | Boundary | Behaviour follows configured eligibility | P1 |
| TC-EPIC-10-007 | Apply coupon beyond usage limit | Negative | Coupon is rejected | P1 |
| TC-EPIC-10-008 | Apply same single-use coupon concurrently | Concurrency | Usage limits are not exceeded | P0 |
| TC-EPIC-10-009 | Calculate discount at maximum allowed boundary | Boundary | Discount does not exceed configured limits | P1 |
| TC-EPIC-10-010 | Customer attempts coupon administration | Authorization | Access is forbidden | P0 |

# 15. EPIC-11 – Product Reviews and Ratings

**Testing Objective:** Validate review creation, updates, rating limits and review ownership.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-11-001 | Submit review with valid rating | Positive | Review is created | P2 |
| TC-EPIC-11-002 | Submit rating below minimum | Boundary | Rating is rejected | P2 |
| TC-EPIC-11-003 | Submit rating above maximum | Boundary | Rating is rejected | P2 |
| TC-EPIC-11-004 | Submit review for nonexistent product | Negative | Request is rejected | P2 |
| TC-EPIC-11-005 | Update own review | Positive | Review is updated according to policy | P2 |
| TC-EPIC-11-006 | Update another customer's review | Authorization | Access is denied | P0 |
| TC-EPIC-11-007 | Retrieve product reviews | Positive | Associated reviews are returned | P2 |
| TC-EPIC-11-008 | Submit empty review content where content is required | Negative | Validation error is returned | P2 |

# 16. EPIC-12 – Admin Dashboard and Reporting

**Testing Objective:** Verify administrator authentication, authorization, dashboard access and reporting.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-12-001 | Administrator logs in | Positive | Authorized access is granted | P0 |
| TC-EPIC-12-002 | Customer accesses admin dashboard | Authorization | Access is forbidden | P0 |
| TC-EPIC-12-003 | Retrieve dashboard summary | Positive | Dashboard information is returned | P1 |
| TC-EPIC-12-004 | Retrieve sales report for valid period | Positive | Report data is returned | P1 |
| TC-EPIC-12-005 | Retrieve report using invalid date range | Negative | Validation error is returned | P2 |
| TC-EPIC-12-006 | Access restricted administrative function | Authorization | Role permissions are enforced | P0 |
| TC-EPIC-12-007 | Retrieve report without authentication | Security | Request is rejected | P0 |
| TC-EPIC-12-008 | Verify reporting totals against source business records | Data Validation | Report totals are consistent with authorized source data | P1 |
| TC-EPIC-12-009 | Retrieve report with large date range | Performance | Response follows defined performance objectives | P2 |
| TC-EPIC-12-010 | Access admin portal API without required role | Authorization | Access is denied | P0 |
| TC-EPIC-12-011 | Perform administrative action | Audit | Action is recorded where audit is required | P1 |
| TC-EPIC-12-012 | Access unauthorized administrative data | Security | Sensitive data is not disclosed | P0 |

# 17. EPIC-13 – Pricing, Tax and Shipping

**Testing Objective:** Validate price calculations, GST calculations and shipping charges.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-13-001 | Calculate price for a valid product | Positive | Correct configured price is returned | P1 |
| TC-EPIC-13-002 | Calculate order total for multiple products | Functional | Line totals and order subtotal are correct | P0 |
| TC-EPIC-13-003 | Calculate GST on eligible order | Functional | GST is calculated according to configured tax rules | P0 |
| TC-EPIC-13-004 | Calculate shipping for eligible order | Functional | Configured shipping charge is applied | P1 |
| TC-EPIC-13-005 | Calculate shipping above free-shipping threshold | Boundary | Free-shipping rule is applied | P1 |
| TC-EPIC-13-006 | Calculate shipping at threshold boundary | Boundary | Configured boundary rule is respected | P1 |
| TC-EPIC-13-007 | Calculate total with coupon and tax | Integration | Approved calculation order is followed | P0 |
| TC-EPIC-13-008 | Validate total using stale client-side price | Security | Backend recalculates authoritative values | P0 |
| TC-EPIC-13-009 | Validate rounding for monetary calculations | Boundary | Consistent INR rounding is applied | P1 |

Tax rates, shipping values, return-window duration and exact calculation rules must be configured from approved business decisions. Tests must not invent these values.

# 18. EPIC-14 – Returns and Refunds

**Testing Objective:** Validate return eligibility, request handling, approval and refund workflows.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-14-001 | Submit return request for eligible delivered product | Positive | Return request is created | P1 |
| TC-EPIC-14-002 | Submit return request for nonexistent order | Negative | Request is rejected | P1 |
| TC-EPIC-14-003 | Submit return request for another customer's order | Authorization | Access is denied | P0 |
| TC-EPIC-14-004 | Submit return request outside configured return window | Boundary | Eligibility rule is enforced | P1 |
| TC-EPIC-14-005 | Submit return request for eligible item | Functional | Return is accepted for review | P1 |
| TC-EPIC-14-006 | Approve valid return request | Positive | Return status is updated | P1 |
| TC-EPIC-14-007 | Reject return request | Positive | Rejection is recorded | P1 |
| TC-EPIC-14-008 | Initiate refund after approved return | Integration | Refund follows payment rules | P0 |
| TC-EPIC-14-009 | Attempt refund exceeding refundable amount | Boundary | Refund is rejected | P0 |
| TC-EPIC-14-010 | Duplicate return request | Idempotency | Duplicate processing is prevented or handled by approved rules | P1 |

# 19. EPIC-15 – Notification Management

**Testing Objective:** Validate notification generation, delivery attempts and duplicate prevention.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-15-001 | Generate registration notification | Positive | Notification is generated | P2 |
| TC-EPIC-15-002 | Generate order confirmation notification | Integration | Notification reflects the correct order | P1 |
| TC-EPIC-15-003 | Generate payment success notification | Integration | Notification follows verified payment state | P0 |
| TC-EPIC-15-004 | Generate payment failure notification | Integration | Notification reflects actual failure state | P1 |
| TC-EPIC-15-005 | Generate refund notification | Integration | Notification reflects the refund status | P1 |
| TC-EPIC-15-006 | Simulate email provider failure | Negative | Failure is logged and handled according to policy | P2 |
| TC-EPIC-15-007 | Process duplicate notification trigger | Idempotency | Duplicate notification is prevented where required | P1 |

# 20. EPIC-16 – Application Architecture and Database Foundation

**Testing Objective:** Verify service boundaries, database ownership, database configuration and foundational architecture controls.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-16-001 | Start a service with valid configuration | Positive | Service starts successfully | P0 |
| TC-EPIC-16-002 | Start a service with missing mandatory configuration | Negative | Clear startup failure occurs | P1 |
| TC-EPIC-16-003 | Connect service to its assigned database | Integration | Connection succeeds | P0 |
| TC-EPIC-16-004 | Attempt unauthorized cross-service database access | Security | Access is denied by configured controls | P0 |
| TC-EPIC-16-005 | Execute valid Alembic migration | Positive | Schema is updated | P1 |
| TC-EPIC-16-006 | Execute invalid migration | Negative | Migration failure is visible and handled | P1 |
| TC-EPIC-16-007 | Validate health endpoint | Positive | Correct health response is returned | P1 |
| TC-EPIC-16-008 | Simulate dependent service timeout | Negative | Timeout and failure handling work correctly | P1 |
| TC-EPIC-16-009 | Validate service authentication | Security | Unauthenticated internal request is rejected where authentication is required | P0 |
| TC-EPIC-16-010 | Validate request correlation across services | Integration | Correlation information is propagated where configured | P2 |

# 21. EPIC-17 – Quality Assurance and Performance

**Testing Objective:** Validate testing infrastructure, quality controls, performance targets and reliability.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-17-001 | Execute unit test suite | Automation | Tests execute and report results | P1 |
| TC-EPIC-17-002 | Execute API test suite | Automation | API tests execute successfully | P1 |
| TC-EPIC-17-003 | Execute integration test suite | Automation | Integration tests execute successfully | P1 |
| TC-EPIC-17-004 | Execute regression suite | Regression | Existing critical functionality remains correct | P0 |
| TC-EPIC-17-005 | Measure API p95 response time | Performance | Result is compared with SRS target | P1 |
| TC-EPIC-17-006 | Execute 500-user workload | Load | Behaviour is measured against the defined workload | P1 |
| TC-EPIC-17-007 | Execute concurrent last-stock purchase test | Concurrency | Inventory consistency is preserved | P0 |
| TC-EPIC-17-008 | Execute stress workload | Stress | Failure thresholds and recovery behaviour are recorded | P2 |
| TC-EPIC-17-009 | Verify test report generation | Automation | Reports are available | P2 |
| TC-EPIC-17-010 | Verify test coverage reporting | Quality | Coverage is generated and reviewed | P2 |

# 22. EPIC-18 – Deployment and DevOps

**Testing Objective:** Validate Docker, Docker Compose, Jenkins and local deployment operations.

| Test Case ID | Scenario | Test Type | Expected Result | Priority |
|---|---|---|---|---|
| TC-EPIC-18-001 | Build required Docker images | Deployment | Images build successfully | P1 |
| TC-EPIC-18-002 | Start approved services using Docker Compose | Deployment | Required containers start | P0 |
| TC-EPIC-18-003 | Verify database persistence after restart | Data Persistence | Database data remains available | P0 |
| TC-EPIC-18-004 | Validate Docker health checks | Deployment | Health checks report expected status | P1 |
| TC-EPIC-18-005 | Execute Jenkins pipeline | CI | Pipeline executes configured stages | P1 |
| TC-EPIC-18-006 | Simulate failed unit test in Jenkins | CI | Pipeline fails appropriately | P1 |
| TC-EPIC-18-007 | Verify secret is not included in source repository | Security | Secret is not committed | P0 |
| TC-EPIC-18-008 | Stop and restart application containers | Recovery | Services recover correctly | P1 |
| TC-EPIC-18-009 | Validate Compose configuration | Deployment | Configuration is valid | P1 |
| TC-EPIC-18-010 | Verify deployment logs | Operations | Logs are accessible and do not expose secrets | P1 |
| TC-EPIC-18-011 | Simulate application deployment failure | Recovery | Failure is identifiable and recovery procedure can be followed | P1 |
| TC-EPIC-18-012 | Validate database migration deployment | Deployment | Correct service database is migrated | P0 |
| TC-EPIC-18-013 | Verify application gateway routing after startup | Integration | Requests reach the correct services | P0 |
| TC-EPIC-18-014 | Verify shutdown preserves database volumes | Data Persistence | Persistent data is retained | P0 |

# 23. Cross-Module End-to-End Test Scenarios

The following scenarios validate complete business workflows across multiple services.

## TS-001 – Customer Registration and Authentication

1. Register a new customer.
2. Verify registration response.
3. Authenticate using valid credentials.
4. Retrieve customer profile.
5. Refresh access token.
6. Verify protected API access.

**Expected Result:** Customer registration and authentication work correctly.

## TS-002 – Product Browsing and Cart

1. Retrieve product list.
2. Search for a product.
3. Retrieve product details.
4. Add product to cart.
5. Update cart quantity.
6. Retrieve cart summary.
7. Remove a cart item.

**Expected Result:** Catalog and cart workflows operate correctly.

## TS-003 – Checkout and Order Creation

1. Authenticate customer.
2. Add products to cart.
3. Validate product availability.
4. Select delivery address.
5. Calculate pricing, tax and shipping.
6. Apply eligible coupon.
7. Initiate checkout.
8. Create internal order.

**Expected Result:** Order is created using validated backend data and the approved initial order state.

## TS-004 – Successful Payment

1. Initiate payment for an eligible order.
2. Open Razorpay Standard Checkout in Test Mode.
3. Complete the supported test card payment.
4. Process provider payment information.
5. Verify captured payment state.
6. Update payment record.
7. Confirm order according to approved workflow.
8. Trigger the appropriate notification.

**Expected Result:** Only a verified captured payment results in successful payment confirmation and the corresponding order transition.

## TS-005 – Payment Failure

1. Initiate payment.
2. Simulate a failed test payment.
3. Process failure information.
4. Verify payment status.
5. Verify order state.
6. Verify notification behaviour.

**Expected Result:** Payment failure is recorded correctly and the order is not incorrectly marked paid.

## TS-006 – Duplicate Webhook

1. Initiate a test payment.
2. Send a valid webhook.
3. Process the event.
4. Send the same event again.
5. Inspect payment and order records.

**Expected Result:** Duplicate event processing does not duplicate business operations.

## TS-007 – Late Successful Payment

1. Create an order and initiate payment.
2. Allow the 15-minute payment completion window to expire.
3. Simulate a successful payment arriving late.
4. Process the provider event.
5. Verify the automatic full-refund workflow.
6. Verify that the order is not reactivated.

**Expected Result:** Late payment follows the approved automatic refund policy.

## TS-008 – Concurrent Inventory Purchase

1. Prepare a product with limited stock.
2. Create multiple customer sessions.
3. Submit concurrent checkout requests.
4. Observe reservation and stock updates.
5. Verify final available and reserved quantities.

**Expected Result:** Stock is not oversold and inventory remains consistent.

## TS-009 – Customer Cancellation

1. Create an eligible customer order.
2. Request cancellation before dispatch.
3. Process cancellation.
4. Verify order status.
5. Verify stock and payment consequences according to the approved workflow.

**Expected Result:** Cancellation follows the approved business rules.

## TS-010 – Return and Refund

1. Retrieve an eligible delivered order.
2. Submit a return request.
3. Process administrator review.
4. Approve the return.
5. Initiate the applicable refund.
6. Verify provider refund status.
7. Verify customer notification.

**Expected Result:** Return and refund operations follow the approved workflow.

# 24. API Testing Scenarios

All API tests must validate the following applicable behaviours:

1. Correct HTTP method.
2. Correct HTTP status code.
3. Correct request schema.
4. Correct response schema.
5. Required authentication.
6. Role-based authorization.
7. Customer ownership validation.
8. Invalid input handling.
9. Missing-field handling.
10. Invalid resource handling.
11. Pagination and filtering.
12. Error response format.
13. Idempotency where required.
14. Request timeout behaviour.
15. Sensitive-data protection.

API tests must follow the six approved API documentation files.

# 25. Database Testing Scenarios

Database tests must cover:

- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Check constraints.
- Nullability.
- Indexes.
- Relationships.
- Insert operations.
- Update operations.
- Delete operations.
- Transaction commits.
- Transaction rollbacks.
- Migration upgrades.
- Supported migration downgrades.
- Concurrent writes.
- Data ownership boundaries.

Each service must be tested against its own database.

# 26. Security Testing Scenarios

Security validation must cover:

1. Invalid JWT.
2. Expired JWT.
3. Missing JWT.
4. Unauthorized role.
5. Cross-customer data access.
6. SQL injection attempts.
7. Invalid request payloads.
8. Excessive request rates.
9. Sensitive response fields.
10. Secrets exposed in logs.
11. Invalid webhook signature.
12. Unauthorized internal service request.
13. Incorrect CORS configuration.
14. Unprotected administrative endpoints.

Security tests must not perform destructive operations against real data or live payment systems.

# 27. Test Execution Status

Use the following test status values:

| Status | Meaning |
|---|---|
| Not Run | Test has not been executed |
| Pass | Actual result matches expected result |
| Fail | Actual result differs from expected result |
| Blocked | Required environment or dependency is unavailable |
| Not Applicable | Test is outside the approved scope |

A test must not be marked Pass before execution.

# 28. Test Case Traceability

Every detailed test case must be mapped to:

- Approved Epic ID.
- Approved User Story ID.
- Acceptance Criterion.
- Functional Requirement ID, where available.
- API endpoint, where applicable.
- Database entity, where applicable.
- Automation test reference, when implemented.

The approved Epic and user story catalogue remains the source of truth.

This document provides an initial test scenario catalogue. The exact user story IDs and acceptance criteria must be linked using the approved source documents before claiming complete requirements traceability.

The test case identifiers introduced here are working identifiers and do not replace approved story identifiers.

# 29. Test Case Completion Criteria

A test case is considered complete when:

1. Preconditions are documented.
2. Test data is available.
3. Execution steps are clear.
4. Expected results are defined.
5. The related approved requirement is identified.
6. Test priority is assigned.
7. Actual execution result is recorded after execution.
8. Defect reference is recorded if the test fails.

# 30. Document Approval

| Field | Value |
|---|---|
| Document ID | EC-TCS-001 |
| Version | 1.0 |
| Status | Draft for Review |
| Project | E-Commerce Backend API |
| Total Approved Epics Covered | 18 |
| Approved User Stories in Project | 187 |
| Review Required | Yes |
| Approval Required | Yes |
| Test Execution Status | Not Started |

**End of Document**