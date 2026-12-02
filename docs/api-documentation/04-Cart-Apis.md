# Cart APIs Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-CART-API-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the proposed REST API contracts for Shopping Cart Management.

Cart Service manages customer shopping carts and cart items. It communicates with Catalog, Pricing and Inventory Services through authorized APIs to validate product information, pricing and availability.

## 1.2 Technology

- FastAPI
- Pydantic v2
- SQLAlchemy 2.x
- Psycopg 3
- PostgreSQL

# 2. Base URL

`/api/v1/cart`

# 3. Cart API Endpoint Catalogue

| No. | Method | Endpoint | Purpose | Access |
|---:|---|---|---|---|
| 1 | GET | /api/v1/cart | Retrieve authenticated customer's cart | Customer |
| 2 | POST | /api/v1/cart/items | Add product to cart | Customer |
| 3 | PATCH | /api/v1/cart/items/{item_id} | Update cart item quantity | Customer |
| 4 | DELETE | /api/v1/cart/items/{item_id} | Remove cart item | Customer |
| 5 | DELETE | /api/v1/cart/items | Clear cart | Customer |
| 6 | POST | /api/v1/cart/validate | Validate cart before checkout | Customer |
| 7 | GET | /api/v1/cart/summary | Retrieve cart totals and summary | Customer |

These endpoints are proposed contracts and must be mapped to the approved Shopping Cart Epic stories.

# 4. Retrieve Cart API

## Endpoint

`GET /api/v1/cart`

## Purpose

Retrieve the authenticated customer's active cart and its items.

## Headers

`Authorization: Bearer <access-token>`

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Cart retrieved successfully",
  "data": {
    "cart_id": "cart-uuid",
    "customer_id": "customer-uuid",
    "items": [
      {
        "item_id": "cart-item-uuid",
        "product_id": "product-uuid",
        "product_name": "Wireless Headphones",
        "quantity": 2,
        "unit_price": 1500.00,
        "line_total": 3000.00
      }
    ],
    "item_count": 1
  }
}
```

The price fields in this response are illustrative. Cart Service must obtain current authoritative price information from Pricing Service rather than independently maintaining an authoritative product price.

# 5. Add Item to Cart API

## Endpoint

`POST /api/v1/cart/items`

## Purpose

Add a product to the customer's cart.

## Request Body

```json
{
  "product_id": "product-uuid",
  "quantity": 2
}
```

## Validation Rules

1. Customer must be authenticated.
2. Product identifier must be valid.
3. Quantity must be greater than zero.
4. Product must be available for purchase.
5. Requested quantity must be checked against current inventory availability.
6. Existing cart item behavior must follow the approved cart rule.
7. Price must be obtained from the authoritative Pricing Service.

## Success Response – Proposed

HTTP 201

```json
{
  "success": true,
  "message": "Product added to cart successfully",
  "data": {
    "item_id": "cart-item-uuid",
    "product_id": "product-uuid",
    "quantity": 2
  }
}
```

# 6. Update Cart Item API

## Endpoint

`PATCH /api/v1/cart/items/{item_id}`

## Purpose

Update the quantity of an existing cart item.

## Request Body

```json
{
  "quantity": 3
}
```

## Validation Rules

- Quantity must be positive.
- Cart item must exist.
- Cart item must belong to the authenticated customer.
- Product must remain available.
- Current stock availability must be validated.
- Updated pricing must be obtained from Pricing Service when calculating totals.

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Cart item updated successfully",
  "data": {
    "item_id": "cart-item-uuid",
    "quantity": 3
  }
}
```

# 7. Remove Cart Item API

## Endpoint

`DELETE /api/v1/cart/items/{item_id}`

## Purpose

Remove a selected item from the authenticated customer's cart.

## Authorization

The customer can remove only items belonging to their own cart.

## Success Response

HTTP 204 No Content, or the agreed standard success envelope if the API response convention requires one.

# 8. Clear Cart API

## Endpoint

`DELETE /api/v1/cart/items`

## Purpose

Remove all items from the authenticated customer's active cart.

The service must ensure that only the authenticated customer's cart is affected.

# 9. Validate Cart API

## Endpoint

`POST /api/v1/cart/validate`

## Purpose

Validate cart contents before checkout.

Validation includes:

- Product existence.
- Product active status.
- Requested quantity.
- Current stock availability.
- Current product price.
- Applicable pricing information.
- Cart item validity.

## Request Body

The authenticated customer's active cart may be identified from the access token. A client-supplied customer ID must not be trusted as the authorization source.

## Response – Proposed

```json
{
  "success": true,
  "message": "Cart validation completed",
  "data": {
    "is_valid": true,
    "items": [
      {
        "product_id": "product-uuid",
        "quantity": 2,
        "is_available": true,
        "price_changed": false
      }
    ],
    "validation_errors": []
  }
}
```

This endpoint is a pre-check only. It does not guarantee that stock will remain available until checkout. Inventory reservation must occur through the checkout workflow.

# 10. Cart Summary API

## Endpoint

`GET /api/v1/cart/summary`

## Purpose

Retrieve a calculated cart summary.

Proposed response:

```json
{
  "success": true,
  "message": "Cart summary retrieved successfully",
  "data": {
    "item_count": 2,
    "subtotal": 3000.00,
    "currency": "INR",
    "pricing_status": "CURRENT"
  }
}
```

GST, shipping and coupon calculations must follow the approved Pricing and Promotion Service contracts. A cart summary is not a final order amount.

# 11. Authorization Rules

1. Customers must authenticate before accessing their carts.
2. Customers can access only their own cart.
3. Customers can modify only their own cart items.
4. Customer identifiers must be derived from trusted authentication context.
5. Internal service requests must be authenticated.

# 12. Error Handling

| HTTP Status | Scenario |
|---|---|
| 400 | Invalid cart operation |
| 401 | Authentication required |
| 403 | Cart ownership violation |
| 404 | Cart or item not found |
| 409 | Conflicting cart update |
| 422 | Invalid quantity or request |
| 503 | Catalog, Pricing or Inventory service unavailable |

# 13. Service Dependencies

| Service | Responsibility |
|---|---|
| Authentication | Customer identity |
| Catalog | Product details and product status |
| Pricing | Current price information |
| Inventory | Stock availability |
| Order | Checkout handoff, where required by the approved workflow |

Cart Service must not directly query the databases of these services.

# 14. API Testing Requirements

- Retrieve empty cart.
- Retrieve cart with multiple items.
- Add valid product.
- Add inactive product.
- Add non-existent product.
- Add zero or negative quantity.
- Add a product already present in the cart.
- Update item quantity.
- Update item beyond stock availability.
- Remove an item.
- Clear cart.
- Access another customer's cart item.
- Validate unavailable product.
- Validate changed product price.
- Simulate upstream service timeout.
- Test concurrent cart updates.

# 15. Conclusion

This document defines the proposed Shopping Cart API contracts for retrieving, adding, updating, removing and validating cart items.

**Document Status:** Draft for Review  
**Approval:** Pending