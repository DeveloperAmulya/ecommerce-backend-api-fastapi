# Order APIs Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-ORDER-API-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the proposed REST API contracts for Order Management.

Order Service owns order creation, order items, order status and order status history.

It coordinates with Cart, User, Catalog, Pricing, Inventory and Payment Services through authenticated APIs.

## 1.2 Technology

- FastAPI
- Pydantic v2
- SQLAlchemy 2.x
- Psycopg 3
- PostgreSQL

# 2. Base URL

`/api/v1/orders`

# 3. Order API Endpoint Catalogue

| No. | Method | Endpoint | Purpose | Access |
|---:|---|---|---|---|
| 1 | POST | /api/v1/orders/checkout | Initiate checkout and order creation workflow | Customer |
| 2 | POST | /api/v1/orders | Create an order through the approved checkout workflow | Internal / authorized |
| 3 | GET | /api/v1/orders | Retrieve authenticated customer's orders | Customer |
| 4 | GET | /api/v1/orders/{order_id} | Retrieve order details | Customer / Admin |
| 5 | GET | /api/v1/orders/{order_id}/items | Retrieve order items | Customer / Admin |
| 6 | GET | /api/v1/orders/{order_id}/status-history | Retrieve order status history | Customer / Admin |
| 7 | POST | /api/v1/orders/{order_id}/cancel | Request order cancellation | Customer |
| 8 | PATCH | /api/v1/admin/orders/{order_id}/status | Update order status | Admin |
| 9 | GET | /api/v1/admin/orders | Retrieve administrative order list | Admin |

The exact division between checkout and order creation must be finalized in the sequence and workflow documentation. The API must not allow a customer to bypass required pricing, inventory or payment validations.

# 4. Checkout API

## Endpoint

`POST /api/v1/orders/checkout`

## Purpose

Start the checkout workflow for an authenticated customer.

Checkout may involve:

1. Retrieving the authenticated customer's cart.
2. Validating product availability.
3. Obtaining current pricing.
4. Applying eligible coupon rules.
5. Calculating GST and shipping.
6. Validating the delivery address.
7. Reserving inventory.
8. Creating an order in the appropriate initial status.
9. Initiating the payment workflow.

The exact order of these operations and failure compensation must be defined in the approved checkout sequence.

## Headers

```http
Authorization: Bearer <access-token>
Idempotency-Key: <unique-key>
Content-Type: application/json
```

## Request Body – Proposed

```json
{
  "address_id": "address-uuid",
  "coupon_code": "SAVE10",
  "payment_method": "CARD"
}
```

The payment method field must follow the finalized EPIC-09 scope: credit card and debit card only for Version 1.

## Success Response – Proposed

HTTP 201 or 202 depending on the final workflow result.

```json
{
  "success": true,
  "message": "Checkout initiated",
  "data": {
    "order_id": "order-uuid",
    "order_number": "ORD-2026-0001",
    "order_status": "PENDING_PAYMENT",
    "payment_status": "PENDING",
    "total_amount": 3300.00,
    "currency": "INR"
  }
}
```

The example is illustrative. Order confirmation must not occur merely because checkout or payment initiation succeeded.

# 5. Create Order API

## Endpoint

`POST /api/v1/orders`

## Purpose

Create an order through an authorized internal checkout workflow.

This endpoint should not be exposed as an unrestricted customer operation if it could bypass required validations.

## Request Body – Proposed Internal Contract

```json
{
  "customer_id": "customer-uuid",
  "cart_reference": "cart-uuid",
  "shipping_address_snapshot": {
    "address_line_1": "Example Street",
    "city": "Hyderabad",
    "state": "Telangana",
    "postal_code": "500001",
    "country": "India"
  },
  "pricing_reference": "pricing-reference"
}
```

The internal contract must be finalized with service ownership, request authentication, idempotency and checkout coordination.

# 6. Retrieve Customer Orders API

## Endpoint

`GET /api/v1/orders`

## Purpose

Retrieve the authenticated customer's order history.

## Proposed Query Parameters

| Parameter | Purpose |
|---|---|
| page | Page number |
| page_size | Records per page |
| status | Filter by order status |
| sort_by | Supported sorting field |
| sort_order | ASC or DESC |
| start_date | Start date filter |
| end_date | End date filter |

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Orders retrieved successfully",
  "data": [
    {
      "order_id": "order-uuid",
      "order_number": "ORD-2026-0001",
      "order_status": "CONFIRMED",
      "total_amount": 3300.00,
      "currency": "INR",
      "created_at": "2026-12-02T10:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total_items": 1,
    "total_pages": 1
  }
}
```

# 7. Retrieve Order Details API

## Endpoint

`GET /api/v1/orders/{order_id}`

## Purpose

Retrieve order details, including order item snapshots, totals and current order status.

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Order retrieved successfully",
  "data": {
    "order_id": "order-uuid",
    "order_number": "ORD-2026-0001",
    "order_status": "CONFIRMED",
    "subtotal": 3000.00,
    "discount_amount": 0.00,
    "tax_amount": 300.00,
    "shipping_amount": 0.00,
    "total_amount": 3300.00,
    "currency": "INR",
    "items": [
      {
        "product_id": "product-uuid",
        "product_name": "Wireless Headphones",
        "quantity": 2,
        "unit_price": 1500.00,
        "line_total": 3000.00
      }
    ]
  }
}
```

Order responses must use purchase-time product and price snapshots. They must not change historical order details when the catalog product is later modified.

# 8. Order Items API

## Endpoint

`GET /api/v1/orders/{order_id}/items`

## Purpose

Retrieve the items associated with an order.

The API must enforce customer ownership or authorized administrative access.

# 9. Order Status History API

## Endpoint

`GET /api/v1/orders/{order_id}/status-history`

## Purpose

Retrieve the chronological history of order status changes.

Proposed response:

```json
{
  "success": true,
  "message": "Order history retrieved successfully",
  "data": [
    {
      "previous_status": "PENDING_PAYMENT",
      "new_status": "CONFIRMED",
      "reason": "Payment successfully captured",
      "created_at": "2026-12-02T10:05:00Z"
    }
  ]
}
```

# 10. Cancel Order API

## Endpoint

`POST /api/v1/orders/{order_id}/cancel`

## Purpose

Request cancellation of an eligible order.

The approved project policy permits customer cancellation before dispatch.

## Request Body – Proposed

```json
{
  "reason": "Customer requested cancellation"
}
```

## Business Rules

1. Customer must own the order.
2. Order must be in a cancellation-eligible status.
3. Shipped/dispatched orders must not be cancelled through this endpoint.
4. Payment status must be checked before determining the financial outcome.
5. Inventory release must be coordinated with Inventory Service.
6. Refund handling must be coordinated with Payment Service where required.
7. An uncertain payment outcome must be reconciled before a financial decision is made.
8. Cancellation must be idempotent.

The exact order state transitions must match the approved EPIC-08 lifecycle.

# 11. Admin Order Status API

## Endpoint

`PATCH /api/v1/admin/orders/{order_id}/status`

## Purpose

Allow an authorized administrator to update order status where permitted.

## Request Body – Proposed

```json
{
  "order_status": "PROCESSING",
  "reason": "Order processing started"
}
```

The API must enforce valid state transitions and record the actor and reason.

# 12. Admin Order List API

## Endpoint

`GET /api/v1/admin/orders`

## Purpose

Allow authorized administrators to retrieve and filter orders.

Proposed filters:

- Order number.
- Customer identifier.
- Order status.
- Creation date range.
- Payment status, where obtained through the authorized Payment Service integration.

# 13. Order Status and Payment Status

Order status and payment status are separate business states.

The API must not use payment status as a substitute for order status.

Proposed order lifecycle values from the current project baseline include:

- `PENDING_PAYMENT`
- `CONFIRMED`
- `PROCESSING`
- `SHIPPED`
- `DELIVERED`
- `CANCELLED`
- `RETURN_REQUESTED`
- `RETURNED`
- `REFUNDED`

These values must be checked against the locked EPIC-08 status definitions before implementation.

# 14. Authorization Rules

1. Customers can access only their own orders.
2. Administrators can access orders according to their permissions.
3. Only authorized actors can update administrative order statuses.
4. Internal service operations must use service authentication.
5. Customer identifiers must not be trusted solely because they appear in the request body.

# 15. Error Handling

| HTTP Status | Scenario |
|---|---|
| 400 | Invalid checkout or order operation |
| 401 | Authentication required |
| 403 | Order ownership or permission violation |
| 404 | Order not found |
| 409 | Invalid status transition or conflicting operation |
| 422 | Invalid request data |
| 503 | Required internal service unavailable |

# 16. Service Dependencies

| Service | Responsibility |
|---|---|
| Authentication | Customer identity |
| User | Customer and address validation |
| Cart | Cart contents |
| Catalog | Product validation and product snapshots |
| Pricing | Authoritative pricing, GST and shipping calculations |
| Promotion | Coupon eligibility and discount |
| Inventory | Stock availability and reservation |
| Payment | Payment status, capture and refund coordination |
| Notification | Order-related customer notifications |

# 17. API Testing Requirements

- Checkout with valid cart.
- Checkout with empty cart.
- Checkout with inactive product.
- Checkout with unavailable stock.
- Checkout with invalid address.
- Checkout with valid coupon.
- Checkout with invalid coupon.
- Checkout with changed price.
- Duplicate checkout request.
- Retrieve customer order history.
- Access another customer's order.
- Retrieve order details.
- Cancel eligible order.
- Attempt cancellation after dispatch.
- Invalid order status transition.
- Payment pending and unknown scenarios.
- Inventory reservation failure.
- Internal service timeout.
- Concurrent checkout attempts.

# 18. Conclusion

This document defines the proposed Order Service API contracts for checkout, order creation, order retrieval, status history and cancellation.

**Document Status:** Draft for Review  
**Approval:** Pending