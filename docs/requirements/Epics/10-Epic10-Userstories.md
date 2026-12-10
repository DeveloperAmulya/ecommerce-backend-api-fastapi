




































































































EPIC-10: Coupon and Discount Management
Document ID: EC-COUP-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Promotion Service.

Promotion Service owns coupons, promotions, eligibility and redemption records. It calculates/validates coupon eligibility using trusted inputs from Cart, Pricing and Order services through APIs; no cross-service database reads or foreign keys are permitted.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Support marketing promotions while enforcing financial and usage restrictions.

Primary Actors: Administrator, Customer, System.

Epic Description:
The Coupon and Discount Management module allows administrators to create and manage promotional campaigns. Customers can validate and apply eligible coupons during shopping and checkout. The system must enforce coupon validity, discount calculation rules, minimum order values, expiry dates, overall usage limits and customer-specific usage limits.

2. Business Rules
Rule ID	Business Rule
BR-COUP-001	Every coupon must have a unique coupon code.
BR-COUP-002	Coupon codes must be normalized consistently, preferably uppercase with whitespace removed.
BR-COUP-003	Only active coupons can be applied.
BR-COUP-004	Coupons must be within their configured validity period.
BR-COUP-005	A coupon must satisfy all eligibility conditions before it can be applied.
BR-COUP-006	Percentage discounts must follow configured percentage and maximum-discount rules.
BR-COUP-007	Fixed discounts cannot exceed the eligible discount amount.
BR-COUP-008	Minimum order value must be checked against the defined eligible cart amount.
BR-COUP-009	Total coupon redemptions cannot exceed the configured global usage limit.
BR-COUP-010	Customer-specific redemption limits must be enforced.
BR-COUP-011	Coupon redemption must be recorded against the customer and order.
BR-COUP-012	Concurrent redemption requests must not exceed coupon usage limits.
BR-COUP-013	The backend must calculate discounts; frontend-submitted discount amounts cannot be trusted.
BR-COUP-014	Coupon validation during checkout must be repeated using the latest cart and coupon information.
BR-COUP-015	Coupon changes must not silently alter the financial details of an already placed order.
3. Detailed User Stories
US-COUP-001: Create Coupons
User Story:
As an administrator, I want to create coupons so that promotional campaigns can be launched.

Definition of Ready (DoR):

Coupon creation permissions are defined.
Coupon code uniqueness rules are defined.
Supported discount types are identified.
Validity period and usage-limit rules are documented.
Required and optional coupon fields are agreed.
The API validation and error-response format is defined.
Definition of Done (DoD):

Authorized administrators can create coupons.
Required fields and business rules are validated.
Duplicate coupon codes are rejected.
Coupon records are persisted in PostgreSQL.
Unit and API tests cover valid and invalid requests.
API documentation is updated.
Acceptance Criteria:

Administrator can create a coupon with valid details.
Coupon code is mandatory.
Coupon code must be unique.
Discount type must be supported.
Discount value must be greater than zero.
Start and expiry dates must be valid.
Usage limits must be valid when configured.
Newly created coupons must have an explicit status.
Invalid requests must return appropriate validation errors.
Only authorized administrators can create coupons.
Required Fields:

Field	Type	Purpose
coupon_code	String	Unique promotional code
description	String	Coupon description
discount_type	Enum	PERCENTAGE or FIXED
discount_value	Decimal	Configured discount value
minimum_order_value	Decimal	Minimum eligible purchase amount
maximum_discount_amount	Decimal	Maximum discount cap, where applicable
start_at	DateTime	Coupon activation date/time
expires_at	DateTime	Coupon expiry date/time
total_usage_limit	Integer	Maximum total redemptions
per_customer_usage_limit	Integer	Maximum redemptions per customer
is_active	Boolean	Coupon activation status
created_by	UUID	Administrator who created the coupon
created_at	DateTime	Creation timestamp
updated_at	DateTime	Last update timestamp
Suggested API:

POST /api/v1/admin/coupons
Dependencies: EPIC-01, EPIC-13.

US-COUP-002: Update Coupons
User Story:
As an administrator, I want to update coupons so that campaign details can be maintained.

Definition of Ready (DoR):

Coupon update permissions are defined.
Editable and non-editable fields are identified.
Rules for updating active or already redeemed coupons are documented.
Coupon lifecycle and campaign restrictions are agreed.
Validation behavior for partial updates is defined.
Definition of Done (DoD):

Authorized administrators can update permitted coupon fields.
Invalid updates are rejected.
Coupon code uniqueness is maintained.
Existing redemption history is preserved.
Tests cover valid updates, invalid updates and restricted updates.
API documentation is updated.
Acceptance Criteria:

Administrator can retrieve a coupon before updating it.
Administrator can update allowed campaign details.
Invalid discount values are rejected.
Invalid date ranges are rejected.
Coupon code changes must preserve uniqueness.
Total usage limit cannot be reduced below existing successful redemptions.
Per-customer usage limit cannot be reduced below an existing customer's successful redemption count.
Updates must not modify historical order discount snapshots.
Only authorized administrators can update coupons.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
description	String	Updated description
discount_value	Decimal	Updated discount value
minimum_order_value	Decimal	Updated minimum amount
maximum_discount_amount	Decimal	Updated discount cap
start_at	DateTime	Updated start date/time
expires_at	DateTime	Updated expiry date/time
total_usage_limit	Integer	Updated total usage limit
per_customer_usage_limit	Integer	Updated customer usage limit
is_active	Boolean	Updated activation status
updated_by	UUID	Administrator making the change
updated_at	DateTime	Update timestamp
Suggested API:

PATCH /api/v1/admin/coupons/{coupon_id}
GET /api/v1/admin/coupons/{coupon_id}
Dependencies: US-COUP-001.

US-COUP-003: Validate Coupons
User Story:
As a customer, I want to validate a coupon so that I know whether I qualify for a discount.

Definition of Ready (DoR):

Coupon eligibility rules are documented.
Customer authentication requirements are defined.
Cart amount calculation is available.
Coupon validity and usage-limit rules are established.
Integration with the cart and pricing modules is defined.
Validation error messages are agreed.
Definition of Done (DoD):

Customers can validate coupon codes against their current cart.
The system checks coupon status and validity period.
Customer-specific eligibility is checked.
Minimum order value and usage restrictions are enforced.
The backend returns the calculated discount and validation result.
Tests cover eligible and ineligible scenarios.
Acceptance Criteria:

Customer can submit a coupon code for validation.
System checks whether the coupon exists.
Inactive coupons are rejected.
Coupons outside their validity period are rejected.
Minimum order value is enforced.
Global usage limits are checked.
Customer-specific usage limits are checked.
Discount eligibility is calculated by the backend.
Ineligible coupons return a meaningful reason.
Coupon validation alone must not count as a successful redemption.
Final checkout must revalidate the coupon.
Required Fields:

Field	Type	Purpose
coupon_code	String	Submitted coupon code
customer_id	UUID	Authenticated customer
cart_id	UUID	Current shopping cart
eligible_amount	Decimal	Amount eligible for discount
discount_type	Enum	Percentage or fixed
discount_value	Decimal	Configured discount value
calculated_discount	Decimal	Backend-calculated discount
is_valid	Boolean	Validation result
rejection_reason	String	Reason for rejection
validated_at	DateTime	Validation timestamp
Suggested API:

POST /api/v1/coupons/validate
Dependencies: EPIC-01, EPIC-06, EPIC-13.

US-COUP-004: Percentage Discounts
User Story:
As an administrator, I want percentage discounts so that percentage-based campaigns can run.

Definition of Ready (DoR):

Percentage discount calculation rules are defined.
Allowed percentage range is agreed.
Maximum discount cap behavior is documented.
Eligible amount calculation is defined.
Currency precision and rounding rules are agreed.
Definition of Done (DoD):

Administrator can configure percentage-based coupons.
Percentage values are validated.
Backend calculates the discount accurately.
Maximum discount restrictions are applied where configured.
Discount calculations are covered by unit tests.
Acceptance Criteria:

Administrator can configure a percentage discount.
Percentage value must be greater than zero.
Percentage must not exceed the configured maximum.
Discount is calculated using the eligible cart amount.
Maximum discount cap is applied when configured.
Discount cannot exceed the eligible amount.
Currency rounding follows the project's agreed rules.
Frontend-calculated discounts are never trusted.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
discount_type	Enum	PERCENTAGE
discount_value	Decimal	Percentage value
eligible_amount	Decimal	Eligible cart amount
maximum_discount_amount	Decimal	Optional discount cap
calculated_discount	Decimal	Calculated discount
currency	String	Currency code
applied_at	DateTime	Calculation/application timestamp
Suggested API:

POST /api/v1/coupons/validate
POST /api/v1/coupons/apply
Dependencies: US-COUP-001, US-COUP-003, EPIC-13.

US-COUP-005: Fixed Discounts
User Story:
As an administrator, I want fixed discounts so that fixed-amount campaigns can run.

Definition of Ready (DoR):

Fixed discount rules are defined.
Currency handling is agreed.
Eligible amount calculation is defined.
Rules for discount amounts exceeding eligible totals are documented.
Definition of Done (DoD):

Administrator can configure fixed discounts.
Fixed discount values are validated.
Backend calculates the applicable discount.
Discount cannot exceed the eligible amount.
Tests cover smaller, equal and larger discount amounts.
Acceptance Criteria:

Administrator can configure a fixed discount.
Fixed discount value must be greater than zero.
Discount must use the configured currency.
Discount cannot exceed the eligible amount.
Discount calculation must use backend values.
Final payable amount cannot become negative.
Currency rounding rules must be applied consistently.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
discount_type	Enum	FIXED
discount_value	Decimal	Fixed discount amount
eligible_amount	Decimal	Eligible cart amount
calculated_discount	Decimal	Applied discount
currency	String	Currency code
applied_at	DateTime	Calculation/application timestamp
Suggested API:

POST /api/v1/coupons/validate
POST /api/v1/coupons/apply
Dependencies: US-COUP-001, US-COUP-003, EPIC-13.

US-COUP-006: Minimum Order Values
User Story:
As an administrator, I want minimum order values so that coupons are used only on qualifying purchases.

Definition of Ready (DoR):

Minimum order value rules are documented.
The amount against which the minimum is evaluated is defined.
Tax and shipping inclusion/exclusion rules are agreed.
Coupon eligibility behavior is defined.
Definition of Done (DoD):

Administrator can configure minimum order values.
Minimum amount is validated.
Backend checks the qualifying amount before applying the coupon.
Ineligible customers receive a meaningful response.
Tests cover below, equal to and above the threshold.
Acceptance Criteria:

Administrator can configure a minimum order value.
Minimum value cannot be negative.
Coupon is rejected when the eligible cart amount is below the minimum.
Coupon is eligible when the amount satisfies the minimum.
The minimum-value calculation follows the agreed pricing rules.
Frontend-submitted cart totals cannot override backend calculations.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
minimum_order_value	Decimal	Required minimum amount
eligible_amount	Decimal	Backend-calculated eligible amount
subtotal_amount	Decimal	Cart subtotal
tax_amount	Decimal	Tax amount, if needed for calculation
shipping_amount	Decimal	Shipping amount, if needed for calculation
is_eligible	Boolean	Minimum-value eligibility result
Suggested API:

POST /api/v1/coupons/validate
Dependencies: US-COUP-003, EPIC-06, EPIC-13.

US-COUP-007: Coupon Expiry Dates
User Story:
As an administrator, I want coupon expiry dates so that campaigns operate for defined periods.

Definition of Ready (DoR):

Campaign start and expiry behavior is defined.
Timezone handling is agreed.
Date boundary rules are documented.
Behavior for coupons not yet active is defined.
Definition of Done (DoD):

Administrator can configure coupon validity dates.
Start and expiry values are validated.
Backend rejects coupons outside their validity window.
Date comparisons use a consistent timezone strategy.
Tests cover not-yet-active, active and expired coupons.
Acceptance Criteria:

Coupon can have a start date/time.
Coupon must have a valid expiry date/time according to the campaign policy.
Expiry must be later than the start date/time.
Coupon cannot be used before its start time.
Coupon cannot be used after its expiry time.
Boundary behavior at the exact expiry time must be consistent.
Backend must use server-side time, not client-submitted time.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
start_at	DateTime	Coupon start time
expires_at	DateTime	Coupon expiry time
current_time	DateTime	Server-side current time
is_active	Boolean	Coupon activation status
validity_status	Enum	NOT_STARTED, ACTIVE, EXPIRED
Suggested API:

POST /api/v1/admin/coupons
PATCH /api/v1/admin/coupons/{coupon_id}
POST /api/v1/coupons/validate
Dependencies: US-COUP-001, US-COUP-002, US-COUP-003.

US-COUP-008: Total Usage Limits
User Story:
As an administrator, I want total usage limits so that campaign exposure is controlled.

Definition of Ready (DoR):

Global usage limit rules are defined.
Successful redemption criteria are established.
Reservation and redemption timing are agreed.
Concurrency control strategy is selected.
Failed, cancelled and refunded order behavior is documented.
Definition of Done (DoD):

Administrator can configure a global usage limit.
System tracks successful redemptions.
Concurrent requests cannot exceed the configured limit.
Database transactions protect usage-limit updates.
Duplicate processing does not create duplicate redemptions.
Tests include concurrent redemption attempts.
Acceptance Criteria:

Administrator can configure a total usage limit.
Usage limit must be a positive integer when configured.
System tracks the number of successful redemptions.
Coupon is rejected after the global usage limit is reached.
Concurrent requests must not exceed the limit.
Redemption count must not increase merely because validation succeeded.
Duplicate order/payment processing must not create duplicate redemption records.
Cancellation and refund effects on usage counts must follow an explicitly approved policy.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
total_usage_limit	Integer	Maximum global redemptions
total_usage_count	Integer	Current successful redemption count
remaining_usage_count	Integer	Remaining available redemptions
redemption_id	UUID	Redemption record identifier
order_id	UUID	Associated order
redeemed_at	DateTime	Redemption timestamp
Suggested API:

PATCH /api/v1/admin/coupons/{coupon_id}
POST /api/v1/coupons/apply
GET /api/v1/admin/coupons/{coupon_id}/usage
Dependencies: US-COUP-001, US-COUP-003, EPIC-08, EPIC-09.

US-COUP-009: Per-Customer Usage Limits
User Story:
As an administrator, I want per-customer usage limits so that customers cannot overuse promotions.

Definition of Ready (DoR):

Customer-specific usage limits are defined.
Customer identity and authentication are established.
Successful redemption criteria are documented.
Concurrent requests from the same customer are considered.
Cancellation/refund effects on usage counts are agreed.
Definition of Done (DoD):

Administrator can configure a per-customer usage limit.
System tracks redemptions by customer.
Customer cannot exceed the configured limit.
Concurrent redemption requests are handled safely.
Tests cover multiple customers and repeated customer attempts.
Acceptance Criteria:

Administrator can configure a per-customer usage limit.
Usage limit must be a positive integer when configured.
System identifies the authenticated customer.
Customer cannot exceed their permitted successful redemptions.
Different customers are evaluated independently.
Concurrent requests from the same customer cannot bypass the limit.
Validation attempts do not count as redemptions.
Duplicate payment/webhook processing must not create additional redemption records.
Cancellation and refund behavior follows the approved redemption policy.
Required Fields:

Field	Type	Purpose
coupon_id	UUID	Coupon identifier
customer_id	UUID	Customer identifier
per_customer_usage_limit	Integer	Maximum redemptions per customer
customer_usage_count	Integer	Customer's successful redemption count
redemption_id	UUID	Redemption record identifier
order_id	UUID	Associated order
redeemed_at	DateTime	Redemption timestamp
Suggested API:

POST /api/v1/coupons/validate
POST /api/v1/coupons/apply
GET /api/v1/admin/coupons/{coupon_id}/usage
Dependencies: US-COUP-003, US-COUP-008, EPIC-01, EPIC-08, EPIC-09.

US-COUP-010: Coupon Usage History
User Story:
As an administrator, I want coupon usage history so that campaign performance can be reviewed.

Definition of Ready (DoR):

Coupon redemption event definition is established.
Required historical fields are identified.
Order and customer relationships are defined.
Refund and cancellation history requirements are documented.
Admin reporting permissions are defined.
Definition of Done (DoD):

Successful coupon redemptions are recorded.
Redemption records are linked to coupons, customers and orders.
Historical discount values are preserved.
Authorized administrators can retrieve redemption history.
Filtering and pagination are supported.
Tests cover history creation, retrieval and access control.
Acceptance Criteria:

Every successful coupon redemption creates a history record.
Redemption history identifies the coupon.
Redemption history identifies the customer.
Redemption history identifies the associated order.
Applied discount amount is preserved.
Redemption timestamp is recorded.
Failed validation attempts are not recorded as successful redemptions.
Admin can filter history by coupon, customer and date range.
Admin can view usage totals and redemption details.
Historical records must remain available even if a coupon is deactivated or expired.
Required Fields:

Field	Type	Purpose
redemption_id	UUID	Unique redemption identifier
coupon_id	UUID	Redeemed coupon
customer_id	UUID	Customer who used coupon
order_id	UUID	Associated order
coupon_code_snapshot	String	Coupon code at redemption
discount_type_snapshot	Enum	Discount type at redemption
discount_value_snapshot	Decimal	Configured discount value at redemption
discount_amount	Decimal	Actual discount applied
eligible_amount	Decimal	Amount used for discount calculation
redemption_status	Enum	Redemption lifecycle status
redeemed_at	DateTime	Redemption timestamp
created_at	DateTime	Record creation timestamp
Suggested API:

GET /api/v1/admin/coupons/{coupon_id}/usage
GET /api/v1/admin/coupon-redemptions
GET /api/v1/admin/coupon-redemptions/{redemption_id}
Dependencies: US-COUP-003, US-COUP-008, US-COUP-009, EPIC-08, EPIC-09.

4. Proposed Database Design
Table: coupons
Column	Suggested Type	Constraints / Purpose
id	UUID	Primary key
coupon_code	VARCHAR(100)	Unique, normalized
description	TEXT	Optional description
discount_type	VARCHAR(20)	PERCENTAGE / FIXED
discount_value	NUMERIC(12,2)	Positive value
minimum_order_value	NUMERIC(12,2)	Non-negative
maximum_discount_amount	NUMERIC(12,2)	Optional cap
start_at	TIMESTAMPTZ	Campaign start
expires_at	TIMESTAMPTZ	Campaign expiry
total_usage_limit	INTEGER	Nullable for unlimited
per_customer_usage_limit	INTEGER	Nullable for unlimited
is_active	BOOLEAN	Activation status
created_by	UUID	Administrator reference
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Update timestamp
Table: coupon_redemptions
Column	Suggested Type	Constraints / Purpose
id	UUID	Primary key
coupon_id	UUID	Foreign key to coupons
customer_id	UUID	Customer reference
order_id	UUID	Associated order
coupon_code_snapshot	VARCHAR(100)	Historical coupon code
discount_type_snapshot	VARCHAR(20)	Historical discount type
discount_value_snapshot	NUMERIC(12,2)	Historical configured value
eligible_amount	NUMERIC(12,2)	Eligible amount
discount_amount	NUMERIC(12,2)	Actual discount
redemption_status	VARCHAR(30)	Redemption status
redeemed_at	TIMESTAMPTZ	Redemption timestamp
created_at	TIMESTAMPTZ	Creation timestamp
Recommended constraints and indexes:

Unique index on normalized coupon_code.
Index on coupon_id.
Index on customer_id.
Index on order_id.
Index on redeemed_at.
Unique constraint on the appropriate order/coupon redemption combination to prevent duplicate redemption for the same order.
Check constraints for positive discount values and valid usage limits.
Transaction-safe usage-limit enforcement.
The exact database constraints must be finalized alongside the order/payment lifecycle and redemption policy.

5. Coupon Redemption Lifecycle
Proposed high-level flow:

Customer adds products to cart.
Customer submits a coupon code.
Backend retrieves the coupon.
Backend validates coupon status and validity dates.
Backend calculates the eligible cart amount.
Backend checks minimum order value.
Backend checks global usage limits.
Backend checks customer-specific usage limits.
Backend calculates the discount.
Checkout revalidates the coupon.
Order/payment workflow determines when redemption becomes committed.
Successful redemption is recorded against the order.
Usage history becomes available to administrators.
Important: Coupon validation and successful redemption are separate operations. The system must not consume a usage limit just because a customer checks whether a coupon is valid.

6. Cross-Epic Dependencies
Related Epic	Dependency
EPIC-01	Authenticated customers and administrator permissions
EPIC-06	Cart contents and cart subtotal
EPIC-08	Order creation and order snapshots
EPIC-09	Verified payment outcome and payment retry handling
EPIC-12	Coupon usage and campaign reporting
EPIC-13	Tax, shipping and eligible amount calculation
EPIC-14	Return and refund effects on coupon redemption
7. Common Definition of Ready
Before any story enters development:

Business objective and user story are understood.
Acceptance criteria are reviewed and approved.
Required fields and data types are agreed.
Business rules and edge cases are documented.
Dependencies are identified.
API request and response behavior is defined.
Database impact is understood.
Security and authorization requirements are clear.
Relevant test scenarios can be identified.
8. Common Definition of Done
A story is complete only when:

Implementation follows the approved microservices architecture and service ownership boundaries.
Pydantic request and response schemas are implemented.
Business logic is placed in the service layer.
Data access is implemented using SQLAlchemy.
PostgreSQL constraints and migrations are included where required.
Authentication and authorization are enforced.
Unit and integration tests pass.
API documentation is updated.
Error handling and logging are implemented.
Code review is completed.
No critical or high-severity defects remain.
Git changes are committed and pushed.
Acceptance criteria are demonstrated.
9. Review Status
EPIC-10: Approved User Story Baseline – Microservices Aligned

The 10 user stories are part of the approved baseline. Suggested fields, APIs and database details are implementation guidance; unresolved coupon redemption and cancellation/refund policies must be confirmed before implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.




