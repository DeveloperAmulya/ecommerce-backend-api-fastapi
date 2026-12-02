# EPIC-12: Admin Dashboard and Reporting

**Document ID:** EC-ADM-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Give the company centralized business visibility and operational controls.

**Primary Actors:** Administrator, Staff.

**Epic Description:**

The Admin Dashboard and Reporting module provides administrators and authorized staff with centralized access to business metrics, customer management, catalog operations, inventory monitoring, order processing, payment monitoring, coupon management and business reports.

The system must enforce role-based permissions and maintain audit logs for sensitive administrative activities.

The internal back-office interface will be developed using Django. Business operations and data access will be handled through protected FastAPI REST APIs.

## 2. Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-ADM-001 | Only authenticated administrators and authorized staff can access the admin dashboard. |
| BR-ADM-002 | Dashboard metrics must follow documented business definitions. |
| BR-ADM-003 | Staff can access only the modules permitted by their assigned roles. |
| BR-ADM-004 | Customer account operations must follow customer-management policies. |
| BR-ADM-005 | Product operations must follow catalog-management permissions. |
| BR-ADM-006 | Inventory metrics must use the inventory module's authoritative stock values. |
| BR-ADM-007 | Order operations must follow the approved order lifecycle and state transitions. |
| BR-ADM-008 | Payment reports must distinguish payment attempts, successful payments, failures and refunds. |
| BR-ADM-009 | Coupon operations must follow coupon eligibility and usage restrictions. |
| BR-ADM-010 | Sales and revenue reports must use documented financial definitions. |
| BR-ADM-011 | Refunds must be reported separately from sales and payment collections. |
| BR-ADM-012 | Best-selling product reports must use valid order-item data and a documented ranking metric. |
| BR-ADM-013 | Sensitive administrative operations must generate audit records. |
| BR-ADM-014 | Audit records must identify the actor, action and timestamp. |
| BR-ADM-015 | Staff permissions must follow the approved role-permission matrix. |
| BR-ADM-016 | Dashboard and report endpoints must enforce authorization on the backend. |
| BR-ADM-017 | Reports must support appropriate date filters and pagination or aggregation. |
| BR-ADM-018 | Administrative interfaces must not bypass FastAPI business validation. |

## 3. Detailed User Stories

### US-ADM-001: Business Dashboard

**User Story:**

As an administrator, I want a business dashboard so that I can monitor platform performance.

**Definition of Ready (DoR):**
- Dashboard metrics are identified.
- Business calculation definitions are documented.
- Reporting date ranges are defined.
- Dashboard access permissions are established.
- Data sources and dependencies are identified.
- Expected API response structure is agreed.

**Definition of Done (DoD):**
- Authorized administrators can access the dashboard.
- Dashboard metrics are calculated using approved definitions.
- Date filters work correctly.
- Metric values are validated against source records.
- Dashboard APIs enforce authorization.
- Tests cover metric calculations and date boundaries.
- Dashboard documentation is updated.

**Acceptance Criteria:**
1. Administrator can access the business dashboard.
2. Dashboard displays total registered customers.
3. Dashboard displays active customers according to the approved definition.
4. Dashboard displays total products and active products.
5. Dashboard displays total orders and relevant order statuses.
6. Dashboard displays sales and revenue metrics according to approved definitions.
7. Dashboard displays payment and refund summaries.
8. Dashboard supports date-based filtering where applicable.
9. Metrics must be calculated using backend data.
10. Unauthorized staff cannot access restricted dashboard information.
11. Dashboard values must not include duplicate or invalid financial records.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| start_date | Date | Report start date |
| end_date | Date | Report end date |
| total_customers | Integer | Total customer count |
| active_customers | Integer | Active customer count |
| total_products | Integer | Total product count |
| active_products | Integer | Active product count |
| total_orders | Integer | Total orders |
| pending_orders | Integer | Pending orders |
| completed_orders | Integer | Completed orders |
| cancelled_orders | Integer | Cancelled orders |
| total_sales | Decimal | Sales according to approved definition |
| total_revenue | Decimal | Revenue according to approved definition |
| total_payments | Decimal | Successful payment amount |
| total_refunds | Decimal | Successful refund amount |
| currency | String | Reporting currency |
| generated_at | DateTime | Dashboard generation timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/dashboard/overview`
- `GET /api/v1/admin/dashboard/metrics`

**Dependencies:** EPIC-01, EPIC-02, EPIC-03, EPIC-08, EPIC-09, EPIC-13.

---

### US-ADM-002: Customer Management

**User Story:**

As an administrator, I want customer management so that customer accounts can be controlled.

**Definition of Ready (DoR):**
- Customer-management permissions are defined.
- Customer status values are established.
- Customer search and filtering requirements are documented.
- Account activation and deactivation rules are agreed.
- Customer privacy and data-access restrictions are documented.

**Definition of Done (DoD):**
- Authorized administrators can view customers.
- Customer search and filters work correctly.
- Permitted account operations are implemented.
- Unauthorized operations are rejected.
- Sensitive customer information is protected.
- Administrative actions are audited.
- Tests cover access control and customer status changes.

**Acceptance Criteria:**
1. Authorized administrators can view customer records.
2. Administrators can search customers using approved fields.
3. Administrators can filter customers by account status.
4. Administrators can view customer profile information.
5. Authorized administrators can activate or deactivate accounts.
6. Customer account operations must follow EPIC-02 rules.
7. Unauthorized staff cannot modify customer accounts.
8. Administrative changes must generate audit records.
9. Sensitive customer information must not be unnecessarily exposed.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| customer_id | UUID | Customer identifier |
| full_name | String | Customer name |
| email | String | Customer email |
| phone_number | String | Customer contact number, if available |
| account_status | Enum | Customer account status |
| created_at | DateTime | Registration timestamp |
| updated_at | DateTime | Last update timestamp |
| page | Integer | Pagination page |
| page_size | Integer | Records per page |
| search | String | Customer search term |
| status | Enum | Account-status filter |

**Suggested APIs:**
- `GET /api/v1/admin/customers`
- `GET /api/v1/admin/customers/{customer_id}`
- `PATCH /api/v1/admin/customers/{customer_id}/status`

**Dependencies:** EPIC-01, EPIC-02, EPIC-17.

---

### US-ADM-003: Product Management

**User Story:**

As a catalog manager, I want product management functionality so that catalog operations can be performed.

**Definition of Ready (DoR):**
- Catalog-manager permissions are defined.
- Product operations are documented.
- Product status and variant rules are established.
- Product and category APIs are available or planned.
- Product image and pricing management rules are documented.

**Definition of Done (DoD):**
- Authorized catalog managers can view products.
- Permitted product operations are available.
- Product creation and updates follow EPIC-03 validation rules.
- Product status changes are permission-controlled.
- Unauthorized staff cannot modify catalog data.
- Administrative actions are audited.
- Tests cover product permissions and operations.

**Acceptance Criteria:**
1. Catalog manager can view product listings.
2. Catalog manager can retrieve product details.
3. Authorized catalog manager can create products.
4. Authorized catalog manager can update product information.
5. Authorized catalog manager can manage product status.
6. Product operations must follow EPIC-03 business rules.
7. Product SKU and variant restrictions must be enforced.
8. Product deletion must follow the approved soft-delete policy.
9. Unauthorized staff cannot perform catalog operations.
10. Administrative changes must be audited.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product identifier |
| product_name | String | Product name |
| category_id | UUID | Category reference |
| product_status | Enum | Product status |
| sku | String | Variant SKU, where relevant |
| selling_price | Decimal | Product/variant selling price |
| mrp | Decimal | Maximum retail price |
| created_by | UUID | Administrator who created the product |
| updated_by | UUID | Administrator who updated the product |
| updated_at | DateTime | Last update timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/products`
- `GET /api/v1/admin/products/{product_id}`
- `POST /api/v1/admin/products`
- `PATCH /api/v1/admin/products/{product_id}`
- `PATCH /api/v1/admin/products/{product_id}/status`

**Dependencies:** EPIC-01, EPIC-03, EPIC-04.

---

### US-ADM-004: Inventory Dashboard

**User Story:**

As an inventory manager, I want an inventory dashboard so that stock levels can be monitored.

**Definition of Ready (DoR):**
- Inventory metrics are defined.
- Available, reserved and total stock definitions are agreed.
- Low-stock threshold rules are documented.
- Inventory-manager permissions are established.
- Inventory reporting requirements are identified.

**Definition of Done (DoD):**
- Authorized inventory managers can access inventory metrics.
- Stock quantities use authoritative inventory records.
- Low-stock products are identified correctly.
- Inventory filters work correctly.
- Inventory dashboard data is validated against the inventory module.
- Tests cover stock calculations and permissions.

**Acceptance Criteria:**
1. Inventory manager can view inventory metrics.
2. Dashboard displays total stock.
3. Dashboard displays reserved stock.
4. Dashboard displays available stock.
5. Dashboard identifies low-stock variants.
6. Dashboard identifies out-of-stock variants.
7. Stock calculations follow EPIC-05 rules.
8. Inventory records can be filtered by product or variant.
9. Unauthorized staff cannot perform restricted inventory operations.
10. Dashboard must not calculate stock independently using inconsistent data.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product identifier |
| variant_id | UUID | Sellable variant identifier |
| sku | String | Variant SKU |
| total_stock | Integer | Total inventory quantity |
| reserved_stock | Integer | Reserved quantity |
| available_stock | Integer | Available quantity |
| low_stock_threshold | Integer | Configured threshold |
| is_low_stock | Boolean | Low-stock indicator |
| is_out_of_stock | Boolean | Out-of-stock indicator |
| updated_at | DateTime | Last inventory update |

**Suggested APIs:**
- `GET /api/v1/admin/inventory/dashboard`
- `GET /api/v1/admin/inventory/low-stock`
- `GET /api/v1/admin/inventory/out-of-stock`

**Dependencies:** EPIC-03, EPIC-05, EPIC-01.

---

### US-ADM-005: Order Dashboard

**User Story:**

As an order manager, I want an order dashboard so that order processing can be managed.

**Definition of Ready (DoR):**
- Order-manager permissions are established.
- Order statuses and transitions are documented.
- Search and filtering requirements are defined.
- Order-management operations are identified.
- Order and payment status separation is understood.

**Definition of Done (DoD):**
- Authorized order managers can access order listings.
- Orders can be searched and filtered.
- Permitted order operations are available.
- Invalid state transitions are rejected.
- Order status changes are audited.
- Tests cover order filtering, status transitions and authorization.

**Acceptance Criteria:**
1. Order manager can view orders.
2. Order manager can search by order number.
3. Orders can be filtered by order status.
4. Orders can be filtered by date range.
5. Authorized staff can retrieve order details.
6. Authorized staff can perform permitted order-status updates.
7. Order transitions must follow EPIC-08 rules.
8. Payment status must remain separate from order status.
9. Unauthorized staff cannot modify orders.
10. Administrative order actions must be audited.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Order identifier |
| order_number | String | Human-readable order number |
| customer_id | UUID | Customer identifier |
| order_status | Enum | Order status |
| payment_status | Enum | Payment status |
| total_amount | Decimal | Order total |
| created_at | DateTime | Order creation time |
| updated_at | DateTime | Last update timestamp |
| start_date | Date | Filter start date |
| end_date | Date | Filter end date |
| page | Integer | Pagination page |
| page_size | Integer | Records per page |

**Suggested APIs:**
- `GET /api/v1/admin/orders`
- `GET /api/v1/admin/orders/{order_id}`
- `PATCH /api/v1/admin/orders/{order_id}/status`

**Dependencies:** EPIC-01, EPIC-08, EPIC-09, EPIC-14.

---

### US-ADM-006: Payment Dashboard

**User Story:**

As an administrator, I want a payment dashboard so that transactions can be monitored.

**Definition of Ready (DoR):**
- Payment statuses are defined.
- Payment transaction references are identified.
- Successful, failed and pending payment definitions are documented.
- Refund reporting requirements are identified.
- Payment access permissions are established.

**Definition of Done (DoD):**
- Authorized administrators can access payment information.
- Payment records can be searched and filtered.
- Provider transaction references are displayed accurately.
- Payment and refund statuses are distinguished.
- Sensitive payment data is protected.
- Tests cover payment reporting and access control.

**Acceptance Criteria:**
1. Administrator can view payment transactions.
2. Payment records can be filtered by status.
3. Payment records can be filtered by date range.
4. Provider transaction references are displayed.
5. Payment status follows EPIC-09 records.
6. Successful, failed, pending and unknown payment states are distinguished.
7. Refund details are available separately.
8. Raw card details and CVV must never be exposed.
9. Unauthorized staff cannot access restricted payment information.
10. Payment information must not be modified directly through the dashboard outside approved workflows.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| payment_id | UUID | Payment identifier |
| order_id | UUID | Associated order |
| order_number | String | Order number |
| customer_id | UUID | Customer identifier |
| payment_reference | String | Internal payment reference |
| provider_transaction_id | String | Provider transaction reference |
| payment_provider | String | Provider name |
| payment_status | Enum | Payment status |
| payment_amount | Decimal | Payment amount |
| currency | String | Currency |
| refund_amount | Decimal | Associated refund amount |
| created_at | DateTime | Payment creation time |
| updated_at | DateTime | Last update timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/payments`
- `GET /api/v1/admin/payments/{payment_id}`
- `GET /api/v1/admin/refunds`

**Dependencies:** EPIC-01, EPIC-09, EPIC-14.

---

### US-ADM-007: Coupon Management

**User Story:**

As an administrator, I want coupon management so that campaigns can be maintained.

**Definition of Ready (DoR):**
- Coupon-manager permissions are defined.
- Coupon creation and update requirements are established.
- Discount types and calculation rules are documented.
- Usage restrictions and validity dates are defined.
- Coupon reporting requirements are identified.

**Definition of Done (DoD):**
- Authorized administrators can manage coupons.
- Coupon operations follow EPIC-10 validation rules.
- Usage restrictions are enforced.
- Unauthorized staff cannot modify coupons.
- Coupon changes are audited.
- Tests cover coupon management permissions and validation.

**Acceptance Criteria:**
1. Authorized administrator can view coupons.
2. Authorized administrator can create coupons.
3. Authorized administrator can update permitted coupon fields.
4. Authorized administrator can activate or deactivate coupons.
5. Coupon discount rules follow EPIC-10.
6. Usage limits and expiry rules are enforced.
7. Coupon redemption history can be viewed.
8. Unauthorized staff cannot perform coupon-management operations.
9. Administrative changes must be audited.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| coupon_id | UUID | Coupon identifier |
| coupon_code | String | Coupon code |
| discount_type | Enum | PERCENTAGE or FIXED |
| discount_value | Decimal | Discount configuration |
| minimum_order_value | Decimal | Minimum purchase value |
| maximum_discount_amount | Decimal | Optional discount cap |
| total_usage_limit | Integer | Global usage limit |
| per_customer_usage_limit | Integer | Customer usage limit |
| start_at | DateTime | Campaign start |
| expires_at | DateTime | Campaign expiry |
| is_active | Boolean | Activation status |
| created_by | UUID | Creating administrator |

**Suggested APIs:**
- `GET /api/v1/admin/coupons`
- `POST /api/v1/admin/coupons`
- `PATCH /api/v1/admin/coupons/{coupon_id}`
- `GET /api/v1/admin/coupons/{coupon_id}/usage`

**Dependencies:** EPIC-01, EPIC-10.

---

### US-ADM-008: Sales Reports

**User Story:**

As an administrator, I want sales reports so that I can understand sales performance.

**Definition of Ready (DoR):**
- Sales calculation definition is documented.
- Eligible order statuses are identified.
- Date range and grouping requirements are established.
- Discount, tax and shipping treatment is documented.
- Report filtering requirements are agreed.

**Definition of Done (DoD):**
- Authorized administrators can retrieve sales reports.
- Sales calculations follow the approved business definition.
- Date filters work correctly.
- Report aggregation is validated against order data.
- Tests cover date boundaries, status filters and calculation rules.

**Acceptance Criteria:**
1. Administrator can generate sales reports.
2. Reports support a date range.
3. Reports can be grouped by day, week or month where supported.
4. Sales calculations use eligible order records.
5. Cancelled orders are excluded according to the approved sales definition.
6. Discounts and other order adjustments are handled consistently.
7. Report totals match the underlying eligible order records.
8. Unauthorized staff cannot access restricted reports.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| start_date | Date | Report start |
| end_date | Date | Report end |
| grouping | Enum | DAY, WEEK, MONTH |
| total_orders | Integer | Eligible order count |
| gross_sales | Decimal | Sales before defined deductions |
| discounts | Decimal | Applied discounts |
| net_sales | Decimal | Sales after defined deductions |
| tax_amount | Decimal | Tax amount |
| shipping_amount | Decimal | Shipping amount |
| currency | String | Reporting currency |
| generated_at | DateTime | Report generation timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/reports/sales`
- `GET /api/v1/admin/reports/sales/summary`

**Dependencies:** EPIC-08, EPIC-09, EPIC-10, EPIC-13.

---

### US-ADM-009: Revenue Reports

**User Story:**

As an administrator, I want revenue reports so that I can monitor revenue and refunds.

**Definition of Ready (DoR):**
- Revenue definition is documented.
- Successful payment and refund criteria are defined.
- Revenue and sales are distinguished.
- Refund reporting rules are documented.
- Date range and grouping requirements are established.

**Definition of Done (DoD):**
- Authorized administrators can retrieve revenue reports.
- Revenue and refund values are reported separately.
- Calculations use verified payment and refund records.
- Payment failures and pending transactions are excluded from collected-payment totals.
- Tests validate revenue and refund calculations.

**Acceptance Criteria:**
1. Administrator can generate revenue reports.
2. Successful payment collections are calculated from verified payment records.
3. Failed and pending payments are not treated as successful collections.
4. Successful refunds are reported separately.
5. Pending and failed refunds are distinguished from completed refunds.
6. Revenue and refund figures are not combined into one ambiguous metric.
7. Reports support date filtering.
8. Report totals match the underlying financial records.
9. Unauthorized staff cannot access restricted financial reports.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| start_date | Date | Report start |
| end_date | Date | Report end |
| successful_payment_amount | Decimal | Verified successful payments |
| pending_payment_amount | Decimal | Pending payments |
| failed_payment_amount | Decimal | Failed payments |
| successful_refund_amount | Decimal | Completed refunds |
| pending_refund_amount | Decimal | Pending refunds |
| failed_refund_amount | Decimal | Failed refunds |
| net_collections | Decimal | Successful collections less successful refunds |
| currency | String | Reporting currency |
| generated_at | DateTime | Report generation timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/reports/revenue`
- `GET /api/v1/admin/reports/refunds`

**Dependencies:** EPIC-08, EPIC-09, EPIC-13, EPIC-14.

---

### US-ADM-010: Best-Selling Product Reports

**User Story:**

As an administrator, I want best-selling product reports so that I can identify popular products.

**Definition of Ready (DoR):**
- Best-selling calculation is defined.
- Eligible order statuses are documented.
- Cancelled and returned item handling is agreed.
- Product variant aggregation rules are established.
- Date filters and ranking limits are defined.

**Definition of Done (DoD):**
- Authorized administrators can retrieve best-selling product reports.
- Product ranking uses eligible order-item records.
- Quantity and sales amount metrics are calculated correctly.
- Date filters are supported.
- Tests validate rankings and excluded order records.

**Acceptance Criteria:**
1. Administrator can retrieve a best-selling products report.
2. Products are ranked using the approved ranking metric.
3. Report supports a date range.
4. Report displays product identity.
5. Report displays units sold.
6. Report can display sales amount.
7. Cancelled orders are excluded according to the approved calculation.
8. Returned quantities are handled according to the approved reporting policy.
9. Product variants are aggregated or reported separately according to the selected policy.
10. Unauthorized staff cannot access restricted reports.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| start_date | Date | Report start |
| end_date | Date | Report end |
| product_id | UUID | Product identifier |
| product_name | String | Product name snapshot or current display name |
| variant_id | UUID | Variant identifier, if separately ranked |
| sku | String | Product variant SKU |
| units_sold | Integer | Eligible units sold |
| returned_quantity | Integer | Returned quantity, if included |
| net_units_sold | Integer | Units sold less eligible returns |
| sales_amount | Decimal | Sales amount under defined calculation |
| rank | Integer | Product ranking |

**Suggested APIs:**
- `GET /api/v1/admin/reports/best-selling-products`

**Dependencies:** EPIC-03, EPIC-08, EPIC-14.

---

### US-ADM-011: Audit Logs

**User Story:**

As an administrator, I want audit logs so that administrative operations can be investigated.

**Definition of Ready (DoR):**
- Auditable actions are identified.
- Audit-log fields are defined.
- Actor identification is established.
- Sensitive-data exclusion rules are documented.
- Audit retention and access permissions are agreed.

**Definition of Done (DoD):**
- Sensitive administrative actions create audit records.
- Each record identifies the actor and action.
- Timestamps are stored consistently.
- Relevant entity references are preserved.
- Audit logs are protected against unauthorized modification.
- Authorized administrators can retrieve audit history.
- Tests cover audit generation and access restrictions.

**Acceptance Criteria:**
1. System records sensitive administrative operations.
2. Audit record identifies the actor.
3. Audit record identifies the action.
4. Audit record identifies the affected resource.
5. Audit record contains the action timestamp.
6. Previous and new values may be captured where appropriate and safe.
7. Passwords, access tokens, secrets and payment card data must not be recorded.
8. Audit records cannot be modified by ordinary administrators through standard business APIs.
9. Authorized administrators can search and filter audit records.
10. Audit history must be preserved according to the retention policy.
11. Failed administrative access attempts can be logged where required by the security policy.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| audit_log_id | UUID | Audit record identifier |
| actor_id | UUID | Administrator or staff identifier |
| actor_role | String | Actor's role |
| action | String | Action performed |
| resource_type | String | Affected resource type |
| resource_id | UUID | Affected resource identifier |
| previous_values | JSONB | Safe previous values, where applicable |
| new_values | JSONB | Safe new values, where applicable |
| ip_address | INET | Source IP, subject to privacy policy |
| user_agent | Text | Client information, where required |
| request_id | UUID | Request correlation identifier |
| created_at | DateTime | Action timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/audit-logs`
- `GET /api/v1/admin/audit-logs/{audit_log_id}`

**Dependencies:** EPIC-01, EPIC-02, EPIC-03, EPIC-05, EPIC-08, EPIC-09, EPIC-10.

---

### US-ADM-012: Staff Permissions

**User Story:**

As an administrator, I want staff permissions so that operational access is controlled.

**Definition of Ready (DoR):**
- Staff roles are identified.
- Role-permission matrix is documented.
- Administrator and staff privileges are distinguished.
- Permission assignment and revocation rules are defined.
- Default-deny access policy is established.
- Audit requirements are documented.

**Definition of Done (DoD):**
- Administrator can manage staff permissions.
- Staff roles map to approved permissions.
- Backend endpoints enforce permissions.
- Unauthorized operations are rejected.
- Permission changes are audited.
- Tests cover permitted and prohibited operations.

**Acceptance Criteria:**
1. Authorized administrators can assign staff roles.
2. Authorized administrators can update staff permissions.
3. Staff can access only permitted modules and operations.
4. Backend verifies permissions for every protected operation.
5. Hiding a button in Django must not be treated as authorization.
6. Staff cannot assign themselves administrator privileges.
7. Permission changes must take effect according to the agreed session/token policy.
8. Revoked permissions must not remain effective indefinitely.
9. Permission changes must generate audit records.
10. Unauthorized access attempts must return an appropriate response.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| staff_id | UUID | Staff identifier |
| role_id | UUID | Assigned role |
| role_name | String | Role name |
| permission_id | UUID | Permission identifier |
| permission_code | String | Permission code |
| module_name | String | Application module |
| action | String | Permitted action |
| is_active | Boolean | Role or permission activation |
| assigned_by | UUID | Administrator assigning permission |
| assigned_at | DateTime | Assignment timestamp |
| updated_at | DateTime | Last update timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/staff`
- `GET /api/v1/admin/roles`
- `POST /api/v1/admin/staff/{staff_id}/roles`
- `PATCH /api/v1/admin/staff/{staff_id}/roles`
- `GET /api/v1/admin/permissions`

**Dependencies:** EPIC-01, EPIC-16, EPIC-17.

## 4. Proposed Staff Role and Permission Matrix

This is a proposed starting matrix. It must be approved before permission implementation.

| Capability | Administrator | Catalog Manager | Inventory Manager | Order Manager | Customer Support |
|---|---|---|---|---|---|
| Business dashboard | Full | Limited | Limited | Limited | Limited |
| Customer management | Full | No | No | Read limited | Read / approved support actions |
| Product management | Full | Full | Read | Read | Read |
| Category management | Full | Full | Read | Read | Read |
| Inventory management | Full | Read | Full | Read | Read |
| Order management | Full | Read | Read | Full | Read / approved actions |
| Payment visibility | Full | No | No | Read limited | Read limited |
| Refund execution | Full | No | No | Approved workflow | No |
| Coupon management | Full | No | No | Read | Read |
| Sales reports | Full | No | Limited | Limited | No |
| Revenue reports | Full | No | No | Limited | No |
| Audit logs | Full | No | No | No | No |
| Staff permissions | Full | No | No | No | No |

**Permission design principles:**
- Default deny.
- Assign permissions to roles rather than hardcoding role names throughout business logic.
- Support module-level and action-level permissions.
- Enforce authorization in FastAPI.
- Django interface visibility is supplementary, not a security boundary.
- Record sensitive role and permission changes in audit logs.

## 5. Proposed Database Design

The following are proposed supporting tables. Existing customer, product, inventory, order, payment and coupon tables remain owned by their respective modules.

### Table: staff_users

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Associated authentication user |
| employee_code | VARCHAR(50) | Internal staff identifier |
| is_active | BOOLEAN | Staff activation status |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Update timestamp |

### Table: roles

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| role_name | VARCHAR(100) | Role name |
| role_code | VARCHAR(100) | Unique role code |
| description | TEXT | Role description |
| is_active | BOOLEAN | Role activation |
| created_at | TIMESTAMPTZ | Creation timestamp |

### Table: permissions

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| permission_code | VARCHAR(150) | Unique permission identifier |
| module_name | VARCHAR(100) | Application module |
| action | VARCHAR(50) | Action permitted |
| description | TEXT | Permission description |

### Table: staff_roles

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| staff_id | UUID | Staff reference |
| role_id | UUID | Role reference |
| assigned_by | UUID | Assigning administrator |
| assigned_at | TIMESTAMPTZ | Assignment timestamp |

### Table: role_permissions

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| role_id | UUID | Role reference |
| permission_id | UUID | Permission reference |
| created_at | TIMESTAMPTZ | Assignment timestamp |

### Table: admin_audit_logs

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| actor_id | UUID | Actor reference |
| actor_role | VARCHAR(100) | Actor role snapshot |
| action | VARCHAR(150) | Operation |
| resource_type | VARCHAR(100) | Resource type |
| resource_id | UUID | Resource reference |
| previous_values | JSONB | Safe previous values |
| new_values | JSONB | Safe new values |
| ip_address | INET | Source address |
| request_id | UUID | Request correlation |
| created_at | TIMESTAMPTZ | Audit timestamp |

**Recommended indexes and constraints:**
- Unique index on `roles.role_code`.
- Unique index on `permissions.permission_code`.
- Unique constraint on `(staff_id, role_id)`.
- Unique constraint on `(role_id, permission_id)`.
- Index on `admin_audit_logs.actor_id`.
- Index on `admin_audit_logs.resource_type, resource_id`.
- Index on `admin_audit_logs.created_at`.
- Restrict ordinary update and delete access to audit records.

## 6. Architecture and Integration

### Django Admin / Back-Office

Django provides:
- Staff-facing web interface.
- Dashboard screens and reporting views.
- Customer, catalog, inventory and order management screens.
- Permission-aware navigation and actions.
- API client integration with FastAPI.

### FastAPI

FastAPI owns:
- Dashboard aggregation endpoints.
- Customer and catalog administration APIs.
- Inventory and order management APIs.
- Payment and coupon reporting APIs.
- Sales, revenue and product performance reports.
- Audit-log APIs.
- Staff role and permission APIs.
- Business validation and authorization.

### Data flow

Django Admin UI → Django API client/service → FastAPI REST API → Authorization and validation → Service layer → Repository layer → SQLAlchemy → Psycopg 3 → PostgreSQL.

Django should not create a separate set of business rules or directly modify core business tables.

## 7. Cross-Epic Dependencies

| Related Epic | Dependency |
|---|---|
| EPIC-01 | Authentication, authorization and role management |
| EPIC-02 | Customer profile and account operations |
| EPIC-03 | Product catalog administration |
| EPIC-04 | Category management |
| EPIC-05 | Inventory metrics and stock operations |
| EPIC-08 | Order dashboard and order reporting |
| EPIC-09 | Payment monitoring and reconciliation data |
| EPIC-10 | Coupon management and usage data |
| EPIC-12 | Dashboard and reporting module |
| EPIC-13 | Pricing, tax and shipping calculations |
| EPIC-14 | Return and refund reporting |
| EPIC-15 | Operational notifications, if dashboard alerts are added |
| EPIC-16 | Application and database foundation |
| EPIC-17 | Testing and security validation |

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
- Pydantic request and response schemas are implemented where applicable.
- Business logic is placed in the FastAPI service layer.
- Data access is implemented using SQLAlchemy.
- PostgreSQL constraints and migrations are included where required.
- Authentication and authorization are enforced.
- Django interface integration is completed where applicable.
- Unit and integration tests pass.
- API documentation is updated.
- Error handling and logging are implemented.
- Code review is completed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 10. Review Status

**EPIC-12: Pending User Review**

All 12 stories, role permissions, fields, API endpoints and database structures are detailed proposals. Business definitions and permission policies must be reviewed before approval and implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.