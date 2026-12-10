





















































































EPIC-13: Pricing, Tax and Shipping
Document ID: EC-PRICE-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Pricing Service.

Pricing Service owns product/variant prices, price history, tax configuration, GST calculations and shipping-charge configuration. Catalog Service owns product/variant metadata only. Cart, Order and Payment services obtain authoritative amounts from Pricing Service APIs; use Decimal-safe calculations and preserve order snapshots.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Calculate correct checkout amounts and delivery charges.

Primary Actors: Customer, System, Administrator.

Epic Description:

The Pricing, Tax and Shipping module is responsible for calculating product line amounts, applying eligible discounts, calculating GST, determining shipping charges and producing the final payable amount.

The system must use accurate decimal-based financial calculations and preserve pricing snapshots for historical orders.

The backend is the authoritative source for all checkout calculations. Frontend-submitted prices, discounts, taxes and totals must never be trusted.

Existing Project Decisions
Area	Selected Policy
Currency	INR
GST calculation	Exclusive GST
Shipping model	Configurable flat shipping charge
Free shipping	Configurable threshold
Financial calculations	Decimal-safe arithmetic
Pricing authority	Backend
Historical order pricing	Snapshot preservation
2. Business Rules
Rule ID	Business Rule
BR-PRICE-001	All financial calculations must be performed by the backend.
BR-PRICE-002	Product and variant prices must be retrieved from Pricing Service's current authoritative pricing records; Catalog Service supplies product and variant metadata.
BR-PRICE-003	Product line amount is calculated using quantity multiplied by unit price.
BR-PRICE-004	Product-level and coupon discounts must follow the approved calculation sequence.
BR-PRICE-005	Discounts cannot exceed their eligible amount.
BR-PRICE-006	GST is calculated using the configured tax classification and rate.
BR-PRICE-007	GST is exclusive and is added to the applicable taxable amount.
BR-PRICE-008	Shipping charges must follow the active shipping configuration.
BR-PRICE-009	Free shipping is granted only when the configured threshold conditions are satisfied.
BR-PRICE-010	Final payable amount must be calculated using current validated prices, discounts, taxes and shipping.
BR-PRICE-011	Final payable amount cannot be negative.
BR-PRICE-012	Financial calculations must use decimal arithmetic, not binary floating-point arithmetic.
BR-PRICE-013	Currency rounding must follow the approved rounding policy.
BR-PRICE-014	Order pricing snapshots must preserve the financial values used when the order was placed.
BR-PRICE-015	Later catalog, tax or shipping configuration changes must not modify historical order amounts.
BR-PRICE-016	Checkout must recalculate pricing if relevant cart or configuration data changes before order placement.
BR-PRICE-017	Tax and shipping calculations must be consistent across cart, checkout, order and payment workflows.
BR-PRICE-018	The system must prevent unauthorized modification of tax and shipping configurations.
3. Detailed User Stories
US-PRICE-001: Configure Product Tax Rates
User Story:

As an administrator, I want to configure product tax rates so that tax can be calculated according to product classification.

Definition of Ready (DoR):

Product tax classification requirements are defined.
GST rate configuration rules are documented.
Tax configuration ownership and permissions are established.
Tax applicability rules are identified.
Effective dates and configuration update behavior are documented.
Tax calculation integration with product variants is defined.
Definition of Done (DoD):

Authorized administrators can create tax configurations.
Tax configurations are validated.
Product classifications can be associated with applicable tax configurations.
Tax configuration changes are persisted in PostgreSQL.
Effective dates are respected.
Historical order tax snapshots remain unchanged.
Unit and API tests cover valid and invalid tax configurations.
API documentation is updated.
Acceptance Criteria:

Administrator can create a tax configuration.
Administrator can configure a tax rate for a product tax classification.
Tax rate must be within the approved range.
Tax classification must be valid.
Effective start and end dates must be validated.
Overlapping configurations for the same applicable classification must be handled according to the approved policy.
Only authorized administrators can manage tax configurations.
Products or variants must resolve to the correct applicable tax configuration.
Historical order tax values must not change when tax configuration is updated.
Invalid tax configurations must return meaningful validation errors.
Required Fields:

Field	Type	Purpose
tax_config_id	UUID	Tax configuration identifier
tax_name	String	Tax configuration name
tax_code	String	Tax configuration code
tax_classification	String	Product tax classification
gst_rate	Decimal	Configured GST rate
effective_from	DateTime	Configuration start
effective_until	DateTime	Optional configuration end
is_active	Boolean	Configuration status
created_by	UUID	Administrator who created it
updated_by	UUID	Administrator who updated it
created_at	DateTime	Creation timestamp
updated_at	DateTime	Update timestamp
Suggested APIs:

POST /api/v1/admin/tax-configurations
GET /api/v1/admin/tax-configurations
PATCH /api/v1/admin/tax-configurations/{tax_config_id}
GET /api/v1/admin/tax-configurations/{tax_config_id}
Dependencies: EPIC-01, EPIC-03.

US-PRICE-002: Calculate Product Line Amounts
User Story:

As the system, I want to calculate product line amounts so that item totals are accurate.

Definition of Ready (DoR):

Product and variant pricing structures are available.
Cart quantity validation is defined.
Pricing Service is the authoritative source for current unit prices.
Line amount calculation rules are documented.
Currency precision requirements are agreed.
Definition of Done (DoD):

Backend calculates product line amounts.
Quantity and unit price are validated.
Calculations use decimal arithmetic.
Invalid quantities and prices are rejected.
Line amount calculations are covered by unit tests.
Calculated values are available to the cart and checkout workflows.
Acceptance Criteria:

System retrieves the current selling price for the selected product variant.
Quantity must be a positive integer.
Unit price must be valid and non-negative.
Line amount is calculated as quantity multiplied by unit price.
Backend must not trust frontend-submitted line totals.
Invalid or unavailable product variants must be rejected.
Calculations must use decimal arithmetic.
Currency precision must follow the approved policy.
Product line calculations must be consistent between cart and checkout.
Required Fields:

Field	Type	Purpose
cart_id	UUID	Shopping cart identifier
cart_item_id	UUID	Cart item identifier
product_id	UUID	Product identifier
variant_id	UUID	Sellable variant identifier
sku	String	Variant SKU
quantity	Integer	Selected quantity
unit_price	Decimal	Current selling price
line_subtotal	Decimal	Quantity multiplied by unit price
currency	String	Currency code
calculated_at	DateTime	Calculation timestamp
Suggested APIs:

GET /api/v1/cart
POST /api/v1/checkout/preview
Dependencies: EPIC-03, EPIC-06.

US-PRICE-003: Calculate Eligible Discounts
User Story:

As the system, I want to calculate eligible discounts so that promotional amounts are correct.

Definition of Ready (DoR):

Discount types are defined.
Product-level discount rules are documented.
Coupon discount rules are available from EPIC-10.
Discount calculation sequence is agreed.
Discount eligibility and maximum discount restrictions are documented.
Rounding rules are defined.
Definition of Done (DoD):

Backend calculates eligible discounts.
Product and coupon discount eligibility is validated.
Discounts follow the approved calculation sequence.
Discount amounts cannot exceed eligible amounts.
Discount calculations are covered by unit and integration tests.
Calculated discount details are available to checkout.
Acceptance Criteria:

System identifies eligible discounts.
Product-level discounts are calculated according to configured pricing rules.
Coupon discounts are validated using EPIC-10.
Discount calculation follows the approved sequence.
Discount cannot exceed the eligible amount.
Invalid or expired coupons are not included.
Discounts must not create a negative taxable or payable amount.
Backend must calculate discount amounts independently of frontend values.
Discount details must be available for order pricing snapshots.
The system must prevent duplicate discount application.
Required Fields:

Field	Type	Purpose
cart_id	UUID	Cart identifier
coupon_id	UUID	Applied coupon identifier
discount_type	Enum	PERCENTAGE or FIXED
discount_value	Decimal	Configured discount value
eligible_amount	Decimal	Amount eligible for discount
product_discount_amount	Decimal	Product-level discount
coupon_discount_amount	Decimal	Coupon discount
total_discount_amount	Decimal	Combined discount amount
currency	String	Currency
calculated_at	DateTime	Calculation timestamp
Suggested APIs:

POST /api/v1/coupons/validate
POST /api/v1/checkout/preview
Dependencies: EPIC-03, EPIC-06, EPIC-10.

US-PRICE-004: Calculate GST
User Story:

As the system, I want to calculate GST so that tax is included correctly in the final payable amount.

Definition of Ready (DoR):

GST-exclusive pricing policy is confirmed.
Product tax classifications are defined.
Tax rate configuration is available.
Taxable amount calculation rules are documented.
Tax rounding rules are agreed.
Shipping tax treatment is documented.
Any required customer/delivery-location information for tax determination is identified.
Definition of Done (DoD):

Backend calculates GST using the applicable tax configuration.
Taxable amount is calculated correctly.
Tax calculations use decimal arithmetic.
Configured rounding rules are applied.
Tax breakdown is available for checkout and order records.
Tests cover multiple tax rates and calculation boundaries.
Acceptance Criteria:

System retrieves the applicable tax configuration for each product or variant.
GST is calculated using the applicable taxable amount.
GST-exclusive pricing means tax is added to the taxable amount.
Different product classifications can use different configured tax rates.
Tax calculations must follow the approved discount allocation rules.
Tax rounding must follow the approved currency policy.
Tax amounts must be calculated by the backend.
Frontend-submitted tax values must not be trusted.
GST breakdown must be available for each applicable order line.
Historical tax calculations must remain unchanged after tax configuration updates.
Required Fields:

Field	Type	Purpose
product_id	UUID	Product identifier
variant_id	UUID	Product variant identifier
tax_config_id	UUID	Applicable tax configuration
tax_classification	String	Product tax classification
taxable_amount	Decimal	Amount on which GST is calculated
gst_rate	Decimal	Applicable tax rate
cgst_amount	Decimal	Central GST component, where applicable
sgst_amount	Decimal	State GST component, where applicable
igst_amount	Decimal	Integrated GST component, where applicable
total_tax_amount	Decimal	Total applicable tax
currency	String	Currency
calculated_at	DateTime	Calculation timestamp
Suggested APIs:

POST /api/v1/checkout/preview
GET /api/v1/admin/tax-configurations
Dependencies: US-PRICE-001, US-PRICE-002, US-PRICE-003, EPIC-06, EPIC-08.

US-PRICE-005: Configure Shipping Charges
User Story:

As an administrator, I want to configure shipping charges so that delivery fees can be managed.

Definition of Ready (DoR):

Shipping charge model is defined.
Flat shipping charge configuration is established.
Currency and charge validation rules are documented.
Shipping configuration permissions are defined.
Shipping eligibility and serviceability dependencies are identified.
Definition of Done (DoD):

Authorized administrators can configure shipping charges.
Shipping charge values are validated.
Active shipping configuration is retrieved during checkout.
Configuration updates do not change historical orders.
Tests cover valid and invalid shipping configurations.
Acceptance Criteria:

Administrator can configure a flat shipping charge.
Shipping charge cannot be negative.
Shipping charge must use the project currency.
Only authorized administrators can update shipping configurations.
Checkout uses the active shipping configuration.
Configuration changes apply to new calculations according to their effective dates.
Previously placed orders retain their original shipping charge.
Invalid shipping configurations are rejected.
Required Fields:

Field	Type	Purpose
shipping_config_id	UUID	Configuration identifier
shipping_name	String	Configuration name
shipping_type	Enum	FLAT_RATE
flat_shipping_charge	Decimal	Configured flat charge
currency	String	Currency code
effective_from	DateTime	Configuration start
effective_until	DateTime	Optional end
is_active	Boolean	Configuration status
created_by	UUID	Creating administrator
updated_by	UUID	Updating administrator
created_at	DateTime	Creation timestamp
updated_at	DateTime	Update timestamp
Suggested APIs:

POST /api/v1/admin/shipping-configurations
GET /api/v1/admin/shipping-configurations
PATCH /api/v1/admin/shipping-configurations/{shipping_config_id}
Dependencies: EPIC-01, EPIC-02, EPIC-08.

US-PRICE-006: Free-Shipping Thresholds
User Story:

As the system, I want to support free-shipping thresholds so that eligible orders receive free delivery.

Definition of Ready (DoR):

Free-shipping threshold rules are defined.
Eligible order amount is identified.
Discount and tax treatment for threshold calculation is documented.
Interaction with coupons is defined.
Shipping configuration integration is established.
Definition of Done (DoD):

System supports configurable free-shipping thresholds.
Threshold values are validated.
Checkout checks threshold eligibility.
Eligible orders receive free shipping.
Ineligible orders receive configured shipping charges.
Tests cover below, equal to and above threshold scenarios.
Acceptance Criteria:

Administrator can configure a free-shipping threshold.
Threshold must be a valid non-negative amount.
System calculates the eligible amount using the approved pricing sequence.
Orders below the threshold are charged the configured shipping fee.
Orders meeting the threshold receive free shipping.
Threshold comparison must follow the approved boundary rule.
Backend must calculate threshold eligibility.
Frontend cannot force free shipping by submitting an arbitrary total.
Historical shipping amounts must not change after threshold configuration updates.
Required Fields:

Field	Type	Purpose
shipping_config_id	UUID	Shipping configuration
free_shipping_enabled	Boolean	Free shipping activation
free_shipping_threshold	Decimal	Minimum eligible amount
eligible_amount	Decimal	Backend-calculated threshold amount
flat_shipping_charge	Decimal	Configured charge
shipping_discount_amount	Decimal	Shipping discount
final_shipping_charge	Decimal	Final shipping charge
is_free_shipping	Boolean	Threshold result
calculated_at	DateTime	Calculation timestamp
Suggested APIs:

PATCH /api/v1/admin/shipping-configurations/{shipping_config_id}
POST /api/v1/checkout/preview
Dependencies: US-PRICE-005, US-PRICE-007, EPIC-06, EPIC-10.

US-PRICE-007: Calculate Final Payable Amount
User Story:

As the system, I want to calculate final payable amount so that the customer is charged the correct amount.

Definition of Ready (DoR):

Product line calculations are defined.
Discount calculation sequence is approved.
GST calculation rules are established.
Shipping charge rules are defined.
Free-shipping eligibility rules are documented.
Currency rounding rules are approved.
Checkout validation and payment integration are understood.
Definition of Done (DoD):

Backend calculates the complete checkout amount.
All financial components are included correctly.
Invalid cart or coupon data is rejected.
Final payable amount is consistent with order and payment records.
Tests cover different pricing combinations.
Calculation breakdown is returned to the customer.
Acceptance Criteria:

System retrieves current product prices.
System calculates product line amounts.
System calculates eligible discounts.
System calculates the taxable amount.
System calculates GST.
System calculates shipping charges.
System checks free-shipping eligibility.
System calculates final payable amount using the approved sequence.
Final payable amount cannot be negative.
Backend must not trust frontend-submitted totals.
Customer receives a detailed pricing breakdown.
Checkout must revalidate the calculation before order creation.
Payment amount must match the final payable amount associated with the order.
A price or configuration change before order placement must be handled according to the approved customer-confirmation policy.
Required Fields:

Field	Type	Purpose
cart_id	UUID	Cart identifier
subtotal_amount	Decimal	Product line subtotal
product_discount_amount	Decimal	Product-level discount
coupon_discount_amount	Decimal	Coupon discount
total_discount_amount	Decimal	Total discount
taxable_amount	Decimal	Taxable value
cgst_amount	Decimal	CGST
sgst_amount	Decimal	SGST
igst_amount	Decimal	IGST
total_tax_amount	Decimal	Total GST
shipping_amount	Decimal	Shipping charge before shipping discount
shipping_discount_amount	Decimal	Shipping discount
final_shipping_amount	Decimal	Final shipping charge
final_payable_amount	Decimal	Final amount payable
currency	String	INR
calculated_at	DateTime	Calculation timestamp
Suggested APIs:

POST /api/v1/checkout/preview
POST /api/v1/orders
Dependencies: US-PRICE-001 through US-PRICE-006, EPIC-06, EPIC-08, EPIC-09, EPIC-10.

US-PRICE-008: Order Pricing Snapshots
User Story:

As the system, I want order pricing snapshots so that historical financial amounts remain unchanged.

Definition of Ready (DoR):

Order and order-item structures are defined.
Snapshot fields are identified.
Product, discount, tax and shipping values are mapped.
Historical data preservation rules are documented.
Order and payment integration requirements are established.
Definition of Done (DoD):

Order creation stores the pricing snapshot.
Product and variant pricing values are preserved.
Discount and tax breakdowns are stored.
Shipping charges are preserved.
Historical values remain unchanged after catalog or configuration updates.
Tests validate snapshot persistence and historical consistency.
Acceptance Criteria:

System stores product name and SKU snapshots for order items.
System stores unit price and quantity.
System stores product line amounts.
System stores applied discount amounts.
System stores applicable tax rates and tax amounts.
System stores shipping charge and shipping discount.
System stores final payable amount and currency.
Later product price updates must not alter previous order amounts.
Later tax-rate updates must not alter previous order tax amounts.
Later shipping configuration updates must not alter previous order shipping amounts.
Historical snapshots must remain accessible through order details.
Snapshot creation must be consistent with the order-creation transaction.
Required Fields:

Field	Type	Purpose
order_id	UUID	Order identifier
order_item_id	UUID	Order item identifier
product_id	UUID	Original product reference
variant_id	UUID	Original variant reference
product_name_snapshot	String	Historical product name
sku_snapshot	String	Historical SKU
quantity	Integer	Ordered quantity
unit_price_snapshot	Decimal	Historical unit price
line_subtotal_snapshot	Decimal	Historical line amount
discount_amount_snapshot	Decimal	Historical discount
taxable_amount_snapshot	Decimal	Historical taxable amount
tax_rate_snapshot	Decimal	Historical tax rate
tax_amount_snapshot	Decimal	Historical tax amount
shipping_amount_snapshot	Decimal	Historical shipping charge
final_payable_amount_snapshot	Decimal	Historical payable amount
currency	String	Order currency
created_at	DateTime	Snapshot creation timestamp
Suggested APIs:

POST /api/v1/orders
GET /api/v1/orders/{order_id}
GET /api/v1/admin/orders/{order_id}
Dependencies: US-PRICE-001 through US-PRICE-007, EPIC-08.

US-PRICE-009: Decimal-Safe Financial Calculations
User Story:

As the system, I want decimal-safe financial calculations so that rounding errors are avoided.

Definition of Ready (DoR):

Financial data types are agreed.
Currency precision is defined.
Rounding policy is documented.
Decimal calculation conventions are established.
Database numeric precision and scale are selected.
API serialization requirements are documented.
Definition of Done (DoD):

Financial calculations use Python Decimal.
PostgreSQL financial columns use NUMERIC.
Binary floating-point calculations are avoided for money.
Rounding follows the approved policy.
API responses serialize financial amounts consistently.
Unit tests cover precision and rounding edge cases.
Acceptance Criteria:

Financial values are represented using decimal arithmetic.
Python financial calculations use Decimal.
PostgreSQL financial columns use suitable NUMERIC(precision, scale) types.
Binary floating-point values must not be used for monetary calculations.
Rounding follows the approved rounding mode.
Currency precision is respected.
Repeated calculations must produce consistent results.
Tax, discount, shipping and payable amounts must use the same financial conventions.
API request and response schemas must preserve monetary precision.
Tests must cover fractional amounts and rounding boundaries.
Invalid monetary values must be rejected.
Required Fields / Technical Configuration:

Field	Type	Purpose
amount	Decimal	Monetary value
unit_price	Decimal	Unit price
discount_amount	Decimal	Discount
taxable_amount	Decimal	Taxable value
tax_amount	Decimal	Tax
shipping_amount	Decimal	Shipping
final_payable_amount	Decimal	Final payable
currency	String	Currency code
numeric_precision	Integer	Database precision
numeric_scale	Integer	Database scale
rounding_mode	String	Approved rounding strategy
Suggested Implementation Standards:

Python: decimal.Decimal
PostgreSQL: NUMERIC
Pydantic: Decimal-based request and response fields
SQLAlchemy: Numeric columns
JSON: serialize monetary values consistently, preferably as decimal strings to avoid client-side floating-point ambiguity.
Dependencies: US-PRICE-002 through US-PRICE-008, EPIC-16, EPIC-17.

4. Proposed Database Design
The following are proposed supporting tables. Existing products, variants, carts and orders remain owned by their respective modules.

Table: tax_configurations
Column	Suggested Type	Purpose
id	UUID	Primary key
tax_name	VARCHAR(100)	Tax configuration name
tax_code	VARCHAR(50)	Tax code
tax_classification	VARCHAR(100)	Applicable product classification
gst_rate	NUMERIC(7,4)	GST rate
effective_from	TIMESTAMPTZ	Start date
effective_until	TIMESTAMPTZ	Optional end date
is_active	BOOLEAN	Activation status
created_by	UUID	Administrator reference
updated_by	UUID	Administrator reference
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Update timestamp
Table: shipping_configurations
Column	Suggested Type	Purpose
id	UUID	Primary key
shipping_name	VARCHAR(100)	Configuration name
shipping_type	VARCHAR(30)	FLAT_RATE
flat_shipping_charge	NUMERIC(12,2)	Flat delivery charge
free_shipping_enabled	BOOLEAN	Free shipping enabled
free_shipping_threshold	NUMERIC(12,2)	Eligibility threshold
currency	VARCHAR(3)	Currency
effective_from	TIMESTAMPTZ	Start date
effective_until	TIMESTAMPTZ	Optional end date
is_active	BOOLEAN	Activation status
created_by	UUID	Administrator reference
updated_by	UUID	Administrator reference
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Update timestamp
Order Pricing Snapshot
Pricing snapshots can be stored in the existing orders and order_items tables instead of creating a separate table for every calculation component.

Proposed order-level fields:

subtotal_amount
product_discount_amount
coupon_discount_amount
total_discount_amount
taxable_amount
total_tax_amount
shipping_amount
shipping_discount_amount
final_shipping_amount
final_payable_amount
currency
Proposed order-item fields:

product_name_snapshot
sku_snapshot
quantity
unit_price_snapshot
line_subtotal_snapshot
discount_amount_snapshot
taxable_amount_snapshot
tax_rate_snapshot
tax_amount_snapshot
Database Design Rules
Use NUMERIC for monetary values.
Use appropriate check constraints for non-negative amounts.
Preserve historical pricing and tax snapshots.
Store configuration effective dates.
Index tax classification and active configuration lookups.
Index shipping configuration status and effective dates.
Avoid updating old order snapshots when configurations change.
5. Proposed Checkout Calculation Sequence
The exact sequence must be reviewed and approved before implementation.

Retrieve the authenticated customer's active cart.
Retrieve current product and variant prices.
Validate product availability and cart quantities.
Calculate each product line amount.
Calculate product-level discounts, if applicable.
Validate and calculate coupon discounts.
Determine the eligible taxable amount.
Retrieve applicable tax configurations.
Calculate GST.
Determine shipping charge.
Evaluate free-shipping threshold.
Calculate final shipping charge.
Calculate final payable amount.
Return the complete calculation breakdown.
Revalidate all relevant values during order creation.
Store the order pricing snapshots.
Initiate payment using the stored order amount.
Illustrative formula — subject to final approval:

Subtotal
=
∑
(
Quantity
×
Unit Price
)
Subtotal=∑(Quantity×Unit Price)
Total Discount
=
Product Discounts
+
Coupon Discount
Total Discount=Product Discounts+Coupon Discount
Taxable Amount
=
Eligible Subtotal After Discounts
Taxable Amount=Eligible Subtotal After Discounts
Total Tax
=
∑
(
Taxable Amount
×
Applicable Tax Rate
)
Total Tax=∑(Taxable Amount×Applicable Tax Rate)
Final Payable
=
Subtotal
−
Total Discount
+
Total Tax
+
Final Shipping Charge
Final Payable=Subtotal−Total Discount+Total Tax+Final Shipping Charge
The formula is a simplified model. Actual line-level tax allocation, mixed tax classifications, shipping taxability and rounding must follow the approved tax rules.

6. Cross-Epic Dependencies
Related Epic	Dependency
EPIC-01	Administrator authentication and permissions
EPIC-03	Product and variant pricing
EPIC-05	Inventory availability validation
EPIC-06	Cart quantity and cart subtotal
EPIC-08	Order creation and pricing snapshots
EPIC-09	Payment amount consistency
EPIC-10	Coupon and discount eligibility
EPIC-14	Refund and return calculations
EPIC-16	Database and application foundation
EPIC-17	Financial calculation and integration tests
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
Pydantic schemas are implemented.
Business logic is placed in the service layer.
Data access is implemented using SQLAlchemy.
PostgreSQL constraints and migrations are included where required.
Financial calculations use Decimal.
Unit and integration tests pass.
API documentation is updated.
Error handling and logging are implemented.
Code review is completed.
No critical or high-severity defects remain.
Git changes are committed and pushed.
Acceptance criteria are demonstrated.
9. Review Status
EPIC-13: Approved User Story Baseline – Microservices Aligned

The 9 user stories are part of the approved baseline. Any unresolved GST classification, rounding, shipping-taxability or discount-sequencing policy must be confirmed before the affected calculation is implemented.

No story points, sprint assignments or implementation tasks are finalized in this document.




