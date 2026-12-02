# EPIC-05: Inventory Management
**Document ID:** EC-AGILE-EPIC-05  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review

## 1. Epic Overview

**Business Objective:** Maintain accurate stock at sellable variant level and prevent overselling.

**Primary Actors:**
- Inventory Manager
- Administrator
- System

**Scope:**
- Stock receiving
- Stock adjustment
- Stock reduction
- Stock availability
- Inventory reservation
- Reservation release
- Low-stock alerts
- Stock movement history
- Concurrency-safe stock operations
- Inventory reporting

**Important Business Rules:**
1. Inventory must be maintained at the sellable product variant level.
2. Each sellable variant must have an inventory record.
3. Available stock = Total stock − Reserved stock.
4. Reserved stock cannot exceed total stock.
5. Stock cannot become negative.
6. Every manual stock adjustment must have a reason.
7. Every stock-changing operation must be recorded in inventory movement history.
8. Reservation and release operations must be atomic and idempotent.
9. Concurrent checkout operations must not oversell inventory.
10. Product catalog management belongs to EPIC-03; inventory quantities and movements belong to EPIC-05.

---

# 2. Detailed User Stories

## US-INV-001: Add Stock

**User Story:**  
As an inventory manager, I want to add stock so that received goods are reflected in inventory.

**Business Purpose:**  
When the company receives new products from its supplier, the inventory manager must record the received quantity. The available inventory should increase accordingly.

### Definition of Ready (DoR)
- The inventory manager must be authenticated.
- The user must have stock-receiving permission.
- The product variant must exist and be active or otherwise eligible for stock receipt.
- An inventory record must exist or be created according to the inventory initialization policy.
- The received quantity must be defined as a positive integer.
- The stock receipt reason or reference must be available.
- The stock update and movement-recording rules must be defined.

### Definition of Done (DoD)
- An authorized inventory manager can add stock.
- The system validates the variant and received quantity.
- Total stock increases by the received quantity.
- Reserved stock remains unchanged.
- Available stock is recalculated correctly.
- An inventory movement record is created.
- The operation is protected against partial database updates.
- Unit and integration tests pass.

### Acceptance Criteria
1. Only authorized inventory managers or administrators can add stock.
2. The selected product variant must exist.
3. Received quantity must be greater than zero.
4. Total stock must increase by the received quantity.
5. Reserved stock must not change.
6. Available stock must reflect the updated total.
7. The system must record the stock receipt in inventory movement history.
8. The movement record must contain the actor, quantity, reason and timestamp.
9. If the database transaction fails, neither the stock update nor its movement record should be committed.
10. Duplicate receipt requests must be protected using an appropriate reference or idempotency mechanism.

### Required Field Names

**Request fields:**
- `variant_id`
- `quantity`
- `reason`
- `reference_number`
- `notes`

**Database fields – inventory:**
- `id`
- `variant_id`
- `total_quantity`
- `reserved_quantity`
- `created_at`
- `updated_at`

**Database fields – inventory_movements:**
- `id`
- `variant_id`
- `movement_type`
- `quantity`
- `quantity_before`
- `quantity_after`
- `reason`
- `reference_number`
- `performed_by`
- `created_at`

**Suggested API:**
- `POST /api/v1/admin/inventory/stock-receipts`

**Dependencies:**
- EPIC-03: Product Management
- EPIC-16: Database Foundation
- EPIC-01: Authentication and Authorization

---

## US-INV-002: Adjust Stock

**User Story:**  
As an inventory manager, I want to adjust stock so that inventory discrepancies can be corrected.

**Business Purpose:**  
Physical stock counts may differ from system records because of damaged products, missing items, counting errors or other operational issues. Authorized staff must be able to correct those discrepancies with an audit trail.

### Definition of Ready (DoR)
- Inventory adjustment permissions must be defined.
- The product variant must be identifiable.
- Adjustment quantity or target quantity behavior must be decided.
- Adjustment reasons must be defined.
- Rules for adjustments involving reserved stock must be established.
- An inventory movement record structure must be available.

### Definition of Done (DoD)
- Authorized staff can submit stock adjustments.
- The system validates the adjustment and reason.
- Stock cannot become negative or fall below reserved quantity.
- Every successful adjustment creates a movement record.
- Failed adjustments leave inventory unchanged.
- Adjustment history can be audited.
- Relevant tests pass.

### Acceptance Criteria
1. Only authorized staff can adjust inventory.
2. The adjustment must identify a valid product variant.
3. The adjustment must include a reason.
4. The system must support increasing and decreasing stock.
5. The resulting total stock cannot be negative.
6. The resulting total stock cannot be less than reserved stock.
7. The system must record the previous quantity and resulting quantity.
8. The system must record who performed the adjustment and when.
9. An invalid adjustment must not modify inventory.
10. Every successful adjustment must create exactly one corresponding movement record.

### Required Field Names

**Request fields:**
- `variant_id`
- `adjustment_quantity`
- `adjustment_type`
- `reason`
- `notes`

**Possible adjustment types:**
- `INCREASE`
- `DECREASE`

**Database fields:**
- `id`
- `variant_id`
- `total_quantity`
- `reserved_quantity`
- `adjustment_type`
- `quantity_before`
- `quantity_after`
- `reason`
- `performed_by`
- `created_at`

**Suggested API:**
- `POST /api/v1/admin/inventory/adjustments`

**Dependencies:**
- US-INV-001
- US-INV-008
- EPIC-01: Authentication and Authorization

---

## US-INV-003: Reduce Stock During Approved Operations

**User Story:**  
As the system, I want to reduce stock during approved operations so that inventory remains accurate.

**Business Purpose:**  
Stock must decrease when an approved business operation consumes inventory. For example, when an order is confirmed or fulfilled according to the selected inventory policy.

The system must not reduce stock for an operation that is not authorized by the order and inventory lifecycle rules.

### Definition of Ready (DoR)
- The approved stock-consuming operations must be identified.
- The order and inventory lifecycle must be defined.
- The exact point at which reserved stock becomes deducted from total stock must be agreed.
- Inventory movement types must be defined.
- Rules for cancellation and failed payment must be documented.
- Transaction boundaries must be established.

### Definition of Done (DoD)
- Stock reduction is triggered only by approved operations.
- The system validates available or reserved quantity as appropriate.
- Total and reserved quantities are updated consistently.
- The operation cannot create negative stock.
- A movement record is created.
- Duplicate processing does not deduct stock twice.
- Automated tests cover success, failure and repeated processing.

### Acceptance Criteria
1. Only approved system operations can reduce stock.
2. The system must validate the variant and requested quantity.
3. The requested quantity must be positive.
4. Stock cannot become negative.
5. A successful stock deduction must update the appropriate inventory quantities.
6. A stock movement record must be created for the deduction.
7. The deduction and movement record must be committed atomically.
8. Reprocessing the same approved business event must not deduct stock twice.
9. Failed operations must not leave partially updated inventory.
10. Cancellation or refund processing must follow the separately defined inventory-restoration policy.

### Required Field Names

**Internal operation fields:**
- `variant_id`
- `quantity`
- `operation_type`
- `reference_type`
- `reference_id`
- `idempotency_key`

**Database fields:**
- `id`
- `variant_id`
- `total_quantity`
- `reserved_quantity`
- `movement_type`
- `quantity_before`
- `quantity_after`
- `reference_type`
- `reference_id`
- `created_at`

**Suggested internal service methods:**
- `deduct_stock()`
- `validate_stock_deduction()`
- `record_stock_movement()`

**Dependencies:**
- EPIC-08: Order Management
- EPIC-09: Payment Management
- US-INV-005
- US-INV-008
- US-INV-009

---

## US-INV-004: View Available Stock

**User Story:**  
As a customer, I want to see available stock so that I can understand product availability.

**Business Purpose:**  
Customers should be able to understand whether a product variant is available before adding it to their cart or proceeding to checkout.

The system must expose availability without revealing internal inventory information unnecessarily.

### Definition of Ready (DoR)
- Product variants must be available from EPIC-03.
- Inventory quantity calculation must be defined.
- Customer-facing availability states must be agreed.
- Public inventory response fields must be defined.
- Rules for inactive and discontinued variants must be established.

### Definition of Done (DoD)
- Customers can retrieve availability for eligible variants.
- Available quantity is calculated correctly.
- Internal stock details are not unnecessarily exposed.
- Unavailable and inactive variants are handled correctly.
- Availability responses are tested.

### Acceptance Criteria
1. The system must calculate available quantity as:

   `available_quantity = total_quantity - reserved_quantity`

2. Available quantity must never be negative.
3. A customer can view product or variant availability.
4. The response must distinguish available and unavailable products.
5. Inactive or unavailable variants must not be presented as purchasable.
6. The API must not expose internal adjustment reasons or staff details.
7. Availability displayed to customers is informational; checkout must validate stock again.
8. The system must return a consistent availability response.

### Required Field Names

**Request fields:**
- `variant_id`

**Response fields:**
- `variant_id`
- `is_available`
- `available_quantity`
- `availability_status`

**Internal database fields:**
- `variant_id`
- `total_quantity`
- `reserved_quantity`

**Suggested API:**
- `GET /api/v1/products/{product_id}/variants/{variant_id}/availability`

**Dependencies:**
- EPIC-03: Product Management
- US-INV-001
- US-INV-005

---

## US-INV-005: Reserve Inventory During Checkout

**User Story:**  
As the system, I want to reserve inventory during checkout so that concurrent customers cannot purchase the same unavailable units.

**Business Purpose:**  
When multiple customers attempt to purchase the same variant at nearly the same time, the system must ensure that available units are allocated safely.

A reservation temporarily allocates stock to a checkout or order without treating it as permanently sold.

### Definition of Ready (DoR)
- Checkout workflow must be defined.
- Inventory reservation duration must be agreed.
- Reservation ownership and reference rules must be defined.
- Order and payment lifecycle dependencies must be documented.
- Atomic stock update strategy must be selected.
- Database transaction boundaries must be defined.
- Reservation expiry and failure behavior must be specified.

### Definition of Done (DoD)
- Checkout can reserve stock atomically.
- The system validates the requested quantity against available stock.
- Concurrent requests cannot reserve more than the available quantity.
- Reservation records are stored.
- Reserved quantity is updated consistently.
- Failed reservations do not leave partial updates.
- Repeated requests are protected from duplicate reservations.
- Concurrency and integration tests pass.

### Acceptance Criteria
1. Inventory must be validated before creating a reservation.
2. Requested quantity must be greater than zero.
3. Available stock must be sufficient for the requested quantity.
4. Reservation creation and reserved-quantity update must be atomic.
5. A reservation must be associated with a checkout or order reference.
6. The reservation must have a status and expiry timestamp.
7. Reserved quantity must increase by the requested quantity after successful reservation.
8. Two concurrent customers must not reserve the same final available unit.
9. A failed reservation must not modify reserved quantity.
10. Repeated processing of the same checkout request must not create duplicate reservations.
11. Reservation expiry must follow the configured reservation policy.

### Required Field Names

**Internal request fields:**
- `variant_id`
- `quantity`
- `order_id`
- `checkout_reference`
- `idempotency_key`

**Database fields – inventory_reservations:**
- `id`
- `order_id`
- `variant_id`
- `quantity`
- `reservation_status`
- `reserved_at`
- `expires_at`
- `released_at`
- `created_at`
- `updated_at`

**Suggested reservation statuses:**
- `ACTIVE`
- `CONSUMED`
- `RELEASED`
- `EXPIRED`

**Suggested internal service methods:**
- `reserve_inventory()`
- `validate_available_stock()`
- `create_reservation()`

**Dependencies:**
- EPIC-06: Shopping Cart Management
- EPIC-08: Order Management
- EPIC-09: Payment Management
- US-INV-004
- US-INV-009

---

## US-INV-006: Release Expired or Cancelled Reservations

**User Story:**  
As the system, I want to release expired or cancelled reservations so that stock becomes available again.

**Business Purpose:**  
A customer may abandon checkout, payment may fail, or an order may be cancelled. In these cases, the system must release eligible reserved stock so other customers can purchase it.

### Definition of Ready (DoR)
- Reservation statuses must be defined.
- Reservation expiry duration must be configured.
- Cancellation and payment-failure triggers must be identified.
- Reservation ownership and order references must be available.
- Duplicate release prevention must be designed.
- Background job or event-processing strategy must be selected.

### Definition of Done (DoD)
- Expired reservations can be identified and released.
- Eligible cancelled reservations can be released.
- Reserved quantity is reduced correctly.
- Release processing is idempotent.
- Reservation state and inventory updates are atomic.
- Failed processing can be retried safely.
- Tests cover duplicate release and concurrent release attempts.

### Acceptance Criteria
1. Only active reservations can be released.
2. Expired reservations must be eligible for release.
3. Reservations associated with approved cancellation or payment-failure events must be eligible according to the order lifecycle policy.
4. Reserved quantity must decrease by the reservation quantity.
5. Total stock must not be reduced when a reservation is released.
6. A released reservation must not be released again.
7. The reservation status must be updated.
8. Release and inventory update must happen atomically.
9. Repeated release requests must not change inventory more than once.
10. Failed releases must be retryable without causing duplicate stock updates.

### Required Field Names

**Internal operation fields:**
- `reservation_id`
- `order_id`
- `release_reason`
- `trigger_event`

**Database fields:**
- `id`
- `reservation_status`
- `quantity`
- `released_at`
- `expires_at`
- `updated_at`

**Suggested internal service methods:**
- `release_reservation()`
- `release_expired_reservations()`
- `release_order_reservations()`

**Suggested background job:**
- Periodic task to identify and release expired reservations.

**Dependencies:**
- US-INV-005
- EPIC-08: Order Management
- EPIC-09: Payment Management
- EPIC-15: Notification Management

---

## US-INV-007: Low-Stock Alerts

**User Story:**  
As an inventory manager, I want low-stock alerts so that replenishment can be planned.

**Business Purpose:**  
The inventory manager should be notified when a product variant reaches or falls below its configured low-stock threshold.

### Definition of Ready (DoR)
- Low-stock threshold ownership must be defined.
- Threshold configuration must be available per variant.
- Low-stock calculation rules must be agreed.
- Notification channels must be identified.
- Alert frequency and duplicate-notification rules must be defined.

### Definition of Done (DoD)
- Authorized staff can configure low-stock thresholds.
- The system identifies variants at or below the threshold.
- Low-stock notifications are generated.
- Duplicate alerts are controlled.
- Threshold changes are validated.
- Tests cover threshold boundaries and notification behavior.

### Acceptance Criteria
1. A low-stock threshold can be configured for a sellable variant.
2. Threshold values cannot be negative.
3. The system must compare available stock against the configured threshold.
4. A variant must be identified as low stock when available quantity is less than or equal to the threshold.
5. The system must identify variants that fall below the threshold after a stock-changing operation.
6. Low-stock alerts must identify the affected variant and current available quantity.
7. Repeated checks must not generate uncontrolled duplicate alerts.
8. Alerts must be sent to the configured operational recipients or notification channel.
9. Variants without a configured threshold must follow the agreed default policy.

### Required Field Names

**Request fields:**
- `variant_id`
- `low_stock_threshold`
- `notification_enabled`

**Response fields:**
- `variant_id`
- `available_quantity`
- `low_stock_threshold`
- `is_low_stock`

**Database fields:**
- `id`
- `variant_id`
- `low_stock_threshold`
- `notification_enabled`
- `last_alerted_at`
- `created_at`
- `updated_at`

**Suggested APIs:**
- `PUT /api/v1/admin/inventory/{variant_id}/threshold`
- `GET /api/v1/admin/inventory/low-stock`

**Dependencies:**
- US-INV-004
- US-INV-008
- EPIC-15: Notification Management

---

## US-INV-008: Stock Movement History

**User Story:**  
As an administrator, I want stock movement history so that inventory changes can be audited.

**Business Purpose:**  
Every inventory change must be traceable. Administrators should be able to identify when stock changed, what caused the change, how much changed, and which user or system operation initiated it.

### Definition of Ready (DoR)
- Inventory movement types must be defined.
- Movement records must reference product variants.
- User and system operation references must be available.
- Audit retention policy must be defined.
- Search, filtering and pagination requirements must be established.

### Definition of Done (DoD)
- Every successful stock-changing operation creates a movement record.
- Movement records include before and after quantities.
- Records identify the actor or system source.
- Administrators can retrieve movement history.
- Historical movement records cannot be silently modified or deleted.
- Tests verify movement creation and retrieval.

### Acceptance Criteria
1. Every successful stock addition must create a movement record.
2. Every successful manual stock adjustment must create a movement record.
3. Every stock deduction and reservation-related inventory change must be auditable.
4. Each movement must identify the affected variant.
5. Each movement must include movement type and quantity.
6. Each movement must include the before and after inventory values relevant to the operation.
7. Each movement must include a reason or business reference where applicable.
8. The record must identify the actor or system process.
9. Administrators can filter history by variant, movement type, date range and actor where applicable.
10. Movement history must support pagination.
11. Historical audit records must not be silently overwritten.
12. Movement records and corresponding inventory updates must be committed atomically.

### Required Field Names

**Request/query fields:**
- `variant_id`
- `movement_type`
- `start_date`
- `end_date`
- `performed_by`
- `page`
- `page_size`

**Response fields:**
- `movement_id`
- `variant_id`
- `movement_type`
- `quantity`
- `quantity_before`
- `quantity_after`
- `reason`
- `reference_type`
- `reference_id`
- `performed_by`
- `created_at`

**Database fields:**
- `id`
- `variant_id`
- `movement_type`
- `quantity`
- `quantity_before`
- `quantity_after`
- `reason`
- `reference_type`
- `reference_id`
- `performed_by`
- `created_at`

**Suggested API:**
- `GET /api/v1/admin/inventory/movements`

**Dependencies:**
- US-INV-001
- US-INV-002
- US-INV-003
- US-INV-005
- US-INV-006

---

## US-INV-009: Concurrency-Safe Stock Operations

**User Story:**  
As the system, I want concurrency-safe stock operations so that overselling is prevented.

**Business Purpose:**  
When multiple customers attempt to reserve or purchase the last available units simultaneously, only requests that can be fulfilled must succeed.

This is a critical backend engineering requirement involving database transactions, row-level locking or atomic conditional updates.

### Definition of Ready (DoR)
- PostgreSQL transaction boundaries must be defined.
- Inventory update strategy must be selected.
- Concurrency scenarios must be documented.
- Reservation logic must be available.
- Idempotency requirements must be defined.
- Database isolation and locking behavior must be understood.
- Concurrent test scenarios must be designed.

### Definition of Done (DoD)
- Stock operations use a concurrency-safe database strategy.
- Concurrent requests cannot oversell inventory.
- Failed transactions roll back correctly.
- Reservation and stock movement records remain consistent.
- Duplicate operations are safely handled.
- Integration tests simulate concurrent stock requests.
- The solution is validated against PostgreSQL.

### Acceptance Criteria
1. Inventory updates must be protected from race conditions.
2. The system must validate available stock as part of the atomic operation.
3. Concurrent requests must not both succeed when only one unit is available.
4. Total stock must never become negative.
5. Reserved stock must never exceed total stock.
6. Inventory updates must use a database transaction.
7. The implementation must use a suitable concurrency-control approach, such as:
   - PostgreSQL row-level locking using `SELECT ... FOR UPDATE`, or
   - An atomic conditional `UPDATE` with appropriate quantity conditions.
8. The system must handle transaction conflicts or lock-related failures safely.
9. Duplicate business operations must be protected through idempotency.
10. Inventory and movement records must remain consistent after successful commits and failed rollbacks.
11. Automated tests must cover simultaneous requests for the same variant.
12. The concurrency test must demonstrate that successful reservations never exceed available stock.

### Required Field Names

**Internal operation fields:**
- `variant_id`
- `requested_quantity`
- `available_quantity`
- `idempotency_key`
- `reference_id`

**Database fields:**
- `id`
- `variant_id`
- `total_quantity`
- `reserved_quantity`
- `updated_at`

**Technical implementation concepts:**
- SQLAlchemy transaction management
- PostgreSQL row-level locking
- Atomic conditional updates
- Unique constraints where required
- Idempotency keys
- Transaction rollback
- Concurrent integration testing

**Suggested internal service methods:**
- `lock_inventory_record()`
- `validate_available_quantity()`
- `execute_atomic_stock_update()`
- `handle_concurrent_stock_operation()`

**Dependencies:**
- US-INV-001 through US-INV-008
- EPIC-16: Application Architecture and Database Foundation
- EPIC-17: Quality Assurance and Performance

---

## US-INV-010: Inventory Reports

**User Story:**  
As an administrator, I want inventory reports so that I can monitor stock levels.

**Business Purpose:**  
Administrators need a consolidated view of inventory to understand current stock, reserved quantities, available quantities, low-stock variants and inventory movements.

### Definition of Ready (DoR)
- Inventory reporting requirements must be defined.
- Report filters must be identified.
- Required inventory metrics must be agreed.
- Admin access permissions must be available.
- Pagination and report performance requirements must be established.

### Definition of Done (DoD)
- Authorized administrators can retrieve inventory reports.
- Reports calculate stock values accurately.
- Filters and pagination work correctly.
- Low-stock information is available.
- Report results are consistent with inventory records.
- Tests cover report calculations and filtering.

### Acceptance Criteria
1. Only authorized administrators can access inventory reports.
2. Reports must show product and variant identification.
3. Reports must include total stock.
4. Reports must include reserved stock.
5. Reports must include available stock.
6. Reports must identify low-stock variants.
7. Reports must support filtering by product, variant and stock status.
8. Reports must support pagination.
9. Report calculations must follow the same inventory rules used by the operational APIs.
10. Reports must not modify inventory data.
11. The system must return consistent results for the requested report criteria.

### Required Field Names

**Query fields:**
- `product_id`
- `variant_id`
- `stock_status`
- `low_stock_only`
- `page`
- `page_size`

**Response fields:**
- `product_id`
- `product_name`
- `variant_id`
- `sku`
- `total_quantity`
- `reserved_quantity`
- `available_quantity`
- `low_stock_threshold`
- `is_low_stock`
- `updated_at`

**Suggested APIs:**
- `GET /api/v1/admin/inventory/reports`
- `GET /api/v1/admin/inventory/summary`

**Dependencies:**
- US-INV-001
- US-INV-002
- US-INV-004
- US-INV-007
- US-INV-008
- EPIC-12: Admin Dashboard and Reporting

---

# 3. Proposed Database Design

The following are proposed tables for EPIC-05. Final table names, constraints and relationships must be confirmed during database design.

## 3.1 inventory

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| variant_id | UUID | Reference to product variant |
| total_quantity | INTEGER | Total physical stock |
| reserved_quantity | INTEGER | Stock temporarily reserved |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

Suggested constraints:
- Unique constraint on `variant_id`.
- `total_quantity >= 0`.
- `reserved_quantity >= 0`.
- `reserved_quantity <= total_quantity`.

## 3.2 inventory_reservations

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Related order |
| variant_id | UUID | Reserved variant |
| quantity | INTEGER | Reserved quantity |
| reservation_status | VARCHAR | Reservation lifecycle status |
| reserved_at | TIMESTAMPTZ | Reservation timestamp |
| expires_at | TIMESTAMPTZ | Expiry timestamp |
| released_at | TIMESTAMPTZ | Release timestamp |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

## 3.3 inventory_movements

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| variant_id | UUID | Affected variant |
| movement_type | VARCHAR | Type of stock movement |
| quantity | INTEGER | Quantity affected |
| quantity_before | INTEGER | Previous quantity |
| quantity_after | INTEGER | Resulting quantity |
| reason | TEXT | Business reason |
| reference_type | VARCHAR | Related business entity |
| reference_id | UUID | Related entity identifier |
| performed_by | UUID | User or system actor |
| created_at | TIMESTAMPTZ | Movement timestamp |

## 3.4 inventory_thresholds

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| variant_id | UUID | Related variant |
| low_stock_threshold | INTEGER | Low-stock threshold |
| notification_enabled | BOOLEAN | Alert setting |
| last_alerted_at | TIMESTAMPTZ | Last alert timestamp |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

---

# 4. Proposed Inventory Movement Types

| Movement Type | Meaning |
|---|---|
| STOCK_RECEIVED | New stock received |
| STOCK_ADJUSTMENT_IN | Manual stock increase |
| STOCK_ADJUSTMENT_OUT | Manual stock decrease |
| STOCK_RESERVED | Stock reserved for checkout/order |
| STOCK_RELEASED | Previously reserved stock released |
| STOCK_DEDUCTED | Stock permanently deducted |
| STOCK_RETURNED | Returned stock added back, if eligible |
| STOCK_DAMAGED | Stock marked as damaged |

Note: The exact movement types and their quantity semantics must be finalized. In particular, reservations change reserved quantity, while permanent deductions change total quantity.

---

# 5. Cross-Story Dependencies

| User Story | Depends On | Reason |
|---|---|---|
| US-INV-001 | EPIC-03, EPIC-01, EPIC-16 | Variant validation, authorization and database |
| US-INV-002 | US-INV-001, US-INV-008 | Stock adjustment and audit history |
| US-INV-003 | US-INV-005, EPIC-08, EPIC-09 | Approved stock deduction lifecycle |
| US-INV-004 | EPIC-03, US-INV-001 | Product variant availability |
| US-INV-005 | US-INV-009, EPIC-08, EPIC-09 | Atomic checkout reservation |
| US-INV-006 | US-INV-005, EPIC-08, EPIC-09 | Reservation release triggers |
| US-INV-007 | US-INV-004, EPIC-15 | Availability calculation and alerts |
| US-INV-008 | US-INV-001, US-INV-002, US-INV-003, US-INV-005, US-INV-006 | Complete movement audit trail |
| US-INV-009 | EPIC-16, EPIC-17 | Database concurrency and testing |
| US-INV-010 | US-INV-004, US-INV-007, US-INV-008, EPIC-12 | Reporting and metrics |

---

# 6. Common Definition of Ready

Before a story enters implementation:
1. Business requirement and user-story intent are clear.
2. Acceptance criteria are reviewed.
3. Required fields and validation rules are identified.
4. API behavior is agreed.
5. Database impact is understood.
6. Dependencies are identified.
7. Relevant inventory business rules are approved.
8. Negative and failure scenarios are considered.
9. Testing approach is defined.

# 7. Common Definition of Done

A story is complete only when:
1. Implementation follows the agreed architecture.
2. Python and SQLAlchemy code follows project conventions.
3. Pydantic request and response schemas are implemented where applicable.
4. PostgreSQL constraints and migrations are included where required.
5. Business logic is implemented in the service layer.
6. Authorization and input validation are enforced.
7. Unit and integration tests pass.
8. Concurrency tests are included for relevant stock operations.
9. API documentation is updated.
10. No unresolved critical defects remain.
11. Code review is completed.
12. Git changes are committed and pushed.
13. Acceptance criteria are verified.

---

# 8. Review Status

**EPIC-05 contains 10 user stories.**

Current status: Detailed Draft – Pending Review.

No story points, sprint assignments or implementation tasks have been finalized. Those should be decided only after the individual stories and business rules are reviewed.