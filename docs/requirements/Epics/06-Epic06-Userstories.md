
EPIC-06: Shopping Cart Management
Document ID: EC-AGILE-EPIC-06
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision

Architecture Allocation and Boundaries
Owning component: Cart Service.

Cart Service owns active carts and cart items. Product, variant, availability and current price information are obtained from Catalog, Inventory and Pricing services through APIs; cart records must not use cross-service database foreign keys. Adding an item does not reserve stock.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Allow customers to manage selected products before checkout.

Primary Actor: Customer.

Scope
Maintain one active cart per customer.
Add product variants to the cart.
Update cart item quantities.
Remove selected cart items.
View cart details.
Calculate cart subtotal.
Validate inventory during checkout.
Validate current product prices.
Apply eligible coupons.
Clear purchased cart lines according to payment and retry policies.
Common Business Rules
Each authenticated customer can have only one active cart.
A cart can contain multiple product variants.
A product variant must be valid and eligible for purchase before it can be added.
Adding the same variant again should update its existing cart line instead of creating a duplicate line.
Cart quantity must always be greater than zero.
Cart operations must be restricted to the authenticated customer.
Cart subtotal must be calculated by the backend.
Cart prices are indicative and are not guaranteed until checkout validation.
Adding an item to the cart does not reserve inventory.
Checkout must revalidate stock and current prices.
Coupon eligibility and discount calculations must be performed by the backend.
Successful purchase and failed-payment retry behavior must follow the approved cart lifecycle policy.
2. Detailed User Stories
US-CART-001: Maintain an Active Cart
User Story:
As a customer, I want an active cart so that I can collect products for purchase.

Business Purpose:
The system should automatically maintain a shopping cart for each authenticated customer. The customer should be able to add products and return later to continue shopping.

Definition of Ready (DoR)
Customer authentication must be available.
Customer identity must be available from the authentication context.
Cart lifecycle statuses must be defined.
The one-active-cart-per-customer rule must be agreed.
Cart creation and retrieval behavior must be specified.
Database relationships between customers, carts and cart items must be designed.
Definition of Done (DoD)
An authenticated customer can retrieve their active cart.
A cart is created when required.
A customer cannot have multiple active carts.
Cart ownership is enforced using authenticated customer identity.
Cart creation is protected against concurrent duplicate creation.
Database constraints and integration tests are implemented.
Acceptance Criteria
An authenticated customer must have access to an active cart.
If the customer does not have an active cart, the system must create one when required.
Only one active cart can exist per customer.
Repeated requests must return the same active cart rather than creating additional active carts.
The cart must be associated with the authenticated customer.
A customer must not be able to retrieve another customer's cart.
Cart status must be maintained.
Cart creation and retrieval must handle concurrent requests safely.
Required Field Names
Request fields:

No customer ID should be accepted as the ownership authority from the customer request.
Customer identity must be obtained from the authenticated user context.
Response fields:

cart_id
customer_id
cart_status
item_count
created_at
updated_at
Database fields – carts:

id
customer_id
cart_status
created_at
updated_at
Suggested cart statuses:

ACTIVE
CHECKED_OUT
ABANDONED
Suggested API:

GET /api/v1/cart
Internal service: get_or_create_active_cart()
Dependencies:

EPIC-01: Authentication and Authorization
EPIC-02: User and Address Management
EPIC-16: Application Architecture and Database Foundation
US-CART-002: Add Product Variants to Cart
User Story:
As a customer, I want to add product variants to my cart so that I can purchase them later.

Business Purpose:
Customers should be able to select a product variant, such as a particular size or color, and add it to their shopping cart.

Definition of Ready (DoR)
Active cart functionality must be available.
Product and variant information must be available from EPIC-03.
Variant eligibility rules must be defined.
Inventory availability integration must be available.
Duplicate variant behavior must be agreed.
Maximum cart quantity limits, if any, must be defined.
Definition of Done (DoD)
Customers can add eligible variants to their carts.
Invalid or inactive variants are rejected.
Existing cart lines are updated when the same variant is added again.
Quantity validation is implemented.
Cart ownership is enforced.
Cart totals are recalculated.
Unit and integration tests pass.
Acceptance Criteria
Only authenticated customers can add products to their carts.
The requested product variant must exist.
The product and variant must be eligible for purchase.
Requested quantity must be greater than zero.
If the variant already exists in the active cart, the system must update the existing cart line according to the quantity-addition policy.
The system must not create duplicate cart lines for the same variant within one cart.
The system must validate product status and applicable purchase restrictions.
The system may perform an initial stock availability check, but adding an item must not reserve inventory.
The backend must calculate or refresh the cart subtotal after the operation.
Invalid requests must return appropriate validation errors.
Required Field Names
Request fields:

variant_id
quantity
Response fields:

cart_id
cart_item_id
variant_id
product_name
sku
quantity
unit_price
line_subtotal
updated_at
Database fields – cart_items:

id
cart_id
variant_id
quantity
created_at
updated_at
Suggested API:

POST /api/v1/cart/items
Suggested service methods:

add_cart_item()
validate_variant_eligibility()
recalculate_cart_subtotal()
Dependencies:

US-CART-001
EPIC-03: Product Management
EPIC-05: Inventory Management
EPIC-01: Authentication and Authorization
US-CART-003: Update Cart Quantities
User Story:
As a customer, I want to update cart quantities so that I can change purchase quantities.

Business Purpose:
Customers must be able to increase or decrease the quantity of a selected product variant before checkout.

Definition of Ready (DoR)
Active cart retrieval must be available.
Cart item creation must be available.
Cart item ownership rules must be defined.
Quantity validation rules must be agreed.
Maximum order quantity restrictions must be defined.
Subtotal recalculation rules must be documented.
Definition of Done (DoD)
Customers can update quantities of their own cart items.
Quantity must be greater than zero.
Invalid or unauthorized cart items are rejected.
Cart subtotal is recalculated.
Stock is checked according to the agreed cart-update policy.
Tests cover valid, invalid and unauthorized updates.
Acceptance Criteria
A customer can update only items belonging to their active cart.
The requested quantity must be greater than zero.
The cart item must exist.
The selected variant must remain eligible for purchase.
The system must apply any configured maximum quantity restrictions.
The cart item quantity must be updated successfully for valid requests.
The cart subtotal must be recalculated.
The system must not reserve inventory during a quantity update.
Checkout must perform the final inventory validation.
Invalid quantities must not modify the cart item.
Required Field Names
Path fields:

cart_item_id
Request fields:

quantity
Response fields:

cart_item_id
variant_id
quantity
unit_price
line_subtotal
updated_at
Database fields:

id
cart_id
variant_id
quantity
updated_at
Suggested API:

PATCH /api/v1/cart/items/{cart_item_id}
Suggested service methods:

update_cart_item_quantity()
validate_cart_item_ownership()
recalculate_cart_subtotal()
Dependencies:

US-CART-001
US-CART-002
US-CART-006
EPIC-05: Inventory Management
US-CART-004: Remove Cart Items
User Story:
As a customer, I want to remove cart items so that I can change my selection.

Business Purpose:
Customers should be able to remove unwanted products from their active cart.

Definition of Ready (DoR)
Active cart functionality must be available.
Cart item ownership rules must be defined.
Cart item removal behavior must be agreed.
Subtotal recalculation behavior must be documented.
Coupon recalculation behavior after removal must be defined.
Definition of Done (DoD)
Customers can remove their own cart items.
The system validates cart ownership.
The selected cart line is removed.
Cart totals are recalculated.
Coupon eligibility is re-evaluated where applicable.
Tests cover successful and invalid removal requests.
Acceptance Criteria
A customer can remove an item from their active cart.
The cart item must belong to the authenticated customer's cart.
An invalid cart item ID must return an appropriate error.
Removing an item must not modify another customer's cart.
The removed item must no longer appear in the active cart.
The cart subtotal must be recalculated.
Any applied coupon must be revalidated if the removal changes coupon eligibility.
Removing an item must not change inventory quantities because cart items do not reserve stock.
Required Field Names
Path fields:

cart_item_id
Response fields:

cart_id
removed_cart_item_id
message
updated_at
Database fields:

id
cart_id
variant_id
quantity
Suggested API:

DELETE /api/v1/cart/items/{cart_item_id}
Suggested service methods:

remove_cart_item()
validate_cart_item_ownership()
recalculate_cart_subtotal()
revalidate_cart_coupon()
Dependencies:

US-CART-001
US-CART-002
US-CART-006
US-CART-009
US-CART-005: View Cart
User Story:
As a customer, I want to view my cart so that I can review selected products.

Business Purpose:
Customers must be able to see all selected product variants, quantities and relevant price information before checkout.

Definition of Ready (DoR)
Active cart functionality must be available.
Product and variant details must be retrievable.
Cart item relationships must be defined.
Customer ownership validation must be implemented.
Cart response structure must be agreed.
Unavailable and inactive product display behavior must be defined.
Definition of Done (DoD)
Customers can retrieve their active cart.
Only the authenticated customer's cart is returned.
Cart items include relevant product and variant information.
Cart prices and subtotal are calculated by the backend.
Unavailable or inactive items are clearly identified.
Pagination or response-size requirements are addressed if necessary.
Tests cover empty carts and carts containing multiple items.
Acceptance Criteria
An authenticated customer can view their active cart.
The system must retrieve the cart using the authenticated customer's identity.
The response must contain only that customer's cart items.
The response must include product and variant identification.
The response must include quantity and current displayed price information.
The response must include the cart subtotal.
The system must indicate products or variants that are unavailable or inactive.
An empty cart must return a valid empty-cart response.
Internal inventory movement and other customers' data must not be exposed.
The system must not treat the displayed cart price as a guaranteed checkout price.
Required Field Names
Response fields:

cart_id
cart_status
items
item_count
subtotal
currency
updated_at
Cart item response fields:

cart_item_id
product_id
product_name
variant_id
variant_name
sku
quantity
unit_price
line_subtotal
availability_status
Suggested API:

GET /api/v1/cart
Dependencies:

US-CART-001
US-CART-002
US-CART-006
EPIC-03: Product Management
EPIC-05: Inventory Management
US-CART-006: Calculate Cart Subtotal
User Story:
As a customer, I want to see the cart subtotal so that I can understand the expected product cost.

Business Purpose:
The backend must calculate the expected product cost from cart item quantities and current applicable product prices.

Definition of Ready (DoR)
Product and variant pricing rules must be available.
Cart item quantity behavior must be defined.
Currency handling must be agreed.
Decimal precision and rounding rules must be documented.
Tax and shipping ownership must be established under EPIC-13.
Coupon calculation ownership must be established under EPIC-10 and EPIC-13.
Definition of Done (DoD)
The backend calculates line subtotals.
The backend calculates cart subtotal.
Decimal arithmetic is used for monetary calculations.
Stale cart prices are handled according to the current pricing policy.
The response clearly distinguishes subtotal from final payable amount.
Tests cover multiple items, quantity changes and price changes.
Acceptance Criteria
The backend must calculate each cart line subtotal.
Line subtotal must be calculated using the applicable unit price multiplied by quantity.
Cart subtotal must be the sum of eligible cart line subtotals.
Monetary values must use appropriate decimal precision.
The backend must not trust a subtotal or unit price supplied by the frontend.
Cart subtotal must be recalculated when items are added, updated or removed.
The system must distinguish product subtotal from tax, shipping and coupon discounts.
The displayed subtotal must be treated as indicative until checkout validation.
The response must use the configured currency.
Price calculations must be tested for decimal precision and rounding.
Required Field Names
Response fields:

subtotal
currency
item_count
items
Cart item calculation fields:

quantity
unit_price
line_subtotal
Internal calculation fields:

current_unit_price
line_subtotal
cart_subtotal
Suggested service methods:

calculate_line_subtotal()
calculate_cart_subtotal()
get_current_variant_price()
Dependencies:

US-CART-002
US-CART-003
US-CART-004
US-CART-005
EPIC-03: Product Management
EPIC-13: Pricing, Tax and Shipping
US-CART-007: Validate Stock at Checkout
User Story:
As the system, I want to validate stock so that unavailable products are not purchased.

Business Purpose:
A product may have been available when it was added to the cart but become unavailable before checkout. The system must revalidate inventory before creating or confirming an order.

Definition of Ready (DoR)
Inventory availability calculation must be available.
Checkout workflow must be defined.
Cart-to-order conversion behavior must be documented.
Reservation workflow from EPIC-05 must be available.
Out-of-stock response behavior must be agreed.
Partial availability behavior must be defined.
Definition of Done (DoD)
Checkout validates every cart line.
Insufficient stock prevents the affected purchase from proceeding.
The customer receives a clear validation response.
Stock reservation is performed through EPIC-05.
Concurrent checkout behavior is safe.
Tests cover available, unavailable and insufficient-stock cases.
Acceptance Criteria
The system must revalidate stock during checkout.
Each requested variant must exist and be eligible for purchase.
Requested quantity must be checked against current available inventory.
A checkout must not proceed with insufficient stock unless a separately approved partial-fulfillment policy permits it.
The system must identify which cart items are unavailable or have insufficient quantity.
The system must not rely on stock information captured when the item was added to the cart.
Inventory reservation must be performed using the approved EPIC-05 reservation workflow.
Concurrent checkout requests must not cause overselling.
If stock validation fails, the system must not create an incorrectly confirmed order.
The customer must be able to review and correct the cart before retrying checkout.
Required Field Names
Internal request fields:

cart_id
variant_id
requested_quantity
Validation response fields:

variant_id
requested_quantity
available_quantity
is_available
validation_status
error_code
Suggested internal service methods:

validate_cart_inventory()
validate_checkout_stock()
reserve_checkout_inventory()
Dependencies:

US-CART-001
US-CART-005
EPIC-05: Inventory Management
EPIC-08: Order Management
EPIC-09: Payment Management
US-CART-008: Validate Current Product Prices
User Story:
As the system, I want to validate current prices so that checkout uses current product prices.

Business Purpose:
Product prices can change after a customer adds items to the cart. Checkout must use the current authorized product price rather than treating an earlier cart price as guaranteed.

Definition of Ready (DoR)
Product variant pricing must be available.
Price update behavior must be defined.
Checkout price validation rules must be documented.
Customer price-change notification behavior must be agreed.
Tax and discount calculation ownership must be established.
Order price snapshot rules must be defined.
Definition of Done (DoD)
Checkout retrieves current prices from the backend.
The system detects price changes since the cart was last viewed or updated.
The customer is informed when the price changes according to the approved policy.
The order uses the validated price snapshot.
Frontend-supplied prices are never trusted.
Tests cover price increases, decreases and unchanged prices.
Acceptance Criteria
The system must retrieve current prices for all cart variants during checkout.
The system must not treat an old cart price as a guaranteed price.
The system must detect price differences between the previously displayed cart price and the current price.
The customer must be informed of relevant price changes before confirming the purchase, according to the approved checkout policy.
The frontend must not determine the authoritative unit price.
The backend must calculate the updated line subtotals and cart subtotal.
The order must store the validated unit price and line-total snapshots.
Tax, shipping and coupon calculations must use the appropriate validated pricing inputs.
The system must prevent a client from manipulating prices through request payloads.
Tests must cover price changes between cart creation and checkout.
Required Field Names
Internal fields:

variant_id
cart_quantity
previous_unit_price
current_unit_price
price_changed
Response fields:

variant_id
previous_unit_price
current_unit_price
price_changed
updated_line_subtotal
updated_cart_subtotal
Order snapshot fields:

unit_price
quantity
line_subtotal
currency
Suggested internal service methods:

validate_current_prices()
detect_cart_price_changes()
recalculate_checkout_totals()
Dependencies:

US-CART-005
US-CART-006
EPIC-03: Product Management
EPIC-08: Order Management
EPIC-13: Pricing, Tax and Shipping
US-CART-009: Apply an Eligible Coupon
User Story:
As a customer, I want to apply an eligible coupon so that I can receive discounts.

Business Purpose:
Customers should be able to apply promotional coupon codes to eligible cart purchases. The backend must validate coupon rules and calculate discounts securely.

Definition of Ready (DoR)
Coupon management functionality must be available.
Coupon types and eligibility rules must be defined.
Minimum order value and maximum discount rules must be established.
Coupon validity dates and usage limits must be available.
Per-customer usage rules must be documented.
Discount calculation and rounding rules must be agreed.
Definition of Done (DoD)
Customers can submit coupon codes.
The backend validates coupon eligibility.
Invalid and expired coupons are rejected.
Eligible discounts are calculated by the backend.
Cart totals are recalculated.
Coupon eligibility is revalidated during checkout.
Tests cover valid, invalid, expired and restricted coupons.
Acceptance Criteria
An authenticated customer can submit a coupon code for their cart.
The coupon must exist and be active.
The coupon must be within its validity period.
Minimum order value requirements must be validated.
Usage limits must be validated.
Per-customer usage limits must be validated.
Product or category restrictions must be enforced where configured.
The backend must calculate the discount.
The frontend must not supply the authoritative discount amount.
The cart response must show the eligible discount and updated payable estimate.
Coupon eligibility must be revalidated during checkout.
Coupon usage must be recorded according to the approved order/payment lifecycle.
Removing or changing cart items must trigger coupon revalidation.
An invalid coupon must not produce an unauthorized discount.
Required Field Names
Request fields:

coupon_code
Response fields:

coupon_code
is_valid
discount_type
discount_value
discount_amount
cart_subtotal
estimated_payable_amount
message
Internal fields:

customer_id
cart_id
coupon_id
eligible_subtotal
discount_amount
Suggested APIs:

POST /api/v1/cart/coupon
DELETE /api/v1/cart/coupon
Suggested service methods:

apply_coupon_to_cart()
validate_coupon_eligibility()
calculate_coupon_discount()
remove_cart_coupon()
Dependencies:

US-CART-001
US-CART-006
EPIC-10: Coupon and Discount Management
EPIC-13: Pricing, Tax and Shipping
US-CART-010: Clear Purchased Cart Lines According to Payment and Retry Policy
User Story:
As the system, I want to clear purchased cart lines according to the approved payment and retry policy so that completed purchases are not repeated.

Business Purpose:
The cart must be updated appropriately after an order is created and its payment is processed. Successful purchases must not remain as purchasable cart items, while failed or pending payments must follow the agreed retry behavior.

Definition of Ready (DoR)
Order creation workflow must be defined.
Payment states and transitions must be available.
Cart-to-order item snapshot behavior must be defined.
Payment retry policy must be approved.
Idempotency requirements must be documented.
Rules for multiple orders or multiple checkout attempts must be established.
Definition of Done (DoD)
Successful purchase processing updates the relevant cart lines.
Failed-payment retries preserve the intended cart/order relationship.
Duplicate payment or checkout events do not create duplicate orders or clear the wrong cart lines.
Cart updates are transactional where appropriate.
Order snapshots are preserved independently of cart changes.
Tests cover success, failure, retry and duplicate event scenarios.
Acceptance Criteria
The system must associate checkout processing with the relevant customer cart.
Order items must be persisted independently of cart items before purchased lines are cleared.
Successfully purchased cart lines must be cleared or marked as processed according to the approved lifecycle policy.
Failed-payment behavior must follow the configured retry policy.
A failed payment must not incorrectly clear cart lines needed for a permitted retry.
Duplicate checkout requests must not create duplicate orders.
Duplicate payment callbacks or webhook events must not cause repeated cart clearing.
The system must clear only the cart lines associated with the completed purchase.
Cart changes must not modify historical order item snapshots.
The cart must remain usable for future purchases after successful checkout.
Payment and order states must be authoritative; the frontend must not directly trigger a successful purchase state.
Cart lifecycle updates must be consistent with order and payment processing.
Required Field Names
Internal fields:

cart_id
order_id
customer_id
cart_item_id
checkout_reference
payment_status
order_status
idempotency_key
Database fields – carts:

id
customer_id
cart_status
updated_at
Database fields – cart_items:

id
cart_id
variant_id
quantity
updated_at
Suggested internal service methods:

process_successful_checkout()
clear_purchased_cart_items()
preserve_cart_for_payment_retry()
validate_checkout_idempotency()
Dependencies:

EPIC-05: Inventory Management
EPIC-08: Order Management
EPIC-09: Payment Management
US-CART-001
US-CART-007
US-CART-008
US-CART-009
3. Proposed Database Design
The following tables are proposed for EPIC-06. Final database schema and constraints will be confirmed during database design.

3.1 carts
Field	Suggested Type	Purpose
id	UUID	Primary key
customer_id	UUID	Cart owner
cart_status	VARCHAR	Cart lifecycle status
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
Suggested constraints:

Logical reference to User Service customer ID; validate through User Service API. Do not create a cross-service foreign key.
One active cart per customer, enforced with an appropriate partial unique index.
Valid cart status constraint.
3.2 cart_items
Field	Suggested Type	Purpose
id	UUID	Primary key
cart_id	UUID	Parent cart
variant_id	UUID	Selected product variant
quantity	INTEGER	Selected quantity
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
Suggested constraints:

Foreign key to carts.
Logical reference to Catalog Service variant ID; validate through Catalog Service API. Do not create a cross-service foreign key.
Unique constraint on (cart_id, variant_id).
quantity > 0.
3.3 cart_coupons (optional design)
Field	Suggested Type	Purpose
id	UUID	Primary key
cart_id	UUID	Related cart
coupon_id	UUID	Applied coupon
applied_at	TIMESTAMPTZ	Application timestamp
A separate cart-coupon table is optional if the business permits only one applied coupon per cart. The final design must match EPIC-10's coupon rules.

Important Pricing Design Note
Do not rely on a stored cart unit price as the authoritative price during checkout. The backend must retrieve current product variant pricing.

If a displayed price is cached or stored for cart presentation, it must be treated as a non-authoritative snapshot and refreshed according to the pricing policy.

4. Proposed Cart Calculation Rules
For each cart line:

line_subtotal = current_unit_price × quantity

For all eligible cart lines:

cart_subtotal = SUM(line_subtotal)

The cart subtotal is not the final payable amount.

The final checkout calculation belongs to EPIC-13 and should account for:

Product subtotal
Eligible coupon discount
GST
Shipping charges
Other approved charges or adjustments
The backend must use decimal monetary values and the agreed rounding rules.

5. Suggested API Summary
Method	Endpoint	Purpose
GET	/api/v1/cart	Retrieve active cart
POST	/api/v1/cart/items	Add variant
PATCH	/api/v1/cart/items/{cart_item_id}	Update quantity
DELETE	/api/v1/cart/items/{cart_item_id}	Remove item
POST	/api/v1/cart/coupon	Apply coupon
DELETE	/api/v1/cart/coupon	Remove coupon
Checkout stock validation, price validation, reservation, order creation and cart clearing should be coordinated through the checkout workflow. They should not be implemented as unrelated frontend-controlled operations.

6. Cross-Story Dependencies
User Story	Dependencies	Reason
US-CART-001	EPIC-01, EPIC-02, EPIC-16	Customer identity and cart persistence
US-CART-002	US-CART-001, EPIC-03, EPIC-05	Cart, variant and initial availability validation
US-CART-003	US-CART-001, US-CART-002, US-CART-006	Existing cart line and subtotal
US-CART-004	US-CART-001, US-CART-002, US-CART-006, US-CART-009	Cart ownership, recalculation and coupon revalidation
US-CART-005	US-CART-001, US-CART-002, US-CART-006	Cart retrieval and display
US-CART-006	US-CART-002, US-CART-003, US-CART-004, EPIC-13	Pricing and subtotal calculations
US-CART-007	EPIC-05, EPIC-08, EPIC-09	Checkout stock validation and reservation
US-CART-008	EPIC-03, EPIC-08, EPIC-13	Current price validation and order snapshots
US-CART-009	EPIC-10, EPIC-13	Coupon eligibility and discount calculations
US-CART-010	EPIC-05, EPIC-08, EPIC-09	Inventory, order, payment and cart lifecycle
7. Common Definition of Ready
Before implementation:

Business requirement and story intent are clear.
Acceptance criteria are reviewed.
Request and response fields are agreed.
Customer ownership and authorization rules are defined.
API behavior and error cases are documented.
Database impact and constraints are understood.
Dependencies are identified.
Pricing and inventory rules are aligned with their owning Epics.
Unit and integration test scenarios are identified.
8. Common Definition of Done
A story is complete only when:

Implementation follows the approved microservices architecture and service ownership boundaries.
Business logic is implemented in the service layer.
Pydantic schemas validate API inputs and outputs.
SQLAlchemy database operations are implemented correctly.
PostgreSQL constraints and migrations are included where required.
Customer cart ownership is enforced.
Unit and integration tests pass.
Relevant edge cases and failure scenarios are tested.
API documentation is updated.
No unresolved critical defects remain.
Code review is completed.
Git changes are committed and pushed.
Acceptance criteria are verified.
9. Review Status
EPIC-06: Shopping Cart Management

Total user stories: 10
Detailed drafts prepared: 10
Story points: Not assigned
Sprint allocation: Not assigned
Implementation status: Not started
Review status: Approved and locked user-story baseline
The approved user-story baseline may be implemented in accordance with the current microservices architecture. Confirm any unresolved policy or configuration value before implementing the affected behavior.




