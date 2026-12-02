# EPIC-14: Returns and Refunds

**Document ID:** EC-RET-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Provide a controlled process for handling eligible returned products and customer refunds.

**Primary Actors:** Customer, Order Manager, Administrator, System.

**Epic Description:**

The Returns and Refunds module enables customers to request returns for eligible purchased products. Authorized staff can review, approve or reject return requests. Returned products can be inspected before a restocking decision is made.

The system calculates eligible refund amounts and coordinates refunds through the original payment provider. Customers can track the current refund status.

All return and refund operations must be traceable, permission-controlled and idempotent.

## 2. Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-RET-001 | Only authenticated customers can request returns. |
| BR-RET-002 | Customers can request returns only for their own orders. |
| BR-RET-003 | Only eligible delivered orders or order items can be returned, subject to the approved policy. |
| BR-RET-004 | Return requests must be submitted within the configured return period. |
| BR-RET-005 | Return eligibility must be validated by the backend. |
| BR-RET-006 | A return request must contain a valid return reason. |
| BR-RET-007 | Return approval and rejection are restricted to authorized staff. |
| BR-RET-008 | Every return status transition must be recorded. |
| BR-RET-009 | Returned products must be inspected before a restocking decision. |
| BR-RET-010 | Returned inventory must not automatically become available stock. |
| BR-RET-011 | Refund amount cannot exceed the remaining refundable amount. |
| BR-RET-012 | Refund calculations must use historical order pricing snapshots. |
| BR-RET-013 | Refunds must be linked to the original payment transaction. |
| BR-RET-014 | Refund execution must use the configured payment provider. |
| BR-RET-015 | Duplicate refund operations must not create duplicate provider refunds. |
| BR-RET-016 | Refund status must be derived from verified provider responses or verified provider events. |
| BR-RET-017 | Partial returns and partial refunds must follow the approved policy. |
| BR-RET-018 | Return and refund histories must be retained for auditing. |
| BR-RET-019 | Return approval and refund approval are separate business decisions unless explicitly combined by policy. |
| BR-RET-020 | Return processing must not modify historical order pricing snapshots. |

## 3. Detailed User Stories

### US-RET-001: Request Product Returns

**User Story:**

As a customer, I want to request a return so that I can return eligible purchased products.

**Definition of Ready (DoR):**
- Customer authentication is available.
- Order ownership validation is established.
- Return eligibility rules are documented.
- Returnable order statuses are defined.
- Partial and full return behavior is agreed.
- Return request fields and API behavior are documented.

**Definition of Done (DoD):**
- Customers can submit return requests for eligible orders.
- Backend verifies order ownership.
- Return eligibility is validated.
- Return requests are persisted in PostgreSQL.
- Duplicate or invalid return requests are handled safely.
- Unit and API tests cover eligible and ineligible orders.
- API documentation is updated.

**Acceptance Criteria:**
1. Authenticated customers can request a return.
2. Customer can request a return only for their own order.
3. Order must satisfy the approved return eligibility policy.
4. Requested product must belong to the specified order.
5. Requested return quantity must be positive.
6. Requested quantity cannot exceed the remaining returnable quantity.
7. A valid return reason must be provided.
8. Duplicate active return requests for the same order item must be prevented according to the approved policy.
9. Return request must receive an initial status.
10. Customer must receive a return request reference.
11. Unauthorized and ineligible requests must be rejected.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| return_request_id | UUID | Return request identifier |
| order_id | UUID | Original order |
| order_item_id | UUID | Order item being returned |
| customer_id | UUID | Authenticated customer |
| product_id | UUID | Product identifier |
| variant_id | UUID | Product variant identifier |
| requested_quantity | Integer | Quantity requested for return |
| return_reason_id | UUID | Selected return reason |
| customer_comments | Text | Additional customer explanation |
| return_status | Enum | Initial return status |
| requested_at | DateTime | Request timestamp |

**Suggested API:**
- `POST /api/v1/orders/{order_id}/returns`
- `GET /api/v1/returns/{return_request_id}`

**Dependencies:** EPIC-01, EPIC-02, EPIC-08.

---

### US-RET-002: Validate Return Window

**User Story:**

As the system, I want to validate the return window so that expired requests are rejected.

**Definition of Ready (DoR):**
- Return period is configurable.
- Return-period starting event is defined.
- Eligible order statuses are documented.
- Date and timezone handling rules are agreed.
- Return-window boundary behavior is established.

**Definition of Done (DoD):**
- Backend validates the return period.
- Return requests outside the configured period are rejected.
- Return-window calculation uses authoritative order timestamps.
- Configuration changes do not silently alter existing approved return decisions.
- Tests cover boundary dates and expired requests.

**Acceptance Criteria:**
1. System retrieves the configured return period.
2. Return eligibility is calculated using the approved starting event.
3. Requests within the return window are eligible.
4. Requests outside the return window are rejected.
5. Backend server time is used for validation.
6. Client-submitted timestamps cannot override the return-window calculation.
7. Date comparisons use a consistent timezone strategy.
8. Return-window configuration changes must follow the approved effective-date policy.
9. The rejection response must explain that the return period has expired.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Original order |
| order_item_id | UUID | Order item |
| delivered_at | DateTime | Delivery timestamp |
| return_period_days | Integer | Configured return period |
| return_deadline | DateTime | Calculated last eligible date/time |
| current_time | DateTime | Backend current time |
| is_return_eligible | Boolean | Eligibility result |
| rejection_reason | String | Reason for ineligibility |

**Suggested APIs:**
- `POST /api/v1/orders/{order_id}/returns`
- `GET /api/v1/admin/return-configurations`

**Dependencies:** US-RET-001, EPIC-08.

---

### US-RET-003: Provide Return Reasons

**User Story:**

As a customer, I want to provide a return reason so that the company understands my request.

**Definition of Ready (DoR):**
- Supported return reasons are identified.
- Required and optional customer comments are defined.
- Return reason configuration ownership is established.
- Reason validation behavior is documented.

**Definition of Done (DoD):**
- Customers can select valid return reasons.
- Return reasons are stored with the request.
- Invalid or inactive reasons are rejected.
- Customer comments are validated.
- Tests cover valid and invalid reason submissions.

**Acceptance Criteria:**
1. Customer must select a valid return reason.
2. System supports the configured return reason list.
3. Inactive return reasons cannot be selected.
4. Additional comments can be provided where permitted.
5. Customer comments must follow validation and length restrictions.
6. Return reason must be associated with the correct return request.
7. Historical return reasons must remain available for reporting.
8. Customer cannot submit arbitrary internal administrative reason codes.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| return_reason_id | UUID | Return reason identifier |
| reason_code | String | Unique reason code |
| reason_name | String | Customer-facing reason |
| description | String | Reason description |
| is_active | Boolean | Reason availability |
| customer_comments | Text | Additional explanation |
| return_request_id | UUID | Associated return request |
| created_at | DateTime | Record timestamp |

**Suggested APIs:**
- `GET /api/v1/return-reasons`
- `POST /api/v1/orders/{order_id}/returns`

**Dependencies:** US-RET-001.

---

### US-RET-004: Approve or Reject Return Requests

**User Story:**

As an authorized staff member, I want to approve or reject returns so that requests are controlled.

**Definition of Ready (DoR):**
- Staff roles and permissions are defined.
- Return eligibility rules are established.
- Allowed return status transitions are documented.
- Approval and rejection reasons are defined.
- Audit requirements are established.

**Definition of Done (DoD):**
- Authorized staff can review return requests.
- Authorized staff can approve or reject eligible requests.
- Unauthorized staff cannot make decisions.
- Return status changes are validated.
- Approval and rejection decisions are audited.
- Tests cover permissions and invalid transitions.

**Acceptance Criteria:**
1. Authorized staff can view pending return requests.
2. Authorized staff can approve eligible return requests.
3. Authorized staff can reject return requests.
4. Unauthorized users cannot approve or reject requests.
5. Rejection must include a reason according to the approved policy.
6. Approved requests must move to the appropriate next return status.
7. Rejected requests must not proceed to physical return processing.
8. Invalid status transitions must be rejected.
9. Every decision must record the staff member and timestamp.
10. Return approval must not automatically mark a refund as successful.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| return_request_id | UUID | Return request |
| reviewed_by | UUID | Staff member |
| previous_status | Enum | Previous return status |
| new_status | Enum | Updated return status |
| decision | Enum | APPROVED or REJECTED |
| rejection_reason | String | Rejection reason |
| review_notes | Text | Internal notes |
| reviewed_at | DateTime | Decision timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/returns`
- `GET /api/v1/admin/returns/{return_request_id}`
- `PATCH /api/v1/admin/returns/{return_request_id}/decision`

**Dependencies:** EPIC-01, EPIC-08, EPIC-12.

---

### US-RET-005: Track Returned Products

**User Story:**

As an order manager, I want to track returned products so that the return process is visible.

**Definition of Ready (DoR):**
- Return lifecycle statuses are defined.
- Return shipment and tracking requirements are documented.
- Order-manager permissions are established.
- Return event history fields are identified.
- Customer and staff visibility rules are documented.

**Definition of Done (DoD):**
- Authorized staff can view return progress.
- Return status updates follow the approved state transitions.
- Return events are recorded.
- Customers can retrieve permitted return status information.
- Tests cover status transitions and access permissions.

**Acceptance Criteria:**
1. Order manager can view approved return requests.
2. Return status is displayed accurately.
3. Return shipment details can be recorded where applicable.
4. Return status changes are validated.
5. Each status change generates a return event.
6. Customer can view the current return status for their own request.
7. Unauthorized users cannot access another customer's return information.
8. Return tracking history must be retained.
9. Return events must include the actor or system responsible for the event.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| return_request_id | UUID | Return request |
| return_status | Enum | Current return status |
| tracking_number | String | Return shipment tracking number |
| courier_name | String | Return courier |
| return_shipment_reference | String | Shipment reference |
| event_id | UUID | Return event identifier |
| event_type | String | Status or tracking event |
| event_description | Text | Event details |
| updated_by | UUID | Staff or system actor |
| event_timestamp | DateTime | Event timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/returns`
- `GET /api/v1/returns/{return_request_id}`
- `PATCH /api/v1/admin/returns/{return_request_id}/status`
- `POST /api/v1/admin/returns/{return_request_id}/tracking`

**Dependencies:** US-RET-001, US-RET-004, EPIC-08.

---

### US-RET-006: Inspect Returned Items

**User Story:**

As an administrator, I want to inspect returned items so that restocking decisions are controlled.

**Definition of Ready (DoR):**
- Product condition categories are defined.
- Inspection responsibilities and permissions are established.
- Restocking eligibility rules are documented.
- Inventory integration is available.
- Damaged, defective and resaleable item policies are agreed.

**Definition of Done (DoD):**
- Authorized staff can record inspection results.
- Product condition is documented.
- Restocking eligibility is determined according to policy.
- Inventory changes are coordinated with EPIC-05.
- Inspection records are retained.
- Tests cover inspection decisions and inventory integration.

**Acceptance Criteria:**
1. Authorized staff can inspect received returned items.
2. Inspection must identify the returned product and quantity.
3. Product condition must be selected from configured values.
4. Staff can record inspection notes.
5. Restocking decisions must follow the approved condition policy.
6. Damaged products must not automatically become available stock.
7. Approved resaleable items can be returned to inventory through the inventory workflow.
8. Inventory changes must create stock movement records.
9. Inspection decisions must record the responsible staff member and timestamp.
10. A return must not be marked fully inspected until all relevant quantities are accounted for.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| inspection_id | UUID | Inspection identifier |
| return_request_id | UUID | Return request |
| order_item_id | UUID | Original order item |
| product_id | UUID | Product |
| variant_id | UUID | Product variant |
| inspected_quantity | Integer | Quantity inspected |
| product_condition | Enum | NEW, OPENED, DAMAGED, DEFECTIVE, OTHER |
| restock_eligible | Boolean | Whether stock can be restored |
| inspection_notes | Text | Inspection findings |
| inspected_by | UUID | Inspector |
| inspected_at | DateTime | Inspection timestamp |
| inventory_movement_id | UUID | Related stock movement, if applicable |

**Suggested APIs:**
- `POST /api/v1/admin/returns/{return_request_id}/inspection`
- `GET /api/v1/admin/returns/{return_request_id}/inspection`

**Dependencies:** US-RET-005, EPIC-05, EPIC-12.

---

### US-RET-007: Calculate Eligible Refund Amounts

**User Story:**

As an authorized user, I want to calculate eligible refund amounts so that refunds are accurate.

**Definition of Ready (DoR):**
- Original order pricing snapshots are available.
- Refund eligibility rules are documented.
- Partial and full refund behavior is defined.
- Previous refunds are retrievable.
- Tax, discount and shipping refund rules are documented.
- Refund permissions are established.

**Definition of Done (DoD):**
- Backend calculates eligible refund amounts.
- Historical order values are used.
- Previous successful and pending refunds are considered according to policy.
- Refund cannot exceed the remaining refundable amount.
- Calculations use decimal arithmetic.
- Tests cover partial and full refund scenarios.

**Acceptance Criteria:**
1. System retrieves the original order pricing snapshot.
2. System identifies the eligible returned quantity.
3. System calculates the refundable product amount.
4. Discounts originally applied must be allocated according to the approved policy.
5. Applicable tax refunds must follow the approved tax policy.
6. Shipping refunds must follow the approved shipping-refund policy.
7. Previous refunds must be considered when calculating the remaining refundable amount.
8. Refund amount cannot exceed the remaining refundable amount.
9. Refund amount cannot be negative.
10. Backend must calculate the refund independently of frontend values.
11. Calculation details must be available for authorized review.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| return_request_id | UUID | Return request |
| order_id | UUID | Original order |
| order_item_id | UUID | Original order item |
| original_line_amount | Decimal | Historical order line amount |
| original_discount_amount | Decimal | Original discount allocation |
| refundable_tax_amount | Decimal | Eligible tax amount |
| refundable_shipping_amount | Decimal | Eligible shipping amount |
| previous_refund_amount | Decimal | Previously refunded amount |
| pending_refund_amount | Decimal | Refunds pending processing |
| remaining_refundable_amount | Decimal | Remaining eligible refund |
| calculated_refund_amount | Decimal | Proposed refund |
| currency | String | Currency |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `POST /api/v1/admin/returns/{return_request_id}/refund-calculation`
- `GET /api/v1/admin/returns/{return_request_id}/refund-calculation`

**Dependencies:** US-RET-004, US-RET-006, EPIC-08, EPIC-09, EPIC-13.

---

### US-RET-008: Initiate Refund Through Original Payment Provider

**User Story:**

As the system, I want to initiate a refund through the original payment provider so that customer funds can be returned.

**Definition of Ready (DoR):**
- Original payment transaction is available.
- Payment provider integration is established.
- Refund eligibility and approval requirements are defined.
- Refund API behavior is documented.
- Refund idempotency requirements are established.
- Provider success and failure responses are understood.

**Definition of Done (DoD):**
- Eligible refunds can be initiated through the original payment provider.
- Refund is linked to the original payment.
- Refund request and provider reference are persisted.
- Provider responses are processed safely.
- Refund status is updated from trusted provider information.
- Tests cover success, failure, timeout and duplicate requests.

**Acceptance Criteria:**
1. System identifies the original successful payment.
2. Refund must use the original payment provider transaction reference.
3. Refund amount must be validated before initiation.
4. Refund must not exceed the remaining refundable amount.
5. Refund initiation must follow required approval permissions.
6. Refund request must be persisted before the external provider call.
7. Provider API must not be called while holding a long-running database transaction.
8. Provider response must be stored.
9. Provider-confirmed success must update the refund status.
10. Provider failure must be recorded.
11. Timeout or unknown provider outcome must not be assumed to be a confirmed failure.
12. Duplicate processing must not initiate duplicate refunds.
13. Customer payment card details must not be stored.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| refund_id | UUID | Internal refund identifier |
| return_request_id | UUID | Related return request |
| order_id | UUID | Original order |
| payment_id | UUID | Original payment |
| provider_transaction_id | String | Original provider transaction |
| provider_refund_id | String | Provider refund reference |
| refund_amount | Decimal | Refund amount |
| currency | String | Currency |
| refund_status | Enum | Refund lifecycle status |
| idempotency_key | String | Unique refund operation key |
| initiated_by | UUID | Initiating actor or system |
| initiated_at | DateTime | Initiation timestamp |
| completed_at | DateTime | Completion timestamp |

**Suggested APIs:**
- `POST /api/v1/admin/returns/{return_request_id}/refunds`
- `GET /api/v1/admin/refunds/{refund_id}`

**Dependencies:** US-RET-007, EPIC-09, EPIC-08.

---

### US-RET-009: View Refund Status

**User Story:**

As a customer, I want to view refund status so that I can track the result.

**Definition of Ready (DoR):**
- Refund status values are defined.
- Customer-to-order ownership validation is available.
- Refund and payment references are linked.
- Publicly visible refund information is identified.
- Provider status synchronization behavior is documented.

**Definition of Done (DoD):**
- Customers can retrieve refund status for their own orders.
- Current status reflects trusted refund processing information.
- Refund amount and relevant timestamps are displayed.
- Unauthorized users cannot view another customer's refund information.
- Tests cover refund statuses and access control.

**Acceptance Criteria:**
1. Customer can retrieve refund status for their own return.
2. Customer cannot view another customer's refund.
3. Refund status is displayed accurately.
4. Refund amount and currency are displayed.
5. Refund initiation and completion timestamps are displayed where available.
6. Provider reference details are exposed only if permitted by the public response policy.
7. Pending, processing, successful and failed refunds are distinguishable.
8. Refund status must not be shown as successful without trusted confirmation.
9. Multiple refunds must be distinguishable when an order has multiple return requests.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| refund_id | UUID | Refund identifier |
| return_request_id | UUID | Return request |
| order_id | UUID | Original order |
| refund_amount | Decimal | Refund amount |
| currency | String | Currency |
| refund_status | Enum | Current status |
| initiated_at | DateTime | Initiation timestamp |
| completed_at | DateTime | Completion timestamp |
| status_updated_at | DateTime | Last status update |

**Suggested APIs:**
- `GET /api/v1/returns/{return_request_id}/refunds`
- `GET /api/v1/refunds/{refund_id}`

**Dependencies:** US-RET-008, EPIC-01, EPIC-09.

---

### US-RET-010: Idempotent Refund Operations

**User Story:**

As the system, I want refund operations to be idempotent so that duplicate refund requests are prevented.

**Definition of Ready (DoR):**
- Idempotency key requirements are documented.
- Refund operation identity is defined.
- Duplicate request behavior is agreed.
- Provider idempotency support is understood.
- Database uniqueness constraints are identified.
- Timeout and retry behavior is documented.

**Definition of Done (DoD):**
- Refund requests use idempotency keys.
- Duplicate requests do not create additional refunds.
- Repeated requests return the existing refund result where appropriate.
- Different payloads using the same key are rejected.
- Database and provider idempotency mechanisms are integrated.
- Tests cover duplicate, concurrent and retry scenarios.

**Acceptance Criteria:**
1. Every refund initiation operation must have an idempotency key.
2. The system stores the key and its operation result.
3. Repeating a request with the same key and same payload must not create another refund.
4. Reusing the same key with a different payload must be rejected.
5. Concurrent duplicate requests must not create duplicate provider refunds.
6. Timeout retries must first check the existing operation state.
7. Provider-supported idempotency must be used where available.
8. Idempotency records must be associated with the correct refund operation.
9. Failed or unknown operations must follow the approved retry policy.
10. Idempotency behavior must be covered by integration tests.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| idempotency_record_id | UUID | Record identifier |
| idempotency_key | String | Unique operation key |
| operation_type | String | REFUND |
| operation_reference_id | UUID | Refund identifier |
| request_hash | String | Hash of normalized request |
| operation_status | Enum | IN_PROGRESS, SUCCEEDED, FAILED, UNKNOWN |
| response_snapshot | JSONB | Stored safe response |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |
| expires_at | DateTime | Retention/expiry timestamp, if applicable |

**Suggested APIs:**
- `POST /api/v1/admin/returns/{return_request_id}/refunds`

**Dependencies:** US-RET-008, EPIC-09.

## 4. Proposed Return and Refund Statuses

### Return Statuses

| Status | Description |
|---|---|
| REQUESTED | Customer submitted a return request |
| UNDER_REVIEW | Awaiting staff review |
| APPROVED | Return request approved |
| REJECTED | Return request rejected |
| PICKUP_SCHEDULED | Return pickup scheduled |
| IN_TRANSIT | Returned product is in transit |
| RECEIVED | Returned product received |
| INSPECTION_PENDING | Awaiting inspection |
| INSPECTED | Inspection completed |
| COMPLETED | Return workflow completed |
| CANCELLED | Return request cancelled |

The exact transitions and whether a separate pickup workflow is required must be approved.

### Refund Statuses

| Status | Description |
|---|---|
| PENDING | Refund is eligible but not yet initiated |
| INITIATED | Refund request sent to provider |
| PROCESSING | Provider is processing the refund |
| SUCCEEDED | Provider confirms successful refund |
| FAILED | Provider confirms failure |
| UNKNOWN | Provider outcome is not yet known |
| CANCELLED | Refund operation cancelled where supported |

Return and refund statuses must remain separate. An approved return does not mean the refund is successful.

## 5. Proposed Database Design

### Table: return_requests

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Original order |
| customer_id | UUID | Requesting customer |
| return_status | VARCHAR(30) | Current return status |
| requested_at | TIMESTAMPTZ | Request timestamp |
| reviewed_by | UUID | Reviewing staff member |
| reviewed_at | TIMESTAMPTZ | Review timestamp |
| completed_at | TIMESTAMPTZ | Completion timestamp |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

### Table: return_request_items

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| return_request_id | UUID | Return request |
| order_item_id | UUID | Original order item |
| product_id | UUID | Product reference |
| variant_id | UUID | Variant reference |
| requested_quantity | INTEGER | Requested quantity |
| approved_quantity | INTEGER | Approved quantity |
| received_quantity | INTEGER | Received quantity |
| inspected_quantity | INTEGER | Inspected quantity |
| created_at | TIMESTAMPTZ | Creation timestamp |

### Table: return_reasons

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| reason_code | VARCHAR(50) | Unique reason code |
| reason_name | VARCHAR(150) | Customer-facing reason |
| description | TEXT | Description |
| is_active | BOOLEAN | Active status |
| created_at | TIMESTAMPTZ | Creation timestamp |

### Table: return_events

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| return_request_id | UUID | Return request |
| actor_id | UUID | Staff, customer or system actor |
| previous_status | VARCHAR(30) | Previous status |
| new_status | VARCHAR(30) | New status |
| event_type | VARCHAR(50) | Event type |
| notes | TEXT | Event notes |
| created_at | TIMESTAMPTZ | Event timestamp |

### Table: return_inspections

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| return_request_id | UUID | Return request |
| order_item_id | UUID | Original order item |
| inspected_quantity | INTEGER | Inspected quantity |
| product_condition | VARCHAR(30) | Condition |
| restock_eligible | BOOLEAN | Restocking decision |
| inspection_notes | TEXT | Findings |
| inspected_by | UUID | Inspector |
| inspected_at | TIMESTAMPTZ | Inspection time |
| inventory_movement_id | UUID | Inventory movement reference |

Refund execution records should remain owned by EPIC-09. EPIC-14 should reference those records instead of creating a second independent financial refund ledger.

## 6. Return and Refund Lifecycle

Proposed high-level workflow:

1. Customer opens an eligible delivered order.
2. Customer selects the product and quantity to return.
3. Backend validates order ownership.
4. Backend validates the return window.
5. Backend validates returnable quantity.
6. Customer selects a return reason.
7. System creates a return request.
8. Authorized staff review the request.
9. Staff approve or reject the request.
10. Approved product is collected or shipped back.
11. Returned product is received.
12. Authorized staff inspect the product.
13. Inventory is restored only when the condition policy allows it.
14. System calculates eligible refund amount.
15. Authorized workflow initiates the refund through the original payment provider.
16. Provider response or verified event updates refund status.
17. Customer can view return and refund status.
18. Return and refund histories remain available for audit.

## 7. Cross-Epic Dependencies

| Related Epic | Dependency |
|---|---|
| EPIC-01 | Customer and staff authentication and authorization |
| EPIC-02 | Customer ownership and account information |
| EPIC-05 | Inventory restoration and stock movement |
| EPIC-08 | Original order, order-item details and order lifecycle |
| EPIC-09 | Original payment transaction and refund execution |
| EPIC-12 | Return and refund administration and reporting |
| EPIC-13 | Historical pricing, discounts, GST and shipping calculations |
| EPIC-15 | Return and refund notifications |
| EPIC-16 | Database and application foundation |
| EPIC-17 | Testing and idempotency validation |

## 8. Common Definition of Ready

Before any story enters development:
- Business objective and user story are understood.
- Acceptance criteria are reviewed and approved.
- Required fields and data types are agreed.
- Business rules and edge cases are documented.
- Dependencies are identified.
- API request and response behavior is defined.
- Database impact is understood.
- Security and authorization requirements are clear.
- Relevant test scenarios can be identified.

## 9. Common Definition of Done

A story is complete only when:
- Implementation follows the agreed architecture.
- Pydantic request and response schemas are implemented.
- Business logic is placed in the service layer.
- Data access is implemented using SQLAlchemy.
- PostgreSQL constraints and migrations are included where required.
- Authentication and authorization are enforced.
- Unit and integration tests pass.
- API documentation is updated.
- Error handling and logging are implemented.
- Code review is completed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 10. Review Status

**EPIC-14: Pending User Review**

All 10 user stories, status definitions, fields, APIs and database structures are detailed proposals.

The return window, return eligibility, condition policy, refund calculation and provider-refund policies must be reviewed and approved before implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.