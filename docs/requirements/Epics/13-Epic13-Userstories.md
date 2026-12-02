# EPIC-13: Pricing, Tax and Shipping

**Document ID:** EC-PRICE-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Calculate correct checkout amounts and delivery charges.

**Primary Actors:** Customer, System, Administrator.

**Epic Description:**

The Pricing, Tax and Shipping module is responsible for calculating product line amounts, applying eligible discounts, calculating GST, determining shipping charges and producing the final payable amount.

The system must use accurate decimal-based financial calculations and preserve pricing snapshots for historical orders.

The backend is the authoritative source for all checkout calculations. Frontend-submitted prices, discounts, taxes and totals must never be trusted.

### Existing Project Decisions

| Area | Selected Policy |
|---|---|
| Currency | INR |
| GST calculation | Exclusive GST |
| Shipping model | Configurable flat shipping charge |
| Free shipping | Configurable threshold |
| Financial calculations | Decimal-safe arithmetic |
| Pricing authority | Backend |
| Historical order pricing | Snapshot preservation |

## 2. Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-PRICE-001 | All financial calculations must be performed by the backend. |
| BR-PRICE-002 | Product prices must be retrieved from the current authoritative catalog data. |
| BR-PRICE-003 | Product line amount is calculated using quantity multiplied by unit price. |
| BR-PRICE-004 | Product-level and coupon discounts must follow the approved calculation sequence. |
| BR-PRICE-005 | Discounts cannot exceed their eligible amount. |
| BR-PRICE-006 | GST is calculated using the configured tax classification and rate. |
| BR-PRICE-007 | GST is exclusive and is added to the applicable taxable amount. |
| BR-PRICE-008 | Shipping charges must follow the active shipping configuration. |
| BR-PRICE-009 | Free shipping is granted only when the configured threshold conditions are satisfied. |
| BR-PRICE-010 | Final payable amount must be calculated using current validated prices, discounts, taxes and shipping. |
| BR-PRICE-011 | Final payable amount cannot be negative. |
| BR-PRICE-012 | Financial calculations must use decimal arithmetic, not binary floating-point arithmetic. |
| BR-PRICE-013 | Currency rounding must follow the approved rounding policy. |
| BR-PRICE-014 | Order pricing snapshots must preserve the financial values used when the order was placed. |
| BR-PRICE-015 | Later catalog, tax or shipping configuration changes must not modify historical order amounts. |
| BR-PRICE-016 | Checkout must recalculate pricing if relevant cart or configuration data changes before order placement. |
| BR-PRICE-017 | Tax and shipping calculations must be consistent across cart, checkout, order and payment workflows. |
| BR-PRICE-018 | The system must prevent unauthorized modification of tax and shipping configurations. |

## 3. Detailed User Stories

### US-PRICE-001: Configure Product Tax Rates

**User Story:**

As an administrator, I want to configure product tax rates so that tax can be calculated according to product classification.

**Definition of Ready (DoR):**
- Product tax classification requirements are defined.
- GST rate configuration rules are documented.
- Tax configuration ownership and permissions are established.
- Tax applicability rules are identified.
- Effective dates and configuration update behavior are documented.
- Tax calculation integration with product variants is defined.

**Definition of Done (DoD):**
- Authorized administrators can create tax configurations.
- Tax configurations are validated.
- Product classifications can be associated with applicable tax configurations.
- Tax configuration changes are persisted in PostgreSQL.
- Effective dates are respected.
- Historical order tax snapshots remain unchanged.
- Unit and API tests cover valid and invalid tax configurations.
- API documentation is updated.

**Acceptance Criteria:**
1. Administrator can create a tax configuration.
2. Administrator can configure a tax rate for a product tax classification.
3. Tax rate must be within the approved range.
4. Tax classification must be valid.
5. Effective start and end dates must be validated.
6. Overlapping configurations for the same applicable classification must be handled according to the approved policy.
7. Only authorized administrators can manage tax configurations.
8. Products or variants must resolve to the correct applicable tax configuration.
9. Historical order tax values must not change when tax configuration is updated.
10. Invalid tax configurations must return meaningful validation errors.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| tax_config_id | UUID | Tax configuration identifier |
| tax_name | String | Tax configuration name |
| tax_code | String | Tax configuration code |
| tax_classification | String | Product tax classification |
| gst_rate | Decimal | Configured GST rate |
| effective_from | DateTime | Configuration start |
| effective_until | DateTime | Optional configuration end |
| is_active | Boolean | Configuration status |
| created_by | UUID | Administrator who created it |
| updated_by | UUID | Administrator who updated it |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Update timestamp |

**Suggested APIs:**
- `POST /api/v1/admin/tax-configurations`
- `GET /api/v1/admin/tax-configurations`
- `PATCH /api/v1/admin/tax-configurations/{tax_config_id}`
- `GET /api/v1/admin/tax-configurations/{tax_config_id}`

**Dependencies:** EPIC-01, EPIC-03.

---

### US-PRICE-002: Calculate Product Line Amounts

**User Story:**

As the system, I want to calculate product line amounts so that item totals are accurate.

**Definition of Ready (DoR):**
- Product and variant pricing structures are available.
- Cart quantity validation is defined.
- Unit price source is established.
- Line amount calculation rules are documented.
- Currency precision requirements are agreed.

**Definition of Done (DoD):**
- Backend calculates product line amounts.
- Quantity and unit price are validated.
- Calculations use decimal arithmetic.
- Invalid quantities and prices are rejected.
- Line amount calculations are covered by unit tests.
- Calculated values are available to the cart and checkout workflows.

**Acceptance Criteria:**
1. System retrieves the current selling price for the selected product variant.
2. Quantity must be a positive integer.
3. Unit price must be valid and non-negative.
4. Line amount is calculated as quantity multiplied by unit price.
5. Backend must not trust frontend-submitted line totals.
6. Invalid or unavailable product variants must be rejected.
7. Calculations must use decimal arithmetic.
8. Currency precision must follow the approved policy.
9. Product line calculations must be consistent between cart and checkout.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| cart_id | UUID | Shopping cart identifier |
| cart_item_id | UUID | Cart item identifier |
| product_id | UUID | Product identifier |
| variant_id | UUID | Sellable variant identifier |
| sku | String | Variant SKU |
| quantity | Integer | Selected quantity |
| unit_price | Decimal | Current selling price |
| line_subtotal | Decimal | Quantity multiplied by unit price |
| currency | String | Currency code |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `GET /api/v1/cart`
- `POST /api/v1/checkout/preview`

**Dependencies:** EPIC-03, EPIC-06.

---

### US-PRICE-003: Calculate Eligible Discounts

**User Story:**

As the system, I want to calculate eligible discounts so that promotional amounts are correct.

**Definition of Ready (DoR):**
- Discount types are defined.
- Product-level discount rules are documented.
- Coupon discount rules are available from EPIC-10.
- Discount calculation sequence is agreed.
- Discount eligibility and maximum discount restrictions are documented.
- Rounding rules are defined.

**Definition of Done (DoD):**
- Backend calculates eligible discounts.
- Product and coupon discount eligibility is validated.
- Discounts follow the approved calculation sequence.
- Discount amounts cannot exceed eligible amounts.
- Discount calculations are covered by unit and integration tests.
- Calculated discount details are available to checkout.

**Acceptance Criteria:**
1. System identifies eligible discounts.
2. Product-level discounts are calculated according to configured pricing rules.
3. Coupon discounts are validated using EPIC-10.
4. Discount calculation follows the approved sequence.
5. Discount cannot exceed the eligible amount.
6. Invalid or expired coupons are not included.
7. Discounts must not create a negative taxable or payable amount.
8. Backend must calculate discount amounts independently of frontend values.
9. Discount details must be available for order pricing snapshots.
10. The system must prevent duplicate discount application.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| cart_id | UUID | Cart identifier |
| coupon_id | UUID | Applied coupon identifier |
| discount_type | Enum | PERCENTAGE or FIXED |
| discount_value | Decimal | Configured discount value |
| eligible_amount | Decimal | Amount eligible for discount |
| product_discount_amount | Decimal | Product-level discount |
| coupon_discount_amount | Decimal | Coupon discount |
| total_discount_amount | Decimal | Combined discount amount |
| currency | String | Currency |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `POST /api/v1/coupons/validate`
- `POST /api/v1/checkout/preview`

**Dependencies:** EPIC-03, EPIC-06, EPIC-10.

---

### US-PRICE-004: Calculate GST

**User Story:**

As the system, I want to calculate GST so that tax is included correctly in the final payable amount.

**Definition of Ready (DoR):**
- GST-exclusive pricing policy is confirmed.
- Product tax classifications are defined.
- Tax rate configuration is available.
- Taxable amount calculation rules are documented.
- Tax rounding rules are agreed.
- Shipping tax treatment is documented.
- Any required customer/delivery-location information for tax determination is identified.

**Definition of Done (DoD):**
- Backend calculates GST using the applicable tax configuration.
- Taxable amount is calculated correctly.
- Tax calculations use decimal arithmetic.
- Configured rounding rules are applied.
- Tax breakdown is available for checkout and order records.
- Tests cover multiple tax rates and calculation boundaries.

**Acceptance Criteria:**
1. System retrieves the applicable tax configuration for each product or variant.
2. GST is calculated using the applicable taxable amount.
3. GST-exclusive pricing means tax is added to the taxable amount.
4. Different product classifications can use different configured tax rates.
5. Tax calculations must follow the approved discount allocation rules.
6. Tax rounding must follow the approved currency policy.
7. Tax amounts must be calculated by the backend.
8. Frontend-submitted tax values must not be trusted.
9. GST breakdown must be available for each applicable order line.
10. Historical tax calculations must remain unchanged after tax configuration updates.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product identifier |
| variant_id | UUID | Product variant identifier |
| tax_config_id | UUID | Applicable tax configuration |
| tax_classification | String | Product tax classification |
| taxable_amount | Decimal | Amount on which GST is calculated |
| gst_rate | Decimal | Applicable tax rate |
| cgst_amount | Decimal | Central GST component, where applicable |
| sgst_amount | Decimal | State GST component, where applicable |
| igst_amount | Decimal | Integrated GST component, where applicable |
| total_tax_amount | Decimal | Total applicable tax |
| currency | String | Currency |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `POST /api/v1/checkout/preview`
- `GET /api/v1/admin/tax-configurations`

**Dependencies:** US-PRICE-001, US-PRICE-002, US-PRICE-003, EPIC-06, EPIC-08.

---

### US-PRICE-005: Configure Shipping Charges

**User Story:**

As an administrator, I want to configure shipping charges so that delivery fees can be managed.

**Definition of Ready (DoR):**
- Shipping charge model is defined.
- Flat shipping charge configuration is established.
- Currency and charge validation rules are documented.
- Shipping configuration permissions are defined.
- Shipping eligibility and serviceability dependencies are identified.

**Definition of Done (DoD):**
- Authorized administrators can configure shipping charges.
- Shipping charge values are validated.
- Active shipping configuration is retrieved during checkout.
- Configuration updates do not change historical orders.
- Tests cover valid and invalid shipping configurations.

**Acceptance Criteria:**
1. Administrator can configure a flat shipping charge.
2. Shipping charge cannot be negative.
3. Shipping charge must use the project currency.
4. Only authorized administrators can update shipping configurations.
5. Checkout uses the active shipping configuration.
6. Configuration changes apply to new calculations according to their effective dates.
7. Previously placed orders retain their original shipping charge.
8. Invalid shipping configurations are rejected.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| shipping_config_id | UUID | Configuration identifier |
| shipping_name | String | Configuration name |
| shipping_type | Enum | FLAT_RATE |
| flat_shipping_charge | Decimal | Configured flat charge |
| currency | String | Currency code |
| effective_from | DateTime | Configuration start |
| effective_until | DateTime | Optional end |
| is_active | Boolean | Configuration status |
| created_by | UUID | Creating administrator |
| updated_by | UUID | Updating administrator |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Update timestamp |

**Suggested APIs:**
- `POST /api/v1/admin/shipping-configurations`
- `GET /api/v1/admin/shipping-configurations`
- `PATCH /api/v1/admin/shipping-configurations/{shipping_config_id}`

**Dependencies:** EPIC-01, EPIC-02, EPIC-08.

---

### US-PRICE-006: Free-Shipping Thresholds

**User Story:**

As the system, I want to support free-shipping thresholds so that eligible orders receive free delivery.

**Definition of Ready (DoR):**
- Free-shipping threshold rules are defined.
- Eligible order amount is identified.
- Discount and tax treatment for threshold calculation is documented.
- Interaction with coupons is defined.
- Shipping configuration integration is established.

**Definition of Done (DoD):**
- System supports configurable free-shipping thresholds.
- Threshold values are validated.
- Checkout checks threshold eligibility.
- Eligible orders receive free shipping.
- Ineligible orders receive configured shipping charges.
- Tests cover below, equal to and above threshold scenarios.

**Acceptance Criteria:**
1. Administrator can configure a free-shipping threshold.
2. Threshold must be a valid non-negative amount.
3. System calculates the eligible amount using the approved pricing sequence.
4. Orders below the threshold are charged the configured shipping fee.
5. Orders meeting the threshold receive free shipping.
6. Threshold comparison must follow the approved boundary rule.
7. Backend must calculate threshold eligibility.
8. Frontend cannot force free shipping by submitting an arbitrary total.
9. Historical shipping amounts must not change after threshold configuration updates.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| shipping_config_id | UUID | Shipping configuration |
| free_shipping_enabled | Boolean | Free shipping activation |
| free_shipping_threshold | Decimal | Minimum eligible amount |
| eligible_amount | Decimal | Backend-calculated threshold amount |
| flat_shipping_charge | Decimal | Configured charge |
| shipping_discount_amount | Decimal | Shipping discount |
| final_shipping_charge | Decimal | Final shipping charge |
| is_free_shipping | Boolean | Threshold result |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `PATCH /api/v1/admin/shipping-configurations/{shipping_config_id}`
- `POST /api/v1/checkout/preview`

**Dependencies:** US-PRICE-005, US-PRICE-007, EPIC-06, EPIC-10.

---

### US-PRICE-007: Calculate Final Payable Amount

**User Story:**

As the system, I want to calculate final payable amount so that the customer is charged the correct amount.

**Definition of Ready (DoR):**
- Product line calculations are defined.
- Discount calculation sequence is approved.
- GST calculation rules are established.
- Shipping charge rules are defined.
- Free-shipping eligibility rules are documented.
- Currency rounding rules are approved.
- Checkout validation and payment integration are understood.

**Definition of Done (DoD):**
- Backend calculates the complete checkout amount.
- All financial components are included correctly.
- Invalid cart or coupon data is rejected.
- Final payable amount is consistent with order and payment records.
- Tests cover different pricing combinations.
- Calculation breakdown is returned to the customer.

**Acceptance Criteria:**
1. System retrieves current product prices.
2. System calculates product line amounts.
3. System calculates eligible discounts.
4. System calculates the taxable amount.
5. System calculates GST.
6. System calculates shipping charges.
7. System checks free-shipping eligibility.
8. System calculates final payable amount using the approved sequence.
9. Final payable amount cannot be negative.
10. Backend must not trust frontend-submitted totals.
11. Customer receives a detailed pricing breakdown.
12. Checkout must revalidate the calculation before order creation.
13. Payment amount must match the final payable amount associated with the order.
14. A price or configuration change before order placement must be handled according to the approved customer-confirmation policy.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| cart_id | UUID | Cart identifier |
| subtotal_amount | Decimal | Product line subtotal |
| product_discount_amount | Decimal | Product-level discount |
| coupon_discount_amount | Decimal | Coupon discount |
| total_discount_amount | Decimal | Total discount |
| taxable_amount | Decimal | Taxable value |
| cgst_amount | Decimal | CGST |
| sgst_amount | Decimal | SGST |
| igst_amount | Decimal | IGST |
| total_tax_amount | Decimal | Total GST |
| shipping_amount | Decimal | Shipping charge before shipping discount |
| shipping_discount_amount | Decimal | Shipping discount |
| final_shipping_amount | Decimal | Final shipping charge |
| final_payable_amount | Decimal | Final amount payable |
| currency | String | INR |
| calculated_at | DateTime | Calculation timestamp |

**Suggested APIs:**
- `POST /api/v1/checkout/preview`
- `POST /api/v1/orders`

**Dependencies:** US-PRICE-001 through US-PRICE-006, EPIC-06, EPIC-08, EPIC-09, EPIC-10.

---

### US-PRICE-008: Order Pricing Snapshots

**User Story:**

As the system, I want order pricing snapshots so that historical financial amounts remain unchanged.

**Definition of Ready (DoR):**
- Order and order-item structures are defined.
- Snapshot fields are identified.
- Product, discount, tax and shipping values are mapped.
- Historical data preservation rules are documented.
- Order and payment integration requirements are established.

**Definition of Done (DoD):**
- Order creation stores the pricing snapshot.
- Product and variant pricing values are preserved.
- Discount and tax breakdowns are stored.
- Shipping charges are preserved.
- Historical values remain unchanged after catalog or configuration updates.
- Tests validate snapshot persistence and historical consistency.

**Acceptance Criteria:**
1. System stores product name and SKU snapshots for order items.
2. System stores unit price and quantity.
3. System stores product line amounts.
4. System stores applied discount amounts.
5. System stores applicable tax rates and tax amounts.
6. System stores shipping charge and shipping discount.
7. System stores final payable amount and currency.
8. Later product price updates must not alter previous order amounts.
9. Later tax-rate updates must not alter previous order tax amounts.
10. Later shipping configuration updates must not alter previous order shipping amounts.
11. Historical snapshots must remain accessible through order details.
12. Snapshot creation must be consistent with the order-creation transaction.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| order_id | UUID | Order identifier |
| order_item_id | UUID | Order item identifier |
| product_id | UUID | Original product reference |
| variant_id | UUID | Original variant reference |
| product_name_snapshot | String | Historical product name |
| sku_snapshot | String | Historical SKU |
| quantity | Integer | Ordered quantity |
| unit_price_snapshot | Decimal | Historical unit price |
| line_subtotal_snapshot | Decimal | Historical line amount |
| discount_amount_snapshot | Decimal | Historical discount |
| taxable_amount_snapshot | Decimal | Historical taxable amount |
| tax_rate_snapshot | Decimal | Historical tax rate |
| tax_amount_snapshot | Decimal | Historical tax amount |
| shipping_amount_snapshot | Decimal | Historical shipping charge |
| final_payable_amount_snapshot | Decimal | Historical payable amount |
| currency | String | Order currency |
| created_at | DateTime | Snapshot creation timestamp |

**Suggested APIs:**
- `POST /api/v1/orders`
- `GET /api/v1/orders/{order_id}`
- `GET /api/v1/admin/orders/{order_id}`

**Dependencies:** US-PRICE-001 through US-PRICE-007, EPIC-08.

---

### US-PRICE-009: Decimal-Safe Financial Calculations

**User Story:**

As the system, I want decimal-safe financial calculations so that rounding errors are avoided.

**Definition of Ready (DoR):**
- Financial data types are agreed.
- Currency precision is defined.
- Rounding policy is documented.
- Decimal calculation conventions are established.
- Database numeric precision and scale are selected.
- API serialization requirements are documented.

**Definition of Done (DoD):**
- Financial calculations use Python Decimal.
- PostgreSQL financial columns use NUMERIC.
- Binary floating-point calculations are avoided for money.
- Rounding follows the approved policy.
- API responses serialize financial amounts consistently.
- Unit tests cover precision and rounding edge cases.

**Acceptance Criteria:**
1. Financial values are represented using decimal arithmetic.
2. Python financial calculations use `Decimal`.
3. PostgreSQL financial columns use suitable `NUMERIC(precision, scale)` types.
4. Binary floating-point values must not be used for monetary calculations.
5. Rounding follows the approved rounding mode.
6. Currency precision is respected.
7. Repeated calculations must produce consistent results.
8. Tax, discount, shipping and payable amounts must use the same financial conventions.
9. API request and response schemas must preserve monetary precision.
10. Tests must cover fractional amounts and rounding boundaries.
11. Invalid monetary values must be rejected.

**Required Fields / Technical Configuration:**

| Field | Type | Purpose |
|---|---|---|
| amount | Decimal | Monetary value |
| unit_price | Decimal | Unit price |
| discount_amount | Decimal | Discount |
| taxable_amount | Decimal | Taxable value |
| tax_amount | Decimal | Tax |
| shipping_amount | Decimal | Shipping |
| final_payable_amount | Decimal | Final payable |
| currency | String | Currency code |
| numeric_precision | Integer | Database precision |
| numeric_scale | Integer | Database scale |
| rounding_mode | String | Approved rounding strategy |

**Suggested Implementation Standards:**
- Python: `decimal.Decimal`
- PostgreSQL: `NUMERIC`
- Pydantic: Decimal-based request and response fields
- SQLAlchemy: Numeric columns
- JSON: serialize monetary values consistently, preferably as decimal strings to avoid client-side floating-point ambiguity.

**Dependencies:** US-PRICE-002 through US-PRICE-008, EPIC-16, EPIC-17.

## 4. Proposed Database Design

The following are proposed supporting tables. Existing products, variants, carts and orders remain owned by their respective modules.

### Table: tax_configurations

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| tax_name | VARCHAR(100) | Tax configuration name |
| tax_code | VARCHAR(50) | Tax code |
| tax_classification | VARCHAR(100) | Applicable product classification |
| gst_rate | NUMERIC(7,4) | GST rate |
| effective_from | TIMESTAMPTZ | Start date |
| effective_until | TIMESTAMPTZ | Optional end date |
| is_active | BOOLEAN | Activation status |
| created_by | UUID | Administrator reference |
| updated_by | UUID | Administrator reference |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Update timestamp |

### Table: shipping_configurations

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| shipping_name | VARCHAR(100) | Configuration name |
| shipping_type | VARCHAR(30) | FLAT_RATE |
| flat_shipping_charge | NUMERIC(12,2) | Flat delivery charge |
| free_shipping_enabled | BOOLEAN | Free shipping enabled |
| free_shipping_threshold | NUMERIC(12,2) | Eligibility threshold |
| currency | VARCHAR(3) | Currency |
| effective_from | TIMESTAMPTZ | Start date |
| effective_until | TIMESTAMPTZ | Optional end date |
| is_active | BOOLEAN | Activation status |
| created_by | UUID | Administrator reference |
| updated_by | UUID | Administrator reference |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Update timestamp |

### Order Pricing Snapshot

Pricing snapshots can be stored in the existing `orders` and `order_items` tables instead of creating a separate table for every calculation component.

**Proposed order-level fields:**
- subtotal_amount
- product_discount_amount
- coupon_discount_amount
- total_discount_amount
- taxable_amount
- total_tax_amount
- shipping_amount
- shipping_discount_amount
- final_shipping_amount
- final_payable_amount
- currency

**Proposed order-item fields:**
- product_name_snapshot
- sku_snapshot
- quantity
- unit_price_snapshot
- line_subtotal_snapshot
- discount_amount_snapshot
- taxable_amount_snapshot
- tax_rate_snapshot
- tax_amount_snapshot

### Database Design Rules

- Use `NUMERIC` for monetary values.
- Use appropriate check constraints for non-negative amounts.
- Preserve historical pricing and tax snapshots.
- Store configuration effective dates.
- Index tax classification and active configuration lookups.
- Index shipping configuration status and effective dates.
- Avoid updating old order snapshots when configurations change.

## 5. Proposed Checkout Calculation Sequence

The exact sequence must be reviewed and approved before implementation.

1. Retrieve the authenticated customer's active cart.
2. Retrieve current product and variant prices.
3. Validate product availability and cart quantities.
4. Calculate each product line amount.
5. Calculate product-level discounts, if applicable.
6. Validate and calculate coupon discounts.
7. Determine the eligible taxable amount.
8. Retrieve applicable tax configurations.
9. Calculate GST.
10. Determine shipping charge.
11. Evaluate free-shipping threshold.
12. Calculate final shipping charge.
13. Calculate final payable amount.
14. Return the complete calculation breakdown.
15. Revalidate all relevant values during order creation.
16. Store the order pricing snapshots.
17. Initiate payment using the stored order amount.

**Illustrative formula — subject to final approval:**

\[
\text{Subtotal} = \sum(\text{Quantity} \times \text{Unit Price})
\]

\[
\text{Total Discount} =
\text{Product Discounts} + \text{Coupon Discount}
\]

\[
\text{Taxable Amount} =
\text{Eligible Subtotal After Discounts}
\]

\[
\text{Total Tax} = \sum(\text{Taxable Amount} \times \text{Applicable Tax Rate})
\]

\[
\text{Final Payable} =
\text{Subtotal} - \text{Total Discount}
+ \text{Total Tax} + \text{Final Shipping Charge}
\]

The formula is a simplified model. Actual line-level tax allocation, mixed tax classifications, shipping taxability and rounding must follow the approved tax rules.

## 6. Cross-Epic Dependencies

| Related Epic | Dependency |
|---|---|
| EPIC-01 | Administrator authentication and permissions |
| EPIC-03 | Product and variant pricing |
| EPIC-05 | Inventory availability validation |
| EPIC-06 | Cart quantity and cart subtotal |
| EPIC-08 | Order creation and pricing snapshots |
| EPIC-09 | Payment amount consistency |
| EPIC-10 | Coupon and discount eligibility |
| EPIC-14 | Refund and return calculations |
| EPIC-16 | Database and application foundation |
| EPIC-17 | Financial calculation and integration tests |

## 7. Common Definition of Ready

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

## 8. Common Definition of Done

A story is complete only when:
- Implementation follows the agreed architecture.
- Pydantic schemas are implemented.
- Business logic is placed in the service layer.
- Data access is implemented using SQLAlchemy.
- PostgreSQL constraints and migrations are included where required.
- Financial calculations use Decimal.
- Unit and integration tests pass.
- API documentation is updated.
- Error handling and logging are implemented.
- Code review is completed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 9. Review Status

**EPIC-13: Pending User Review**

All 9 user stories, required fields, API endpoints, formulas and database structures are detailed proposals.

The checkout calculation sequence and financial business rules must be reviewed and approved before implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.