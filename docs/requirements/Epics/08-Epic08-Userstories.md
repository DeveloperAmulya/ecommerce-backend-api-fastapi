# EPIC-08: Order Management
**Document ID:** EC-AGILE-EPIC-08  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review

## 1. Epic Overview

**Business Objective:** Manage customer orders throughout their complete lifecycle.

**Primary Actors:**
- Customer
- Order Manager
- Administrator
- System

### Scope

1. Place an order from the shopping cart.
2. Generate unique order numbers.
3. Preserve historical order-item snapshots.
4. Calculate order summaries and final payable amounts.
5. View customer order history.
6. View individual order details.
7. Cancel eligible orders.
8. Manage order status transitions.
9. Track order fulfillment and delivery.
10. Request product returns.
11. Initiate eligible refunds.
12. Generate order notifications.

### Common Business Rules

1. Only authenticated customers can place orders.
2. Orders must be created from a valid, non-empty cart.
3. The backend is responsible for all order and payment calculations.
4. Inventory must be validated and reserved through EPIC-05.
5. Current product prices must be validated during checkout.
6. Order items must preserve historical product information independently of future catalog changes.
7. Each order must have a unique order number.
8. Customers can access only their own orders.
9. Only permitted order-state transitions are allowed.
10. Cancellation eligibility depends on order status and the approved cancellation policy.
11. Returns must follow the approved return policy.
12. Refund amounts must never exceed the refundable amount.
13. Payment state and order state must be managed consistently but separately.
14. External payment and shipping callbacks must be validated and processed idempotently.
15. Historical order and payment records must not be silently deleted.

---

# 2. Detailed User Stories

## US-ORD-001: Place an Order from Cart

**User Story:**  
As a customer, I want to place an order from my cart so that I can purchase selected products.

**Business Purpose:**  
Customers must be able to convert their selected cart items into a valid order. The checkout process must validate customer information, product eligibility, prices, inventory, delivery address and payable amount before creating the order.

### Definition of Ready (DoR)
- Customer authentication must be available.
- Active cart retrieval must be available through EPIC-06.
- Cart must contain at least one item.
- Product and variant eligibility rules must be available.
- Current pricing validation must be available.
- Inventory reservation workflow must be available through EPIC-05.
- Customer delivery address functionality must be available through EPIC-02.
- Tax and shipping calculation rules must be defined through EPIC-13.
- Payment initiation and failure-handling behavior must be defined through EPIC-09.
- Order creation transaction boundaries must be documented.

### Definition of Done (DoD)
- An authenticated customer can initiate checkout.
- Empty and invalid carts are rejected.
- Product status, variant, stock and current price are validated.
- Delivery address is validated.
- Backend calculates the order totals.
- Order and order-item records are created consistently.
- Inventory reservation follows EPIC-05.
- Payment initiation follows EPIC-09.
- Duplicate checkout requests do not create duplicate orders.
- Unit, integration and failure-scenario tests pass.

### Acceptance Criteria
1. Only authenticated customers can place orders.
2. The customer must have a valid active cart.
3. The cart must contain at least one eligible item.
4. Every cart item must reference a valid product variant.
5. The system must validate current product and variant status.
6. The system must revalidate available stock during checkout.
7. The system must validate current product prices.
8. The system must validate the delivery address.
9. The backend must calculate product subtotal, discount, GST, shipping charge and final payable amount according to approved pricing rules.
10. The system must create an order with a unique order reference.
11. The system must preserve order-item snapshots.
12. Inventory must be reserved through the approved inventory reservation workflow.
13. Payment must be initiated through EPIC-09 according to the selected payment method.
14. A duplicate checkout request must not create duplicate orders.
15. A failed order-creation transaction must not leave partially created order records.
16. Payment-provider calls must not be made while holding a database transaction open.
17. The customer must receive an appropriate order or checkout response.
18. Cart clearing must follow US-CART-010 and the approved payment retry policy.

### Required Field Names

**Request fields:**
- `cart_id` (optional if the active cart is resolved from authenticated customer)
- `shipping_address_id`
- `billing_address_id` (optional if same as shipping address)
- `coupon_code` (optional)
- `payment_method`
- `idempotency_key`

**Response fields:**
- `order_id`
- `order_number`
- `order_status`
- `payment_status`
- `subtotal`
- `discount_amount`
- `tax_amount`
- `shipping_amount`
- `total_amount`
- `currency`
- `created_at`

**Database fields – orders:**
- `id`
- `order_number`
- `customer_id`
- `order_status`
- `payment_status`
- `subtotal`
- `discount_amount`
- `tax_amount`
- `shipping_amount`
- `total_amount`
- `currency`
- `shipping_address_snapshot`
- `billing_address_snapshot`
- `created_at`
- `updated_at`

**Database fields – order_items:**
- `id`
- `order_id`
- `product_id`
- `variant_id`
- `product_name`
- `sku`
- `variant_name`
- `unit_price`
- `quantity`
- `line_subtotal`
- `tax_amount`
- `discount_amount`
- `created_at`

**Suggested API:**
- `POST /api/v1/orders`

**Suggested service methods:**
- `create_order()`
- `validate_checkout_request()`
- `validate_cart_items()`
- `validate_order_pricing()`
- `reserve_order_inventory()`
- `create_order_items()`

**Dependencies:**
- EPIC-01: Authentication and Authorization
- EPIC-02: User and Address Management
- EPIC-03: Product Management
- EPIC-05: Inventory Management
- EPIC-06: Shopping Cart Management
- EPIC-09: Payment Management
- EPIC-13: Pricing, Tax and Shipping

---

## US-ORD-002: Generate Unique Order Numbers

**User Story:**  
As the system, I want to generate unique order numbers so that orders can be identified.

**Business Purpose:**  
Every order must have a unique, human-readable reference that customers, administrators and support staff can use to identify and discuss an order.

### Definition of Ready (DoR)
- Order identification requirements must be defined.
- Order number format must be agreed.
- Uniqueness requirements must be documented.
- Database uniqueness constraints must be designed.
- Concurrent order creation scenarios must be considered.

### Definition of Done (DoD)
- Every successfully created order receives an order number.
- Order numbers are unique.
- Uniqueness is enforced by PostgreSQL.
- Concurrent order creation cannot produce duplicate order numbers.
- Order numbers remain unchanged throughout the order lifecycle.
- Tests cover normal and concurrent order creation.

### Acceptance Criteria
1. Every order must have an order number.
2. The order number must be generated by the backend.
3. The order number must be unique across the system.
4. The database must enforce order-number uniqueness.
5. Concurrent order creation must not generate duplicate order numbers.
6. Order numbers must remain unchanged after creation.
7. Customers and administrators must be able to identify an order using its order number.
8. Failed order creation must not expose an order as successfully created.

### Required Field Names

**Response fields:**
- `order_id`
- `order_number`

**Database fields:**
- `id`
- `order_number`
- `created_at`

**Suggested database constraint:**
- Unique constraint on `order_number`.

**Suggested internal service methods:**
- `generate_order_number()`
- `validate_order_number_uniqueness()`

**Dependencies:**
- US-ORD-001
- EPIC-16: Application Architecture and Database Foundation

---

## US-ORD-003: Preserve Order-Item Snapshots

**User Story:**  
As the system, I want order-item snapshots so that purchased product information is preserved.

**Business Purpose:**  
Product information may change after an order is placed. Product names, SKUs, variant details and prices must remain historically accurate for invoices, customer history, returns and support.

### Definition of Ready (DoR)
- Product and variant fields must be identified.
- Order-item snapshot requirements must be defined.
- Product pricing and discount calculation rules must be available.
- Historical data retention rules must be established.
- Product deletion and update behavior must be documented.

### Definition of Done (DoD)
- Order items preserve historical product details.
- Order items store the purchased unit price and quantity.
- Historical totals can be reconstructed.
- Product updates do not change previous order snapshots.
- Product soft deletion does not remove historical order information.
- Tests verify snapshot independence.

### Acceptance Criteria
1. Every order item must be associated with its parent order.
2. The system must preserve the product name at purchase time.
3. The system must preserve the purchased SKU.
4. The system must preserve the variant name or description.
5. The system must preserve the unit price at purchase time.
6. The system must preserve the purchased quantity.
7. The system must preserve applicable line discounts and tax information.
8. Historical order-item details must not change when the product catalog is updated.
9. Product soft deletion must not delete historical order items.
10. Historical order details must remain accessible according to the data-retention policy.
11. The system should retain product and variant references where available without relying on them as the only source of historical information.

### Required Field Names

**Database fields – order_items:**
- `id`
- `order_id`
- `product_id`
- `variant_id`
- `product_name`
- `sku`
- `variant_name`
- `unit_price`
- `quantity`
- `line_subtotal`
- `discount_amount`
- `tax_rate`
- `tax_amount`
- `created_at`

**Suggested internal service methods:**
- `create_order_item_snapshot()`
- `preserve_product_details()`
- `calculate_order_item_totals()`

**Dependencies:**
- US-ORD-001
- EPIC-03: Product Management
- EPIC-13: Pricing, Tax and Shipping

---

## US-ORD-004: View Order Summary

**User Story:**  
As a customer, I want to see an order summary so that I understand the final payable amount.

**Business Purpose:**  
Customers should be able to review all order charges and discounts before confirming their purchase.

### Definition of Ready (DoR)
- Order pricing rules must be available.
- Product subtotal calculation must be defined.
- Coupon discount rules must be available.
- GST calculation rules must be available.
- Shipping charge rules must be available.
- Monetary precision and rounding rules must be agreed.
- Order snapshot fields must be defined.

### Definition of Done (DoD)
- Backend calculates all order totals.
- The summary includes all relevant charges and discounts.
- The final payable amount is calculated consistently.
- Frontend-supplied totals are never trusted.
- Order summary is tested against calculation scenarios.

### Acceptance Criteria
1. The customer must be able to retrieve a summary for their order or checkout.
2. The backend must calculate the product subtotal.
3. The backend must calculate applicable discounts.
4. The backend must calculate GST according to the approved tax policy.
5. The backend must calculate shipping charges according to the approved shipping policy.
6. The backend must calculate the final payable amount.
7. The summary must clearly separate subtotal, discount, tax, shipping and final total.
8. The frontend must not supply the authoritative order total.
9. Monetary calculations must use decimal arithmetic.
10. The summary must use the configured currency.
11. The order's final calculated amounts must be preserved in the order record.
12. The order summary must not expose another customer's order information.

### Required Field Names

**Response fields:**
- `order_id`
- `order_number`
- `items`
- `subtotal`
- `discount_amount`
- `tax_amount`
- `shipping_amount`
- `total_amount`
- `currency`

**Order item response fields:**
- `product_name`
- `sku`
- `variant_name`
- `unit_price`
- `quantity`
- `line_subtotal`
- `discount_amount`
- `tax_amount`

**Suggested API:**
- `GET /api/v1/orders/{order_id}/summary`

**Dependencies:**
- US-ORD-001
- US-ORD-003
- EPIC-10: Coupon and Discount Management
- EPIC-13: Pricing, Tax and Shipping

---

## US-ORD-005: View Customer Order History

**User Story:**  
As a customer, I want to view order history so that I can review previous purchases.

**Business Purpose:**  
Customers should be able to view their previous orders and monitor their order statuses.

### Definition of Ready (DoR)
- Customer authentication must be available.
- Order creation must be available.
- Order ownership rules must be defined.
- Order status fields must be established.
- Search, filtering and pagination requirements must be documented.

### Definition of Done (DoD)
- Customers can retrieve their own order history.
- Order ownership is enforced.
- Results support pagination.
- Order statuses and summary information are returned.
- Tests cover empty history, multiple orders and unauthorized access.

### Acceptance Criteria
1. Only authenticated customers can access their order history.
2. The system must identify the customer through authentication context.
3. Only orders belonging to the authenticated customer must be returned.
4. Each order entry must include order number and creation date.
5. Each order entry must include order status and payment status.
6. Each order entry must include total amount and currency.
7. Customers must be able to retrieve their orders in a consistent order, such as newest first.
8. The API must support pagination.
9. The system may support filtering by order status and date range.
10. An empty order history must return a valid empty response.

### Required Field Names

**Query fields:**
- `page`
- `page_size`
- `order_status`
- `start_date`
- `end_date`

**Response fields:**
- `orders`
- `order_id`
- `order_number`
- `order_status`
- `payment_status`
- `total_amount`
- `currency`
- `created_at`
- `item_count`

**Suggested API:**
- `GET /api/v1/orders`

**Suggested service methods:**
- `get_customer_orders()`
- `filter_customer_orders()`
- `paginate_order_history()`

**Dependencies:**
- US-ORD-001
- US-ORD-002
- EPIC-01: Authentication and Authorization

---

## US-ORD-006: View Order Details

**User Story:**  
As a customer, I want to view order details so that I can inspect an individual purchase.

**Business Purpose:**  
Customers should be able to inspect an individual order, including purchased products, quantities, payment information, delivery address and order status.

### Definition of Ready (DoR)
- Order creation must be available.
- Order-item snapshots must be implemented.
- Customer order ownership rules must be defined.
- Order status and payment status must be available.
- Address snapshot requirements must be established.

### Definition of Done (DoD)
- Customers can retrieve individual order details.
- Ownership validation is enforced.
- Historical item details are returned.
- Order totals and status information are returned.
- Tests cover valid, nonexistent and unauthorized order access.

### Acceptance Criteria
1. An authenticated customer can retrieve an individual order.
2. The requested order must exist.
3. The order must belong to the authenticated customer.
4. The response must include the order number.
5. The response must include historical order-item information.
6. The response must include item quantities and purchased prices.
7. The response must include subtotal, discount, tax, shipping and final total.
8. The response must include order and payment statuses.
9. The response must include the preserved delivery-address snapshot.
10. The system must not expose sensitive internal payment credentials or another customer's data.

### Required Field Names

**Path fields:**
- `order_id`

**Response fields:**
- `order_id`
- `order_number`
- `order_status`
- `payment_status`
- `items`
- `subtotal`
- `discount_amount`
- `tax_amount`
- `shipping_amount`
- `total_amount`
- `currency`
- `shipping_address`
- `billing_address`
- `created_at`

**Suggested API:**
- `GET /api/v1/orders/{order_id}`

**Dependencies:**
- US-ORD-001
- US-ORD-003
- US-ORD-004
- EPIC-01: Authentication and Authorization
- EPIC-02: User and Address Management

---

## US-ORD-007: Cancel Eligible Orders

**User Story:**  
As a customer, I want to cancel eligible orders so that I can stop a purchase when allowed.

**Business Purpose:**  
Customers should be able to cancel orders when the order has not progressed beyond the permitted cancellation stage.

The project currently has a proposed cancellation policy: customer cancellation is allowed before dispatch. The exact order-state mapping must be finalized.

### Definition of Ready (DoR)
- Order status lifecycle must be defined.
- Customer cancellation policy must be approved.
- Dispatch and fulfillment milestones must be identified.
- Payment state behavior must be defined.
- Inventory reservation release behavior must be available.
- Refund initiation and processing rules must be available.
- Cancellation reason requirements must be documented.

### Definition of Done (DoD)
- Customers can cancel eligible orders.
- Order ownership is validated.
- Cancellation eligibility is checked against current order and fulfillment states.
- Cancellation reason is stored.
- Inventory is released or restored according to its current state.
- Refund processing is coordinated with EPIC-09 and EPIC-14.
- Duplicate cancellation requests are handled safely.
- Tests cover eligible and ineligible cancellations.

### Acceptance Criteria
1. Only authenticated customers can request cancellation of their own orders.
2. The requested order must exist.
3. The order must belong to the authenticated customer.
4. The system must validate the current order status.
5. The system must enforce the approved cancellation policy.
6. Under the proposed policy, customer cancellation is allowed before dispatch.
7. Orders that have passed the permitted dispatch milestone must not be cancelled through the normal customer cancellation operation.
8. The customer must provide a cancellation reason if required by the approved policy.
9. A successful cancellation must update the order status.
10. Inventory reservations must be released or stock restored according to the inventory lifecycle.
11. If payment was completed, the system must initiate the appropriate refund workflow.
12. If payment is pending or failed, the system must follow the approved payment cancellation behavior.
13. Duplicate cancellation requests must not trigger repeated inventory or refund operations.
14. The customer must receive the updated order status.
15. Cancellation must be recorded in order history or audit history.

### Required Field Names

**Path fields:**
- `order_id`

**Request fields:**
- `cancellation_reason`

**Response fields:**
- `order_id`
- `order_number`
- `order_status`
- `cancellation_reason`
- `cancelled_at`
- `refund_status`

**Database fields – orders:**
- `order_status`
- `cancelled_at`
- `cancellation_reason`
- `updated_at`

**Suggested API:**
- `POST /api/v1/orders/{order_id}/cancel`

**Suggested service methods:**
- `cancel_order()`
- `validate_cancellation_eligibility()`
- `release_order_inventory()`
- `initiate_order_refund()`

**Dependencies:**
- US-ORD-001
- US-ORD-008
- EPIC-05: Inventory Management
- EPIC-09: Payment Management
- EPIC-14: Returns and Refunds

---

## US-ORD-008: Update Order Status

**User Story:**  
As an order manager, I want to update order status so that fulfillment progress is tracked.

**Business Purpose:**  
Order managers must be able to update order progress as the company processes, dispatches and delivers orders.

### Definition of Ready (DoR)
- Order status lifecycle must be documented.
- Allowed state transitions must be defined.
- Staff roles and permissions must be available.
- Fulfillment milestones must be identified.
- Status history requirements must be defined.
- Notification triggers must be identified.

### Definition of Done (DoD)
- Authorized order managers can update permitted order statuses.
- Invalid transitions are rejected.
- Every successful transition is recorded.
- Actor and timestamp are stored.
- Status updates trigger configured downstream actions.
- Tests cover allowed and disallowed transitions.

### Acceptance Criteria
1. Only authorized order managers or administrators can update order status.
2. The order must exist.
3. The system must validate the current order status.
4. The requested new status must be a permitted transition.
5. Invalid state transitions must be rejected.
6. Every successful status change must be recorded.
7. Status history must identify the previous status and new status.
8. Status history must identify the user or system actor and timestamp.
9. The system must enforce business rules for cancellation, dispatch and delivery.
10. Relevant notification events must be generated.
11. Repeated processing of the same status event must not create inconsistent state.
12. Customers must be able to see permitted customer-facing status information.

### Required Field Names

**Path fields:**
- `order_id`

**Request fields:**
- `new_status`
- `status_reason`
- `notes`

**Response fields:**
- `order_id`
- `previous_status`
- `current_status`
- `updated_by`
- `updated_at`

**Database fields – orders:**
- `order_status`
- `updated_at`

**Database fields – order_status_history:**
- `id`
- `order_id`
- `previous_status`
- `new_status`
- `reason`
- `notes`
- `updated_by`
- `created_at`

**Suggested API:**
- `PATCH /api/v1/admin/orders/{order_id}/status`

**Suggested service methods:**
- `update_order_status()`
- `validate_order_status_transition()`
- `record_order_status_history()`

**Dependencies:**
- US-ORD-001
- EPIC-01: Authentication and Authorization
- EPIC-12: Admin Dashboard and Reporting
- EPIC-15: Notification Management

---

## US-ORD-009: Track Order

**User Story:**  
As a customer, I want to track my order so that I know its delivery status.

**Business Purpose:**  
Customers should be able to see fulfillment progress and delivery information after an order has been dispatched.

### Definition of Ready (DoR)
- Order details functionality must be available.
- Order fulfillment statuses must be defined.
- Shipping integration or simulated shipping workflow must be available.
- Tracking number and carrier information requirements must be documented.
- Tracking event structure must be established.
- Customer access restrictions must be defined.

### Definition of Done (DoD)
- Customers can retrieve tracking details for their own orders.
- Tracking events are associated with valid orders.
- Tracking number and delivery information are returned where available.
- Event history is displayed in chronological order.
- Invalid and unauthorized tracking requests are rejected.
- Tests cover orders before and after dispatch.

### Acceptance Criteria
1. An authenticated customer can track their own order.
2. The order must exist and belong to the authenticated customer.
3. The response must include current order fulfillment status.
4. The response must include tracking information when available.
5. The response must include carrier or shipping-provider information when available.
6. The system must return valid tracking events.
7. Tracking events must include event status and event timestamp.
8. Tracking events must be returned in a consistent chronological order.
9. An order that has not yet been dispatched must return an appropriate not-yet-dispatched response.
10. The system must not expose another customer's tracking details.
11. External shipping updates must be validated before updating order tracking information.

### Required Field Names

**Path fields:**
- `order_id`

**Response fields:**
- `order_id`
- `order_number`
- `order_status`
- `tracking_number`
- `carrier_name`
- `shipping_status`
- `estimated_delivery_date`
- `tracking_events`

**Tracking event fields:**
- `event_id`
- `event_status`
- `event_description`
- `event_location`
- `event_timestamp`

**Database fields – order_tracking:**
- `id`
- `order_id`
- `tracking_number`
- `carrier_name`
- `shipping_status`
- `estimated_delivery_date`
- `created_at`
- `updated_at`

**Database fields – tracking_events:**
- `id`
- `order_tracking_id`
- `event_status`
- `event_description`
- `event_location`
- `event_timestamp`
- `created_at`

**Suggested API:**
- `GET /api/v1/orders/{order_id}/tracking`

**Dependencies:**
- US-ORD-008
- EPIC-15: Notification Management
- Shipping integration or simulation

---

## US-ORD-010: Request a Product Return

**User Story:**  
As a customer, I want to request a return so that eligible purchased products can be returned.

**Business Purpose:**  
Customers must be able to request returns for eligible delivered products within the approved return window.

The project has a proposed policy that all products are return-eligible within a fixed return window. The exact number of days and product-condition rules still need approval.

### Definition of Ready (DoR)
- Order history and details must be available.
- Delivery completion status must be available.
- Return eligibility rules must be defined.
- Return window duration must be approved.
- Product-level return eligibility must be documented.
- Return reason and evidence requirements must be established.
- Return approval and refund workflow dependencies must be documented.

### Definition of Done (DoD)
- Customers can submit return requests for eligible purchased items.
- Order ownership is validated.
- Return-window eligibility is checked.
- Return quantity cannot exceed the eligible purchased quantity.
- Return reasons are recorded.
- Return request status is maintained.
- Duplicate return requests are controlled.
- Tests cover valid and invalid return requests.

### Acceptance Criteria
1. Only authenticated customers can request returns for their own orders.
2. The requested order must exist.
3. The order must belong to the authenticated customer.
4. The order or relevant order item must satisfy the approved return eligibility rules.
5. The system must validate that the return request is within the configured return window.
6. The return request must identify the relevant order item.
7. Requested return quantity must be greater than zero.
8. Requested return quantity must not exceed the eligible quantity purchased.
9. The customer must provide a return reason.
10. Supporting images or documents may be collected if required by the approved policy.
11. The system must create a return request with an initial status.
12. A customer must not be able to create duplicate active return requests for the same eligible quantity.
13. The system must not automatically refund the customer merely because a return request was submitted.
14. Return approval, item inspection and refund processing must follow EPIC-14 and EPIC-09.
15. The customer must be able to retrieve the return request status.

### Required Field Names

**Path fields:**
- `order_id`

**Request fields:**
- `order_item_id`
- `return_quantity`
- `return_reason`
- `description`
- `evidence_urls`

**Response fields:**
- `return_id`
- `order_id`
- `order_item_id`
- `return_status`
- `return_quantity`
- `return_reason`
- `requested_at`

**Suggested database fields – return_requests:**
- `id`
- `order_id`
- `customer_id`
- `return_status`
- `return_reason`
- `description`
- `requested_at`
- `approved_at`
- `rejected_at`
- `created_at`
- `updated_at`

**Suggested database fields – return_request_items:**
- `id`
- `return_id`
- `order_item_id`
- `return_quantity`
- `inspection_status`

**Suggested API:**
- `POST /api/v1/orders/{order_id}/returns`

**Dependencies:**
- US-ORD-003
- US-ORD-006
- EPIC-09: Payment Management
- EPIC-14: Returns and Refunds

---

## US-ORD-011: Initiate an Eligible Refund

**User Story:**  
As an authorized user, I want to initiate an eligible refund so that customers receive their money back.

**Business Purpose:**  
Authorized staff or system workflows must be able to initiate refunds for eligible cancellations, approved returns and other permitted refund scenarios.

### Definition of Ready (DoR)
- Payment transaction history must be available.
- Refund eligibility rules must be defined.
- Order and payment statuses must be available.
- Return approval workflow must be defined.
- Refund amount calculation rules must be documented.
- Payment-provider refund integration must be available.
- Refund idempotency and retry rules must be established.
- Staff refund permissions must be defined.

### Definition of Done (DoD)
- Only authorized users or approved system workflows can initiate refunds.
- Refund eligibility is validated.
- Refund amount cannot exceed the refundable amount.
- Refund attempts are persisted.
- Provider responses are recorded.
- Duplicate refund operations are prevented.
- Refund failures can be retried safely.
- Unit and integration tests cover refund scenarios.

### Acceptance Criteria
1. Only authorized users or approved automated workflows can initiate refunds.
2. The associated order and payment must exist.
3. The system must validate refund eligibility.
4. Refund amount must be greater than zero.
5. Refund amount must not exceed the remaining refundable amount.
6. The system must consider previous successful refunds when calculating the remaining refundable amount.
7. Refund reason and reference must be recorded.
8. The system must create a refund record before or as part of the controlled provider-processing workflow.
9. The system must use the configured payment provider to process the refund.
10. Provider calls must not occur while holding a database transaction open.
11. Duplicate refund requests must not cause multiple refunds.
12. Provider responses and webhook updates must be validated.
13. Refund status must be updated based on verified provider results.
14. Failed refunds must remain traceable and retryable according to the approved policy.
15. The order's financial history must remain available after the refund.
16. A refund must not automatically restore inventory unless the approved return/inspection process authorizes it.

### Required Field Names

**Path fields:**
- `order_id`

**Request fields:**
- `payment_id`
- `refund_amount`
- `refund_reason`
- `return_id` (optional)
- `idempotency_key`

**Response fields:**
- `refund_id`
- `order_id`
- `payment_id`
- `refund_amount`
- `refund_status`
- `provider_refund_id`
- `created_at`

**Database fields – refunds:**
- `id`
- `order_id`
- `payment_id`
- `return_id`
- `refund_amount`
- `refund_reason`
- `refund_status`
- `provider_refund_id`
- `idempotency_key`
- `created_by`
- `created_at`
- `updated_at`

**Suggested refund statuses:**
- `PENDING`
- `PROCESSING`
- `SUCCEEDED`
- `FAILED`
- `CANCELLED`

**Suggested API:**
- `POST /api/v1/admin/orders/{order_id}/refunds`

**Suggested service methods:**
- `validate_refund_eligibility()`
- `calculate_refundable_amount()`
- `initiate_refund()`
- `process_refund_result()`

**Dependencies:**
- EPIC-01: Authentication and Authorization
- EPIC-09: Payment Management
- EPIC-14: Returns and Refunds
- EPIC-17: Quality Assurance and Performance

---

## US-ORD-012: Receive Order Notifications

**User Story:**  
As a customer, I want order notifications so that I know important order updates.

**Business Purpose:**  
Customers should receive important notifications when their order is placed, confirmed, dispatched, delivered, cancelled or otherwise updated.

### Definition of Ready (DoR)
- Order lifecycle events must be defined.
- Notification event mapping must be established.
- Customer notification preferences must be available or their absence explicitly addressed.
- Email or other notification providers must be selected.
- Notification templates must be defined.
- Retry and failure-handling behavior must be documented.

### Definition of Done (DoD)
- Configured order events generate notification events.
- Notifications are associated with the correct customer and order.
- Notification delivery is handled through EPIC-15.
- Duplicate event processing does not create uncontrolled duplicate notifications.
- Delivery attempts and failures are traceable.
- Tests cover event generation and failure scenarios.

### Acceptance Criteria
1. The system must generate notification events for configured order lifecycle changes.
2. Notifications must be associated with the correct customer and order.
3. Order placement must generate the configured order confirmation notification.
4. Order dispatch and delivery must generate notifications when enabled.
5. Cancellation and relevant refund events must generate notifications when configured.
6. Notification content must use accurate order information.
7. Sensitive payment information must not be included.
8. Notification processing must not cause an order transaction to fail solely because an external notification provider is unavailable.
9. Failed notification attempts must be logged and retryable according to EPIC-15.
10. Duplicate event processing must not generate uncontrolled duplicate notifications.
11. Notification delivery status must be traceable.

### Required Field Names

**Internal event fields:**
- `event_id`
- `event_type`
- `order_id`
- `customer_id`
- `event_payload`
- `occurred_at`

**Notification fields:**
- `notification_id`
- `order_id`
- `customer_id`
- `notification_type`
- `recipient`
- `delivery_status`
- `sent_at`
- `created_at`

**Suggested order events:**
- `ORDER_PLACED`
- `ORDER_CONFIRMED`
- `ORDER_PROCESSING`
- `ORDER_SHIPPED`
- `ORDER_DELIVERED`
- `ORDER_CANCELLED`
- `RETURN_REQUESTED`
- `REFUND_INITIATED`
- `REFUND_COMPLETED`

**Suggested service methods:**
- `publish_order_event()`
- `create_order_notification()`
- `process_order_notification()`

**Dependencies:**
- US-ORD-001
- US-ORD-007
- US-ORD-008
- US-ORD-009
- US-ORD-010
- US-ORD-011
- EPIC-15: Notification Management

---

# 3. Proposed Order Status Lifecycle

The following statuses are proposed for the initial system.

| Status | Meaning |
|---|---|
| PENDING | Order created and awaiting the required confirmation/payment |
| CONFIRMED | Order accepted and confirmed |
| PROCESSING | Order is being prepared |
| SHIPPED | Order has been dispatched |
| DELIVERED | Order has been delivered |
| CANCELLED | Order has been cancelled |
| RETURN_REQUESTED | Customer has submitted a return request |
| RETURNED | Return has been approved and completed |
| REFUNDED | Refund has been completed |

**Important:** Order status and payment status must be separate.

For example:
- An order can be `PENDING` while payment is `PENDING`.
- An order can be `PENDING` while payment is `FAILED`, depending on retry policy.
- An order can be `CANCELLED` while payment is `REFUND_PENDING`.
- An order can be `DELIVERED` while payment is `PAID`.

Do not use one status field to represent both order fulfillment and financial state.

The final state-transition matrix must be approved before implementation.

---

# 4. Proposed Order State Transition Rules

The following is a proposed starting point, not yet the approved state machine.

| Current Status | Possible Next Status | Trigger |
|---|---|---|
| PENDING | CONFIRMED | Successful order/payment confirmation |
| PENDING | CANCELLED | Eligible cancellation or expiry |
| CONFIRMED | PROCESSING | Order preparation begins |
| CONFIRMED | CANCELLED | Authorized cancellation before dispatch |
| PROCESSING | SHIPPED | Shipment dispatched |
| PROCESSING | CANCELLED | Cancellation permitted by approved policy |
| SHIPPED | DELIVERED | Delivery confirmation |
| DELIVERED | RETURN_REQUESTED | Eligible return request |
| RETURN_REQUESTED | RETURNED | Return approved and completed |
| RETURN_REQUESTED | DELIVERED | Return rejected or closed without return, if this state model is adopted |

Additional financial transitions such as refund processing should be maintained in the payment/refund lifecycle rather than inferred solely from order status.

---

# 5. Proposed Database Design

These are proposed tables for EPIC-08. Final schema, relationships, constraints and indexes must be confirmed during database design.

## 5.1 orders

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_number | VARCHAR | Unique order reference |
| customer_id | UUID | Customer who placed order |
| order_status | VARCHAR | Fulfillment lifecycle status |
| payment_status | VARCHAR | Payment lifecycle status |
| subtotal | NUMERIC(12,2) | Product subtotal |
| discount_amount | NUMERIC(12,2) | Total discounts |
| tax_amount | NUMERIC(12,2) | Applicable tax |
| shipping_amount | NUMERIC(12,2) | Shipping charge |
| total_amount | NUMERIC(12,2) | Final order amount |
| currency | VARCHAR(3) | Currency |
| shipping_address_snapshot | JSONB | Historical shipping address |
| billing_address_snapshot | JSONB | Historical billing address |
| cancellation_reason | TEXT | Cancellation reason |
| cancelled_at | TIMESTAMPTZ | Cancellation timestamp |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

## 5.2 order_items

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Parent order |
| product_id | UUID | Original product reference |
| variant_id | UUID | Original variant reference |
| product_name | VARCHAR | Historical product name |
| sku | VARCHAR | Historical SKU |
| variant_name | VARCHAR | Historical variant details |
| unit_price | NUMERIC(12,2) | Purchased unit price |
| quantity | INTEGER | Purchased quantity |
| line_subtotal | NUMERIC(12,2) | Historical line subtotal |
| discount_amount | NUMERIC(12,2) | Line discount |
| tax_rate | NUMERIC(7,4) | Tax rate |
| tax_amount | NUMERIC(12,2) | Line tax |
| created_at | TIMESTAMPTZ | Creation timestamp |

## 5.3 order_status_history

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Related order |
| previous_status | VARCHAR | Previous status |
| new_status | VARCHAR | New status |
| reason | TEXT | Reason for change |
| notes | TEXT | Additional notes |
| updated_by | UUID | Actor |
| created_at | TIMESTAMPTZ | Change timestamp |

## 5.4 order_tracking

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Related order |
| tracking_number | VARCHAR | Shipment reference |
| carrier_name | VARCHAR | Carrier |
| shipping_status | VARCHAR | Current shipping status |
| estimated_delivery_date | DATE | Expected delivery |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

## 5.5 tracking_events

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_tracking_id | UUID | Tracking record |
| event_status | VARCHAR | Tracking status |
| event_description | TEXT | Event description |
| event_location | VARCHAR | Event location |
| event_timestamp | TIMESTAMPTZ | Provider event time |
| created_at | TIMESTAMPTZ | Record timestamp |

## 5.6 return_requests

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Related order |
| customer_id | UUID | Requesting customer |
| return_status | VARCHAR | Return lifecycle |
| return_reason | TEXT | Customer reason |
| description | TEXT | Additional details |
| requested_at | TIMESTAMPTZ | Request time |
| approved_at | TIMESTAMPTZ | Approval time |
| rejected_at | TIMESTAMPTZ | Rejection time |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

## 5.7 return_request_items

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| return_id | UUID | Parent return |
| order_item_id | UUID | Purchased item |
| return_quantity | INTEGER | Requested return quantity |
| inspection_status | VARCHAR | Inspection result |

Note: Refund records should be owned and maintained by EPIC-09/EPIC-14 according to the final module boundaries. US-ORD-011 defines the order-facing refund workflow and authorization.

---

# 6. Proposed API Summary

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/orders` | Place an order |
| GET | `/api/v1/orders` | Customer order history |
| GET | `/api/v1/orders/{order_id}` | Retrieve order details |
| GET | `/api/v1/orders/{order_id}/summary` | Retrieve order summary |
| POST | `/api/v1/orders/{order_id}/cancel` | Request order cancellation |
| PATCH | `/api/v1/admin/orders/{order_id}/status` | Update order status |
| GET | `/api/v1/orders/{order_id}/tracking` | Track order |
| POST | `/api/v1/orders/{order_id}/returns` | Request return |
| POST | `/api/v1/admin/orders/{order_id}/refunds` | Initiate eligible refund |

---

# 7. Cross-Story Dependencies

| User Story | Dependencies | Reason |
|---|---|---|
| US-ORD-001 | EPIC-01, 02, 03, 05, 06, 09, 13 | Checkout and order creation |
| US-ORD-002 | US-ORD-001, EPIC-16 | Unique order identification |
| US-ORD-003 | US-ORD-001, EPIC-03, EPIC-13 | Historical product and price information |
| US-ORD-004 | US-ORD-001, US-ORD-003, EPIC-10, EPIC-13 | Final order calculation |
| US-ORD-005 | US-ORD-001, EPIC-01 | Customer order history |
| US-ORD-006 | US-ORD-001, US-ORD-003, US-ORD-004 | Order detail retrieval |
| US-ORD-007 | US-ORD-008, EPIC-05, EPIC-09, EPIC-14 | Cancellation and financial/inventory handling |
| US-ORD-008 | EPIC-01, EPIC-12, EPIC-15 | Staff authorization, administration and notifications |
| US-ORD-009 | US-ORD-008, EPIC-15 | Fulfillment tracking and updates |
| US-ORD-010 | US-ORD-003, US-ORD-006, EPIC-09, EPIC-14 | Return eligibility and financial handling |
| US-ORD-011 | EPIC-09, EPIC-14, EPIC-17 | Refund processing and validation |
| US-ORD-012 | US-ORD-001, US-ORD-007, US-ORD-008, US-ORD-009, US-ORD-010, US-ORD-011, EPIC-15 | Order event notifications |

---

# 8. Common Definition of Ready

Before implementation:
1. User-story intent is clear.
2. Acceptance criteria are reviewed.
3. Order and payment lifecycle responsibilities are separated.
4. Required request, response and database fields are documented.
5. API behavior and error scenarios are defined.
6. Database relationships and transaction boundaries are understood.
7. Inventory, pricing, payment and return dependencies are identified.
8. Authorization requirements are defined.
9. Idempotency and retry behavior are documented where applicable.
10. Testing scenarios are identified.

# 9. Common Definition of Done

A story is complete only when:
1. Implementation follows the modular monolith architecture.
2. Business logic is implemented in the service layer.
3. Pydantic schemas validate API inputs and outputs.
4. SQLAlchemy transactions are implemented correctly.
5. PostgreSQL constraints and migrations are included where required.
6. Customer ownership and staff permissions are enforced.
7. Order and payment lifecycle rules are respected.
8. Unit and integration tests pass.
9. Failure, retry and duplicate-event scenarios are tested.
10. API documentation is updated.
11. No unresolved critical defects remain.
12. Code review is completed.
13. Git changes are committed and pushed.
14. Acceptance criteria are verified.

---

# 10. Review Status

**EPIC-08: Order Management**

- Total user stories: 12
- Detailed drafts prepared: 12
- Story points: Not assigned
- Sprint allocation: Not assigned
- Implementation status: Not started
- Review status: Pending individual story review

All 12 stories must be reviewed individually before implementation.