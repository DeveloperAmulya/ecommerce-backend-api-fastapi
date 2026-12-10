# API DESIGN AND CATALOGUE
## E-Commerce Backend API – Online Shopping Management System

| Document Information | Details |
|---|---|
| Document ID | EC-API-001 |
| Project ID | EC-001 |
| Version | 1.0 |
| Status | Revised Draft – Pending Review |
| Business Model | Single Vendor |
| Architecture | Microservices |
| Backend Framework | FastAPI |
| Validation | Pydantic v2 |
| Database | PostgreSQL |
| ORM | SQLAlchemy 2.x |
| Database Driver | Psycopg 3 |
| Migration Tool | Alembic |
| API Version | `/api/v1` |
| Currency | INR |
| Payment Provider | Razorpay Test Mode |
| Target Delivery | Local Development Demo – 31 December 2026 |

---

# 1. Purpose

This document defines the proposed REST API catalogue for the E-Commerce Backend API.

It identifies:

- API responsibilities for each business microservice.
- HTTP methods and endpoint paths.
- Customer, administrator and internal service access.
- API Gateway routing.
- Inter-service communication.
- Common API standards.
- Authentication, authorization and security requirements.
- Important business rules for critical workflows.

The catalogue is designed to support the project's approved requirements and existing microservices architecture.

The approved Epics, User Stories and Acceptance Criteria remain the authoritative functional baseline. This document does not modify them.

# 2. Project Architecture

The application follows a microservices architecture using a monorepo.

Each business microservice owns its business logic, APIs and database. Services communicate through documented REST APIs.

## 2.1 Business Microservices

| # | Microservice | Database | Responsibility |
|---|---|---|---|
| 1 | Authentication Service | `auth_db` | Authentication, credentials, JWT, roles and permissions |
| 2 | User Service | `user_db` | Customer profiles and addresses |
| 3 | Catalog Service | `catalog_db` | Products, categories, variants and images |
| 4 | Inventory Service | `inventory_db` | Stock, reservations and stock movements |
| 5 | Cart Service | `cart_db` | Shopping carts and cart items |
| 6 | Wishlist Service | `wishlist_db` | Wishlists and wishlist items |
| 7 | Pricing Service | `pricing_db` | Product prices, tax and shipping calculations |
| 8 | Promotion Service | `promotion_db` | Promotions, coupons and coupon usage |
| 9 | Order Service | `order_db` | Checkout, orders, order items and order lifecycle |
| 10 | Payment Service | `payment_db` | Payment attempts, Razorpay integration, refunds and reconciliation |
| 11 | Return Service | `return_db` | Return requests, approvals and return status |
| 12 | Review Service | `review_db` | Product reviews, ratings and moderation |
| 13 | Notification Service | `notification_db` | Customer notifications and delivery attempts |

## 2.2 Supporting Components

| Component | Technology | Responsibility |
|---|---|---|
| API Gateway | FastAPI | External API entry point, routing and gateway-level security |
| Admin Portal | Django | Internal administration interface |
| Database | PostgreSQL | Persistent service-owned data |
| Inter-service Client | HTTPX | Synchronous service-to-service HTTP communication |
| Containerization | Docker | Application containerization |
| Local Orchestration | Docker Compose | Local application execution |
| CI | Jenkins | Build and test automation |

The API Gateway and Django Admin Portal are supporting components, not additional business microservices.

# 3. Common API Standards

## 3.1 API Base Path

All external APIs use:

`/api/v1`

Examples:

- `/api/v1/auth/login`
- `/api/v1/users/me`
- `/api/v1/products`
- `/api/v1/orders`

The API Gateway routes requests to the appropriate business service.

Internal service endpoints should also use a consistent versioned API contract.

## 3.2 REST Naming Conventions

1. Use lowercase resource names.
2. Use plural nouns for collections.
3. Use resource identifiers for individual records.
4. Use HTTP methods to describe operations.
5. Avoid unnecessary action names in resource paths.
6. Use nested resources when a resource belongs to another resource.

Examples:

| Correct | Avoid |
|---|---|
| `GET /products` | `GET /getProducts` |
| `POST /products` | `POST /createProduct` |
| `GET /orders/{order_id}` | `GET /getOrder` |
| `DELETE /wishlists/{wishlist_id}/items/{item_id}` | `POST /removeWishlistItem` |

Explicit workflow actions such as `/cancel`, `/verify`, `/validate` and `/commit` are acceptable when they represent business operations rather than ordinary CRUD operations.

## 3.3 HTTP Methods

| Method | Usage |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute operations |
| PUT | Replace a resource or complete a replace-style update |
| PATCH | Partially update a resource |
| DELETE | Delete or deactivate a resource |

## 3.4 HTTP Status Codes

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Resource retrieved or updated |
| 201 | Created | Product or order created |
| 202 | Accepted | Asynchronous operation accepted |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid business request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate or invalid state transition |
| 422 | Unprocessable Entity | Request validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected application error |
| 503 | Service Unavailable | Required service temporarily unavailable |

## 3.5 Request and Response Standards

- Use JSON for request and response payloads.
- Use Pydantic v2 for request validation and response schemas.
- Use `snake_case` for JSON fields.
- Use appropriate date-time formats, preferably ISO 8601 with timezone information.
- Use decimal-compatible representations for monetary values.
- Do not expose database models directly as API responses.

Example success response:

```json
{
  "success": true,
  "message": "Product retrieved successfully",
  "data": {
    "product_id": "uuid",
    "product_name": "Sample Product",
    "sku": "SKU-001"
  }
}
```

Example error response:

```json
{
  "success": false,
  "message": "Product not found",
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "details": []
  }
}
```

The response envelope is a proposed common contract. Service-specific response schemas may contain additional fields where required.

## 3.6 Pagination, Filtering and Sorting

Collection endpoints should support pagination where appropriate.

Proposed parameters:

| Parameter | Purpose | Default |
|---|---|---|
| `page` | Page number | 1 |
| `page_size` | Records per page | 20 |
| `sort_by` | Supported sorting field | Endpoint-specific |
| `sort_order` | ASC or DESC | ASC |

Maximum page size: 100.

Filtering and sorting must be restricted to explicitly supported fields.

# 4. Authentication and Authorization Standards

## 4.1 Authentication

The Authentication Service is responsible for:

- Customer registration.
- Login and logout.
- Password management.
- Access-token generation.
- Refresh-token management.
- Session management.
- Role and permission management.

JWT-based authentication will be used.

## 4.2 Authorization

Authorization is enforced at both the API Gateway and the individual business service.

The system must support:

- Customer access.
- Administrator access.
- Permission-based administrative access.
- Authenticated internal service access.
- Resource ownership validation.

The API Gateway must not be the only authorization layer.

## 4.3 Access Labels Used in This Catalogue

| Label | Meaning |
|---|---|
| Public | No customer login required |
| Customer | Authenticated customer |
| Admin | Authorized administrator or staff |
| Internal | Authenticated service-to-service request |
| Provider | Verified external provider callback |

A customer must never access another customer's private records by changing a resource ID.

# 5. Authentication Service API Catalogue

**Database:** `auth_db`

**Responsibility:** Manage credentials, authentication, tokens, sessions, roles and permissions.

## 5.1 Authentication APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/auth/register` | Register customer credentials | Public |
| 2 | POST | `/auth/login` | Authenticate customer or administrator | Public |
| 3 | POST | `/auth/refresh` | Refresh access token | Refresh token |
| 4 | POST | `/auth/logout` | Revoke current session | Customer |
| 5 | POST | `/auth/logout-all` | Revoke all active sessions | Customer |
| 6 | GET | `/auth/me` | Get authenticated identity and access information | Customer/Admin |

## 5.2 Password Management APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 7 | POST | `/auth/forgot-password` | Request password recovery | Public |
| 8 | POST | `/auth/reset-password` | Reset password using a valid recovery token | Public |
| 9 | POST | `/auth/change-password` | Change authenticated user's password | Customer/Admin |

## 5.3 Role Management APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 10 | GET | `/auth/roles` | List roles | Admin |
| 11 | POST | `/auth/roles` | Create role | Authorized Admin |
| 12 | GET | `/auth/roles/{role_id}` | Get role details | Admin |
| 13 | PATCH | `/auth/roles/{role_id}` | Update role | Authorized Admin |
| 14 | DELETE | `/auth/roles/{role_id}` | Deactivate or delete role | Authorized Admin |
| 15 | POST | `/auth/users/{user_id}/roles` | Assign role to user | Authorized Admin |
| 16 | DELETE | `/auth/users/{user_id}/roles/{role_id}` | Remove role from user | Authorized Admin |

## 5.4 Permission and Session APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 17 | GET | `/auth/permissions` | List available permissions | Admin |
| 18 | GET | `/auth/roles/{role_id}/permissions` | Get permissions assigned to role | Admin |
| 19 | PUT | `/auth/roles/{role_id}/permissions` | Replace role permission assignments | Authorized Admin |
| 20 | GET | `/auth/sessions` | List active sessions | Customer/Admin |
| 21 | DELETE | `/auth/sessions/{session_id}` | Revoke a session | Customer/Admin |

Permission definitions should be controlled by the application rather than freely created by ordinary administrators.

**Total: 21 proposed endpoints.**

## 5.5 Important Rules

- Passwords must be stored as secure password hashes.
- Refresh tokens must be stored securely, preferably as hashes.
- Public registration must never permit self-assignment of administrator privileges.
- Authentication Service owns credentials and tokens.
- User Service owns customer profile information.
- `user_id` is a logical reference to User Service.

# 6. User Service API Catalogue

**Database:** `user_db`

**Responsibility:** Manage customer profiles, delivery addresses and address types.

## 6.1 Customer Profile APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | GET | `/users/me` | Get logged-in customer's profile | Customer |
| 2 | PATCH | `/users/me` | Update own profile | Customer |
| 3 | GET | `/users` | List customers | Admin |
| 4 | GET | `/users/{user_id}` | Get customer details | Admin |
| 5 | PATCH | `/users/{user_id}/status` | Activate or deactivate customer account | Authorized Admin |

## 6.2 Address Management APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | POST | `/users/me/addresses` | Add delivery address | Customer |
| 7 | GET | `/users/me/addresses` | List own addresses | Customer |
| 8 | GET | `/users/me/addresses/{address_id}` | Get address details | Customer |
| 9 | PATCH | `/users/me/addresses/{address_id}` | Update address | Customer |
| 10 | DELETE | `/users/me/addresses/{address_id}` | Delete address | Customer |
| 11 | PATCH | `/users/me/addresses/{address_id}/default` | Set default address | Customer |

## 6.3 Address Type APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 12 | GET | `/address-types` | List address types | Customer/Admin |
| 13 | POST | `/address-types` | Create address type | Admin |
| 14 | PATCH | `/address-types/{address_type_id}` | Update address type | Admin |
| 15 | DELETE | `/address-types/{address_type_id}` | Deactivate address type | Admin |

**Total: 15 proposed endpoints.**

## 6.4 Important Rules

- User Service owns customer profile and address information.
- Authentication Service owns passwords and authentication credentials.
- Customer identity must come from the validated authentication context.
- Customers can access only their own profiles and addresses.
- Order Service must retain an address snapshot when an order is created.
- Address type values should be controlled by authorized administrators.

# 7. Catalog Service API Catalogue

**Database:** `catalog_db`

**Responsibility:** Manage categories, products, product variants and product images.

Category management is included within Catalog Service. A separate Category Service is not required.

## 7.1 Category APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | GET | `/categories` | List active categories | Public |
| 2 | POST | `/categories` | Create category | Admin |
| 3 | GET | `/categories/{category_id}` | Get category details | Public |
| 4 | PATCH | `/categories/{category_id}` | Update category | Admin |
| 5 | DELETE | `/categories/{category_id}` | Deactivate category | Admin |

## 7.2 Product APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | GET | `/products` | List and search products | Public |
| 7 | POST | `/products` | Create product | Admin |
| 8 | GET | `/products/{product_id}` | Get product details | Public |
| 9 | PATCH | `/products/{product_id}` | Update product information | Admin |
| 10 | DELETE | `/products/{product_id}` | Deactivate product | Admin |

Product listing should support approved filtering requirements such as category, product status and search terms.

## 7.3 Product Image APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 11 | GET | `/products/{product_id}/images` | List product images | Public |
| 12 | POST | `/products/{product_id}/images` | Add product image | Admin |
| 13 | PATCH | `/products/{product_id}/images/{image_id}` | Update image details | Admin |
| 14 | DELETE | `/products/{product_id}/images/{image_id}` | Remove product image | Admin |

## 7.4 Product Variant APIs

These endpoints are included because product variants are part of the project scope.

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 15 | GET | `/products/{product_id}/variants` | List product variants | Public |
| 16 | POST | `/products/{product_id}/variants` | Create product variant | Admin |
| 17 | GET | `/products/{product_id}/variants/{variant_id}` | Get variant details | Public |
| 18 | PATCH | `/products/{product_id}/variants/{variant_id}` | Update variant | Admin |
| 19 | DELETE | `/products/{product_id}/variants/{variant_id}` | Deactivate variant | Admin |

**Total: 19 proposed endpoints.**

## 7.5 Important Rules

- Catalog Service owns product and category information.
- Product SKU must be unique.
- Product prices belong to Pricing Service.
- Stock quantities belong to Inventory Service.
- Product and variant IDs used by other services are logical references.
- Product images should use a controlled storage approach.
- Product variants must be supported according to the approved variant requirements.

# 8. Inventory Service API Catalogue

**Database:** `inventory_db`

**Responsibility:** Manage stock, stock reservations, stock adjustments and stock movements.

## 8.1 Inventory APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | GET | `/inventory` | List inventory records | Admin |
| 2 | POST | `/inventory` | Create inventory record | Admin |
| 3 | GET | `/inventory/{product_id}` | Get product inventory | Admin |
| 4 | PATCH | `/inventory/{product_id}` | Update permitted inventory settings | Admin |
| 5 | GET | `/inventory/{product_id}/availability` | Check product availability | Internal/Public through Gateway |

## 8.2 Stock Reservation APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | POST | `/reservations` | Reserve stock for checkout | Internal |
| 7 | GET | `/reservations/{reservation_id}` | Get reservation details | Internal/Admin |
| 8 | POST | `/reservations/{reservation_id}/commit` | Commit reservation after successful order processing | Internal |
| 9 | POST | `/reservations/{reservation_id}/release` | Release reserved stock | Internal |
| 10 | GET | `/orders/{order_id}/reservations` | Retrieve order reservations | Internal/Admin |

## 8.3 Stock Movement APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 11 | GET | `/inventory/{product_id}/movements` | View stock movement history | Admin |
| 12 | POST | `/inventory/{product_id}/adjustments` | Record authorized stock adjustment | Admin |

**Total: 12 proposed endpoints.**

## 8.4 Important Rules

- Inventory Service owns stock quantities and reservations.
- Catalog Service owns product information.
- Order Service owns order lifecycle.
- `product_id` and `order_id` are logical references.
- Stock reservation and release must be transaction-safe.
- Concurrent requests must not oversell stock.
- Cart availability checks are advisory; checkout must perform authoritative reservation.
- Every manual adjustment must create a stock movement record.
- Reservation operations must be idempotent.

The final inventory data model must explicitly define how on-hand, reserved and available quantities are represented. Available quantity should not be maintained redundantly without a clear consistency rule.

# 9. Cart Service API Catalogue

**Database:** `cart_db`

**Responsibility:** Manage active shopping carts and cart items.

The proposed design uses one active cart per customer unless the approved requirements specify otherwise.

## 9.1 Cart APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | GET | `/cart/me` | Retrieve customer's active cart | Customer |
| 2 | DELETE | `/cart/me` | Clear active cart | Customer |

## 9.2 Cart Item APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 3 | POST | `/cart/items` | Add a product to cart | Customer |
| 4 | GET | `/cart/items` | List cart items | Customer |
| 5 | PATCH | `/cart/items/{item_id}` | Update item quantity | Customer |
| 6 | DELETE | `/cart/items/{item_id}` | Remove item from cart | Customer |

**Total: 6 proposed endpoints.**

## 9.3 Important Rules

- Cart Service owns cart records and cart items.
- `user_id` and `product_id` are logical references.
- Customer identity must come from the authenticated token.
- Quantity must be greater than zero.
- A unique constraint on `(cart_id, product_id)` should prevent duplicate product rows.
- Cart Service must not own product prices or stock quantities.
- Current prices and availability must be checked during checkout.
- The cart must not be treated as a confirmed order.

# 10. Wishlist Service API Catalogue

**Database:** `wishlist_db`

**Responsibility:** Manage customer wishlists and wishlist items.

## 10.1 Wishlist APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/wishlists` | Create wishlist | Customer |
| 2 | GET | `/wishlists` | List customer's wishlists | Customer |
| 3 | GET | `/wishlists/{wishlist_id}` | Get wishlist details | Customer |
| 4 | PATCH | `/wishlists/{wishlist_id}` | Update wishlist details | Customer |
| 5 | DELETE | `/wishlists/{wishlist_id}` | Delete wishlist | Customer |

## 10.2 Wishlist Item APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | POST | `/wishlists/{wishlist_id}/items` | Add product to wishlist | Customer |
| 7 | GET | `/wishlists/{wishlist_id}/items` | List wishlist items | Customer |
| 8 | DELETE | `/wishlists/{wishlist_id}/items/{item_id}` | Remove wishlist item | Customer |
| 9 | POST | `/wishlists/{wishlist_id}/items/{item_id}/move-to-cart` | Move wishlist product to cart | Customer |

**Total: 9 proposed endpoints.**

## 10.3 Important Rules

- Wishlist Service owns wishlist data.
- `user_id` and `product_id` are logical references.
- Wishlist items do not reserve inventory.
- A unique constraint on `(wishlist_id, product_id)` should prevent duplicates.
- The move-to-cart operation must call Cart Service through its API.
- The operation must not directly write to `cart_db`.
- Customers can access only their own wishlists.

# 11. Pricing Service API Catalogue

**Database:** `pricing_db`

**Responsibility:** Manage selling prices, price history, tax calculations and shipping calculations.

Pricing Service covers the Pricing, Tax and Shipping business capability. A separate Tax Service or Shipping Service is not introduced in the initial architecture.

## 11.1 Product Pricing APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | GET | `/products/{product_id}/price` | Get current product price | Public |
| 2 | POST | `/products/{product_id}/price` | Create product price | Admin |
| 3 | PATCH | `/products/{product_id}/price` | Update product price | Admin |
| 4 | DELETE | `/products/{product_id}/price` | Deactivate price | Admin |
| 5 | POST | `/products/prices/quote` | Retrieve prices for multiple products | Internal |

## 11.2 Price History APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | GET | `/products/{product_id}/price-history` | Retrieve price history | Admin |
| 7 | GET | `/products/{product_id}/price-history/{history_id}` | Retrieve a history record | Admin |

## 11.3 Tax APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 8 | POST | `/tax/quote` | Calculate applicable tax for checkout | Internal |
| 9 | GET | `/tax/rules` | List configured tax rules | Admin |
| 10 | POST | `/tax/rules` | Create tax rule | Authorized Admin |
| 11 | PATCH | `/tax/rules/{tax_rule_id}` | Update tax rule | Authorized Admin |
| 12 | DELETE | `/tax/rules/{tax_rule_id}` | Deactivate tax rule | Authorized Admin |

## 11.4 Shipping APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 13 | POST | `/shipping/quote` | Calculate shipping charge | Internal |
| 14 | GET | `/shipping/rules` | List shipping rules | Admin |
| 15 | POST | `/shipping/rules` | Create shipping rule | Authorized Admin |
| 16 | PATCH | `/shipping/rules/{shipping_rule_id}` | Update shipping rule | Authorized Admin |
| 17 | DELETE | `/shipping/rules/{shipping_rule_id}` | Deactivate shipping rule | Authorized Admin |

**Total: 17 proposed endpoints.**

## 11.5 Important Rules

- Pricing Service owns selling prices, tax rules and shipping calculation rules.
- Catalog Service owns product identity and product details.
- Order Service owns the final order total and stores the price, tax and shipping snapshots used at checkout.
- Monetary values must use fixed-precision decimal handling.
- Tax rates and shipping charges must follow approved business rules.
- Actual GST rates, product tax classifications and free-shipping thresholds must be confirmed before implementation.
- Shipping quote calculation must not itself create a shipment.
- The initial shipping provider may be a simulator if that is the selected local-demo approach.

# 12. Promotion Service API Catalogue

**Database:** `promotion_db`

**Responsibility:** Manage promotions, coupon codes, validation and coupon usage.

## 12.1 Promotion APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/promotions` | Create promotion | Admin |
| 2 | GET | `/promotions` | List promotions | Admin |
| 3 | GET | `/promotions/{promotion_id}` | Get promotion details | Admin/Public where applicable |
| 4 | PATCH | `/promotions/{promotion_id}` | Update promotion | Admin |
| 5 | DELETE | `/promotions/{promotion_id}` | Deactivate promotion | Admin |

## 12.2 Coupon APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 6 | POST | `/coupons` | Create coupon | Admin |
| 7 | GET | `/coupons` | List coupons | Admin |
| 8 | GET | `/coupons/{coupon_id}` | Get coupon details | Admin |
| 9 | PATCH | `/coupons/{coupon_id}` | Update coupon | Admin |
| 10 | DELETE | `/coupons/{coupon_id}` | Deactivate coupon | Admin |
| 11 | POST | `/coupons/validate` | Validate coupon eligibility | Customer/Internal |

## 12.3 Coupon Usage APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 12 | POST | `/coupons/{coupon_id}/usages` | Record confirmed coupon redemption | Internal |
| 13 | GET | `/coupons/{coupon_id}/usages` | View coupon usage history | Admin |
| 14 | GET | `/users/me/coupon-usages` | View customer's coupon usage | Customer |

**Total: 14 proposed endpoints.**

## 12.4 Important Rules

- Promotion Service owns promotions, coupons and usage records.
- `user_id` and `order_id` are logical references.
- Coupon codes must be unique.
- Coupon validation must check dates, active status, usage limits and minimum order requirements.
- Validation does not mean that a coupon has been redeemed.
- Redemption must be recorded at the correct successful order-processing stage.
- Concurrent coupon usage must not exceed configured limits.
- Order Service owns the final payable amount and stores the applied discount snapshot.

# 13. Order Service API Catalogue

**Database:** `order_db`

**Responsibility:** Manage checkout, orders, order items, order status and order history.

## 13.1 Order APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/orders` | Create order through checkout | Customer |
| 2 | GET | `/orders` | List orders | Admin |
| 3 | GET | `/orders/me` | List logged-in customer's orders | Customer |
| 4 | GET | `/orders/{order_id}` | Get order details | Customer/Admin |
| 5 | POST | `/orders/{order_id}/cancel` | Request order cancellation | Customer |
| 6 | PATCH | `/orders/{order_id}/status` | Update order status according to allowed transitions | Admin/Internal |

## 13.2 Order Item APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 7 | GET | `/orders/{order_id}/items` | List order items | Customer/Admin |
| 8 | GET | `/orders/{order_id}/items/{item_id}` | Get order item details | Customer/Admin |

## 13.3 Order History and Tracking APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 9 | GET | `/orders/{order_id}/status-history` | View order status history | Customer/Admin |
| 10 | GET | `/orders/{order_id}/tracking` | Retrieve available shipment tracking information | Customer/Admin |

**Total: 10 proposed endpoints.**

## 13.4 Important Rules

- Order Service owns order records and order lifecycle.
- Payment Service owns payment transactions.
- Inventory Service owns stock reservations.
- Promotion Service owns coupon usage.
- Pricing Service calculates price, tax and shipping quotes.
- External service IDs are logical references, not cross-service foreign keys.
- Order items must preserve product name, SKU, unit price and quantity snapshots.
- The delivery address must be stored as an order snapshot.
- Order creation must support idempotency.
- Customers can view only their own orders.
- Customers cannot directly set arbitrary order statuses.
- Cancellation must follow the approved order state and payment rules.
- The order workflow must handle partial failures across services.

# 14. Payment Service API Catalogue

**Database:** `payment_db`

**Responsibility:** Manage Razorpay integration, payment attempts, payment verification, refunds, provider events, reconciliation and audit records.

**Provider:** Razorpay Standard Checkout  
**Environment:** Test Mode  
**Currency:** INR  
**Supported Payment Methods:** Credit Card and Debit Card

## 14.1 Payment APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/orders/{order_id}/payments` | Initiate payment for an order | Customer |
| 2 | POST | `/payments/verify` | Verify payment response and provider status | Customer/Internal |
| 3 | GET | `/payments/{payment_id}` | Retrieve payment details | Customer/Admin |
| 4 | GET | `/payments` | List payments | Admin |
| 5 | GET | `/orders/{order_id}/payments` | Retrieve order payment history | Customer/Admin |
| 6 | POST | `/webhooks/razorpay` | Receive Razorpay webhook events | Provider |

## 14.2 Payment Attempt APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 7 | GET | `/payments/{payment_id}/attempts` | List payment attempts | Customer/Admin |
| 8 | GET | `/payments/{payment_id}/attempts/{attempt_id}` | Get attempt details | Customer/Admin |

## 14.3 Refund APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 9 | POST | `/payments/{payment_id}/refunds` | Initiate an authorized refund | Admin/Internal |
| 10 | GET | `/refunds/{refund_id}` | Get refund details | Customer/Admin |
| 11 | GET | `/payments/{payment_id}/refunds` | List payment refunds | Customer/Admin |
| 12 | PATCH | `/refunds/{refund_id}/approval` | Approve or reject an eligible refund request | Authorized Admin |

## 14.4 Reconciliation and Audit APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 13 | POST | `/reconciliations` | Trigger controlled reconciliation | Authorized Admin/Internal |
| 14 | GET | `/reconciliations` | List reconciliation runs | Admin |
| 15 | GET | `/reconciliations/{reconciliation_id}` | Get reconciliation details | Admin |
| 16 | GET | `/payments/{payment_id}/audit-history` | View payment audit history | Admin |

Automated reconciliation must also run through a controlled background process. The manual trigger endpoint is for authorized operational use, not the only way reconciliation occurs.

**Total: 16 proposed endpoints.**

## 14.5 Mandatory Payment Business Rules

| Rule | Project Decision |
|---|---|
| Payment provider | Razorpay |
| Integration | Standard Checkout |
| Environment | Test Mode |
| Currency | INR |
| Supported methods | Credit Card and Debit Card |
| Capture | Automatic capture, subject to provider configuration verification |
| Maximum attempts | 3 per internal order |
| Payment completion window | 15 minutes |
| Late successful payment | Automatic full refund |
| Duplicate successful captures | Refund additional captures |
| Full refund | Supported |
| Partial refund | Requires meaningful reason and administrator approval |
| Webhook security | Signature verification |
| Webhook duplication | Idempotent event processing |
| Reconciliation | Every 15 minutes |
| Payment credentials | Never store raw card data, CVV, PIN or OTP |
| Live payments | Excluded from initial demonstration |

## 14.6 Important Payment Rules

1. Backend-created Razorpay Orders are required before checkout.
2. The backend must verify payment signatures and authoritative provider status.
3. A frontend success response alone must never confirm an order.
4. Payment amount and currency must be checked against the internal order.
5. Every payment attempt must have an internal record.
6. A maximum of three actual payment attempts is permitted per order.
7. The 15-minute payment window begins when the internal order enters `PENDING_PAYMENT`.
8. An uncertain payment result must be reconciled before another unsafe attempt is allowed.
9. Provider timeouts must not automatically be treated as failed payments.
10. Duplicate webhook events must not cause duplicate order confirmation.
11. Payment status and order status must remain separate lifecycles.
12. Late captures after order expiry must follow the automatic refund rule.
13. Refund operations must use idempotency keys.
14. Refund totals must never exceed the captured amount.
15. Full and partial refunds must retain their own status and audit history.
16. The local demonstration must use Razorpay Test Mode or a controlled mock.

# 15. Return Service API Catalogue

**Database:** `return_db`

**Responsibility:** Manage return requests, return items, approvals, inspection and return status history.

## 15.1 Return APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/returns` | Create customer return request | Customer |
| 2 | GET | `/returns/me` | List customer's returns | Customer |
| 3 | GET | `/returns` | List return requests | Admin |
| 4 | GET | `/returns/{return_id}` | Get return details | Customer/Admin |
| 5 | POST | `/returns/{return_id}/cancel` | Cancel eligible return request | Customer |
| 6 | PATCH | `/returns/{return_id}/status` | Update return status | Admin/Internal |

## 15.2 Return Item APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 7 | GET | `/returns/{return_id}/items` | List return items | Customer/Admin |
| 8 | GET | `/returns/{return_id}/items/{item_id}` | Get return item details | Customer/Admin |

## 15.3 Return History APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 9 | GET | `/returns/{return_id}/status-history` | View return status history | Customer/Admin |

**Total: 9 proposed endpoints.**

## 15.4 Important Rules

- Return Service owns return workflow and return records.
- Order Service owns original order information.
- Payment Service owns refund transactions.
- `order_id`, `order_item_id`, `product_id` and `user_id` are logical references.
- Returned quantity must not exceed eligible purchased quantity.
- Return eligibility must follow the approved return-window and condition rules.
- Return approval does not automatically mean a refund succeeded.
- Refund initiation must be coordinated with Payment Service.
- Refund results must be reconciled with the Return workflow.
- Customer ownership checks are mandatory.

# 16. Review Service API Catalogue

**Database:** `review_db`

**Responsibility:** Manage product reviews, ratings and moderation.

## 16.1 Product Review APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/products/{product_id}/reviews` | Submit product review | Customer |
| 2 | GET | `/products/{product_id}/reviews` | List approved product reviews | Public |
| 3 | GET | `/reviews/me` | List customer's reviews | Customer |
| 4 | GET | `/reviews/{review_id}` | Get review details | Public/Owner/Admin |
| 5 | PATCH | `/reviews/{review_id}` | Update own review | Customer |
| 6 | DELETE | `/reviews/{review_id}` | Delete own review | Customer |
| 7 | PATCH | `/reviews/{review_id}/status` | Moderate review | Admin |

## 16.2 Review History and Summary APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 8 | GET | `/reviews/{review_id}/status-history` | View moderation history | Admin |
| 9 | GET | `/products/{product_id}/rating-summary` | Retrieve product rating summary | Public |

**Total: 9 proposed endpoints.**

## 16.3 Important Rules

- Review Service owns reviews, ratings and moderation history.
- Catalog Service owns product information.
- `product_id`, `user_id` and `order_item_id` are logical references.
- Ratings must be between 1 and 5.
- Customers may modify only their own reviews.
- Public users can view only reviews that are approved for publication.
- Verified-purchase eligibility must be checked through Order Service if required by the approved stories.
- Review uniqueness rules must follow the approved business requirements.

# 17. Notification Service API Catalogue

**Database:** `notification_db`

**Responsibility:** Manage customer notifications and delivery attempts.

## 17.1 Notification APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 1 | POST | `/notifications` | Create and process notification | Internal |
| 2 | GET | `/notifications/me` | List customer's notifications | Customer |
| 3 | GET | `/notifications/{notification_id}` | Get notification details | Customer/Admin |
| 4 | PATCH | `/notifications/{notification_id}/read` | Mark notification as read | Customer |
| 5 | PATCH | `/notifications/read-all` | Mark all notifications as read | Customer |
| 6 | GET | `/notifications` | List notifications | Admin |

## 17.2 Delivery Attempt APIs

| # | Method | Endpoint | Purpose | Access |
|---|---|---|---|---|
| 7 | GET | `/notifications/{notification_id}/attempts` | List delivery attempts | Admin |
| 8 | GET | `/notifications/{notification_id}/attempts/{attempt_id}` | Get delivery attempt details | Admin |
| 9 | POST | `/notifications/{notification_id}/retry` | Retry failed delivery | Admin/Internal |

**Total: 9 proposed endpoints.**

## 17.3 Important Rules

- Notification Service owns notification records and delivery attempts.
- Order, Payment, Return and Authentication Services may request notifications.
- Email and SMS providers are external integrations, not business microservices.
- Duplicate business events must not produce duplicate notifications.
- Failed deliveries should support controlled retries.
- Customer notification access must enforce ownership.
- Sensitive payment information must never be included in notification content.
- The initial local demo should use an email testing provider rather than real customer email delivery.

# 18. Admin Dashboard and Reporting API Approach

The project includes Admin Dashboard and Reporting functionality.

However, the current architecture does not require a separate Reporting microservice or reporting database.

## 18.1 Reporting Responsibilities

The Django Admin Portal will present administrative views by consuming protected APIs from the relevant services.

| Report | Source Service |
|---|---|
| Customer report | User Service |
| Product and category report | Catalog Service |
| Inventory report | Inventory Service |
| Cart-related report | Cart Service, where required |
| Order report | Order Service |
| Payment report | Payment Service |
| Refund report | Payment and Return Services |
| Coupon usage report | Promotion Service |
| Review report | Review Service |

## 18.2 Reporting Design Rules

- Django must not directly query business service databases.
- Reporting data must be retrieved through protected service APIs.
- The Admin Portal may combine read-only results from multiple services.
- Cross-service aggregation must not bypass database ownership.
- A dedicated Reporting Service or read model may be considered later if performance or reporting complexity requires it.

No additional business microservice is introduced for reporting in the initial design.

# 19. API Gateway Responsibilities

The API Gateway is the common external entry point.

It is implemented using FastAPI.

## 19.1 Gateway Responsibilities

1. Route external requests to the appropriate microservice.
2. Apply gateway-level authentication checks.
3. Apply rate limiting where configured.
4. Validate common request metadata.
5. Propagate correlation IDs.
6. Apply consistent external error handling.
7. Enforce allowed CORS origins.
8. Maintain request logging without exposing sensitive data.
9. Route administrative requests to protected backend APIs.

## 19.2 Gateway Routing Overview

| External Route | Target Service |
|---|---|
| `/api/v1/auth/*` | Authentication Service |
| `/api/v1/users/*` | User Service |
| `/api/v1/categories/*` | Catalog Service |
| `/api/v1/products/*` | Catalog Service |
| `/api/v1/inventory/*` | Inventory Service |
| `/api/v1/reservations/*` | Inventory Service |
| `/api/v1/cart/*` | Cart Service |
| `/api/v1/wishlists/*` | Wishlist Service |
| `/api/v1/tax/*` | Pricing Service |
| `/api/v1/shipping/*` | Pricing Service |
| `/api/v1/promotions/*` | Promotion Service |
| `/api/v1/coupons/*` | Promotion Service |
| `/api/v1/orders/*` | Order Service |
| `/api/v1/payments/*` | Payment Service |
| `/api/v1/refunds/*` | Payment Service |
| `/api/v1/returns/*` | Return Service |
| `/api/v1/reviews/*` | Review Service |
| `/api/v1/notifications/*` | Notification Service |

Provider webhook routes must be configured to reach Payment Service securely, with signature verification performed by Payment Service.

# 20. Inter-Service Communication

The initial architecture uses synchronous REST communication over HTTP.

HTTPX will be used for service-to-service HTTP requests.

## 20.1 Service Interaction Matrix

| Calling Service | Target Service | Purpose |
|---|---|---|
| API Gateway | All business services | Route requests |
| User Service | Authentication Service | Validate identity where required |
| Catalog Service | Pricing Service | Retrieve current price where required |
| Catalog Service | Inventory Service | Retrieve availability where required |
| Cart Service | Catalog Service | Validate product information |
| Wishlist Service | Cart Service | Move wishlist item to cart |
| Wishlist Service | Catalog Service | Validate product information |
| Order Service | Cart Service | Retrieve checkout cart |
| Order Service | Catalog Service | Validate product information |
| Order Service | Pricing Service | Retrieve price, tax and shipping quotes |
| Order Service | Promotion Service | Validate and record coupon usage |
| Order Service | Inventory Service | Reserve, commit or release stock |
| Order Service | Payment Service | Initiate and retrieve payment status |
| Payment Service | Order Service | Report verified payment result |
| Return Service | Order Service | Validate original order and eligible items |
| Return Service | Payment Service | Initiate or retrieve refund status |
| Review Service | Order Service | Verify purchase eligibility where required |
| Business Services | Notification Service | Request notifications |
| Django Admin Portal | API Gateway | Access protected administrative operations |

This matrix identifies expected interactions. Exact calls must be finalized in the relevant sequence diagrams and service contracts.

## 20.2 Communication Rules

- Every service must have explicit connection timeouts.
- Retries must be limited to safe and eligible operations.
- Non-idempotent operations must not be blindly retried.
- Service-to-service requests must be authenticated.
- Correlation IDs must be propagated across requests.
- Services must return documented error responses.
- No service may directly read or write another service's database.
- No service may unilaterally modify another service's business state.

# 21. Critical Workflow API Coordination

## 21.1 Customer Checkout

The checkout workflow involves:

1. Cart Service – retrieve cart.
2. Catalog Service – validate product information.
3. Pricing Service – calculate current prices.
4. Promotion Service – validate applicable coupon.
5. User Service – validate delivery address.
6. Inventory Service – reserve stock.
7. Order Service – create internal order.
8. Payment Service – initiate payment.

Order Service coordinates the workflow and maintains its own order lifecycle.

## 21.2 Payment Confirmation

1. Payment Service initiates Razorpay checkout.
2. Customer completes payment using Test Mode.
3. Backend verifies payment signature and authoritative payment status.
4. Payment Service records the verified result.
5. Order Service receives the payment result.
6. Order Service confirms the order only after successful payment verification.
7. Inventory Service commits the stock reservation.
8. Notification Service processes the order confirmation notification.

The workflow must be persisted and recoverable. It must not depend on one database transaction spanning multiple services.

## 21.3 Order Cancellation

1. Customer requests cancellation through Order Service.
2. Order Service validates whether cancellation is permitted.
3. Inventory Service releases eligible reservations.
4. Payment Service handles refunds when required.
5. Order Service updates its lifecycle state after the required outcomes are established.
6. Notification Service sends the relevant notification.

## 21.4 Return and Refund

1. Customer creates return request through Return Service.
2. Return Service validates order eligibility through Order Service.
3. Administrator reviews the return.
4. Return Service records the approval and inspection outcome.
5. Payment Service initiates the applicable refund.
6. Payment Service records the provider result.
7. Return Service updates its return workflow.
8. Notification Service sends the result to the customer.

# 22. API Security Requirements

The following controls apply across the system.

| Security Area | Requirement |
|---|---|
| Authentication | JWT-based authentication |
| Passwords | Secure password hashing |
| Authorization | Role-based and permission-based checks |
| Ownership | Enforce resource ownership |
| Service Communication | Authenticated internal requests |
| Database | Service-specific credentials and least privilege |
| Validation | Pydantic v2 request validation |
| SQL Security | SQLAlchemy parameterized operations |
| Secrets | Environment-based configuration |
| CORS | Explicit allowed origins |
| Rate Limiting | Apply suitable limits to sensitive endpoints |
| Webhooks | Verify provider signatures |
| Logging | Never log secrets or sensitive payment credentials |
| Audit | Record sensitive administrative and financial operations |
| Error Handling | Do not expose stack traces or internal secrets |

## 22.1 Sensitive Payment Data

The application must never store:

- Raw card numbers.
- CVV values.
- Card PINs.
- OTPs.
- Payment authentication secrets.

Payment operations must use Razorpay Test Mode or a controlled mock for the initial demonstration.

# 23. Common API Operational Endpoints

Each FastAPI application should expose operational endpoints suitable for local execution and validation.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/health` | Basic process health | Internal/Local |
| GET | `/ready` | Check readiness and required dependencies | Internal/Local |

These are operational endpoints, not business APIs.

The readiness endpoint must check the dependencies required for the service to accept work. A running process alone does not prove readiness.

# 24. API Documentation and Testing

## 24.1 API Documentation

FastAPI OpenAPI documentation should be available for each service.

Documentation must include:

- Endpoint path.
- HTTP method.
- Purpose.
- Request schema.
- Response schema.
- Authentication requirements.
- Authorization requirements.
- Expected status codes.
- Error responses.
- Example requests and responses.

## 24.2 API Testing

The following tools are part of the project stack:

| Tool | Purpose |
|---|---|
| Pytest | Automated tests |
| HTTPX | API and service integration tests |
| Postman | Manual API validation |
| FastAPI OpenAPI | API contract inspection |

## 24.3 Required Testing Categories

1. Successful API operations.
2. Request validation failures.
3. Authentication failures.
4. Authorization failures.
5. Customer ownership violations.
6. Duplicate requests and idempotency.
7. Database transaction behavior.
8. Cross-service communication failures.
9. Inventory concurrency.
10. Coupon usage concurrency.
11. Payment success and failure.
12. Refund processing.
13. Webhook duplication and signature validation.
14. Order cancellation.
15. Return processing.
16. Notification retry behavior.
17. Regression testing.

# 25. API Catalogue Summary

| # | Service | Database | Proposed Endpoint Count |
|---|---|---|---:|
| 1 | Authentication | `auth_db` | 21 |
| 2 | User | `user_db` | 15 |
| 3 | Catalog | `catalog_db` | 19 |
| 4 | Inventory | `inventory_db` | 12 |
| 5 | Cart | `cart_db` | 6 |
| 6 | Wishlist | `wishlist_db` | 9 |
| 7 | Pricing | `pricing_db` | 17 |
| 8 | Promotion | `promotion_db` | 14 |
| 9 | Order | `order_db` | 10 |
| 10 | Payment | `payment_db` | 16 |
| 11 | Return | `return_db` | 9 |
| 12 | Review | `review_db` | 9 |
| 13 | Notification | `notification_db` | 9 |
| | **Total** | **13 databases** | **166** |

The count represents proposed endpoint definitions, not a frozen implementation commitment. Optional behavior, exact request fields, response fields and endpoint inclusion must be verified against the approved User Stories and Acceptance Criteria.

# 26. Scope Boundaries and Design Decisions

The following decisions apply to this API catalogue:

1. The architecture uses 13 business microservices.
2. Category functionality belongs to Catalog Service.
3. Tax and Shipping calculations belong to Pricing Service initially.
4. API Gateway is an infrastructure component, not a business microservice.
5. Django Admin Portal consumes protected APIs and does not access service databases directly.
6. Reporting is initially composed from protected service APIs; no dedicated Reporting Service is mandatory.
7. Service communication uses synchronous HTTP initially.
8. A message broker is not mandatory for the initial implementation.
9. Each business service owns its data and migrations.
10. External IDs are logical references; there are no cross-service database foreign keys.
11. Razorpay Test Mode is used for payment demonstration.
12. Production deployment and live payment processing are excluded from the initial delivery.

# 27. Open Design Decisions

The following details require confirmation during detailed design without modifying approved user stories:

| # | Decision | Required Clarification |
|---|---|---|
| 1 | Inventory quantity model | Confirm on-hand, reserved and available quantity semantics |
| 2 | Cart policy | Confirm one active cart per customer |
| 3 | Wishlist policy | Confirm one or multiple named wishlists |
| 4 | Product variants | Confirm required variant attributes and SKU behavior |
| 5 | Address rules | Confirm default-address constraints |
| 6 | Tax calculation | Confirm GST rules and product tax classifications |
| 7 | Shipping calculation | Confirm shipping rules, thresholds and simulator/provider |
| 8 | Order workflow | Finalize order states and cancellation transitions |
| 9 | Inventory reservation | Confirm reservation expiry and release policy |
| 10 | Payment workflow | Confirm detailed payment and order state transitions |
| 11 | Return eligibility | Confirm return-window duration and inspection rules |
| 12 | Review eligibility | Confirm verified-purchase rules |
| 13 | Notification provider | Confirm local email testing provider |
| 14 | Reporting | Confirm exact reports and filters required for the demo |

# 28. Document Review and Approval

This document is ready for review when:

- All 13 service responsibilities are understood.
- API paths and HTTP methods are reviewed.
- API access permissions are validated.
- Service ownership boundaries are consistent.
- Inter-service dependencies are reviewed.
- Checkout, payment, cancellation, return and refund workflows are reviewed.
- Tax and shipping API requirements are validated.
- All endpoints are mapped to the approved User Stories and Acceptance Criteria.
- Open design decisions are resolved or formally deferred.
- Security and testing requirements are accepted.

| Approval Information | Details |
|---|---|
| Prepared By | Project Development Team |
| Reviewed By | Pending |
| Approved By | Pending |
| Approval Date | Pending |
| Final Version | Pending |

**Change Control:** Any change affecting approved requirements, User Story IDs, Acceptance Criteria or architecture decisions must follow the project's formal change-control process.

---

**End of Document**

**Document ID:** EC-API-001  
**Project:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.0 – Revised Draft for Review