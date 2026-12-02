# Sequence Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-SD-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices  
**API Version:** `/api/v1/`  
**Currency:** INR  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to describe the interactions between system components through UML Sequence Diagrams.

Sequence diagrams represent the order of messages exchanged between actors, the API Gateway, backend microservices, databases, and external integrations.

These diagrams help developers understand the execution flow of business operations before implementation.

## 1.2 Scope

This document covers the following workflows:

1. Customer Registration
2. Customer Login
3. Product Browsing
4. Product Search
5. Add Product to Cart
6. Update Cart Quantity
7. Add Product to Wishlist
8. Checkout and Order Creation
9. Payment Initiation
10. Successful Payment
11. Failed or Expired Payment
12. Payment Webhook Processing
13. Order Cancellation
14. Coupon Application
15. Product Review Submission
16. Return Request
17. Refund Processing
18. Admin Product Management
19. Inventory Management
20. Order Notification

## 1.3 Architecture Components

The diagrams use the following participants:

- Customer
- Administrator
- Customer Web Application
- API Gateway
- Authentication Service
- User Service
- Product Catalog Service
- Category Service
- Inventory Service
- Cart Service
- Wishlist Service
- Order Service
- Payment Service
- Pricing Service
- Promotion Service
- Review Service
- Return Service
- Notification Service
- Django Admin Portal
- PostgreSQL Databases
- Razorpay
- Email Provider

---

# 2. Customer Registration Sequence Diagram

## 2.1 Description

This workflow describes how a new customer registers an account.

### Sequence Flow

1. Customer submits registration details.
2. API Gateway forwards the request to Authentication Service.
3. Authentication Service validates the registration data.
4. Authentication Service checks whether the email already exists.
5. If the email is available, the password is securely hashed.
6. Authentication Service coordinates customer account creation with User Service.
7. User Service stores customer profile information.
8. Authentication Service stores credential information.
9. A successful registration response is returned.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Auth as Authentication Service
    participant User as User Service
    participant AuthDB as Authentication DB
    participant UserDB as User DB

    Customer->>Client: Enter registration details
    Client->>Gateway: POST /api/v1/auth/register
    Gateway->>Auth: Forward registration request
    Auth->>Auth: Validate registration data
    Auth->>AuthDB: Check email availability
    AuthDB-->>Auth: Email availability result

    alt Email already exists
        Auth-->>Gateway: Email already registered
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display registration error
    else Email available
        Auth->>Auth: Hash password
        Auth->>User: Create customer profile
        User->>UserDB: Insert customer profile
        UserDB-->>User: Profile created
        User-->>Auth: Customer ID
        Auth->>AuthDB: Store credentials
        AuthDB-->>Auth: Credentials stored
        Auth-->>Gateway: Registration successful
        Gateway-->>Client: 201 Created
        Client-->>Customer: Registration successful
    end
```

---

# 3. Customer Login Sequence Diagram

## 3.1 Description

This workflow describes customer authentication using email and password.

### Sequence Flow

1. Customer submits login credentials.
2. API Gateway forwards the request to Authentication Service.
3. Authentication Service retrieves the credential record.
4. Password hash is verified.
5. JWT access and refresh tokens are generated.
6. Refresh token information is stored according to the token-management policy.
7. Authentication response is returned.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Auth as Authentication Service
    participant AuthDB as Authentication DB

    Customer->>Client: Enter email and password
    Client->>Gateway: POST /api/v1/auth/login
    Gateway->>Auth: Forward login request
    Auth->>AuthDB: Retrieve credentials
    AuthDB-->>Auth: Credential record

    alt Invalid credentials
        Auth-->>Gateway: Authentication failed
        Gateway-->>Client: 401 Unauthorized
        Client-->>Customer: Display login error
    else Valid credentials
        Auth->>Auth: Verify password hash
        Auth->>Auth: Generate JWT access token
        Auth->>Auth: Generate refresh token
        Auth->>AuthDB: Store refresh token record
        AuthDB-->>Auth: Token record stored
        Auth-->>Gateway: Return authentication tokens
        Gateway-->>Client: 200 OK
        Client-->>Customer: Login successful
    end
```

---

# 4. Product Browsing Sequence Diagram

## 4.1 Description

This workflow describes how a customer views available products.

### Sequence Flow

1. Customer opens the product listing page.
2. Client requests product information.
3. API Gateway forwards the request to Product Catalog Service.
4. Product Catalog Service retrieves product information.
5. Category and inventory information may be retrieved from their respective services.
6. Product information is returned to the customer.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Product as Product Catalog Service
    participant Category as Category Service
    participant Inventory as Inventory Service
    participant ProductDB as Product DB

    Customer->>Client: Open product listing
    Client->>Gateway: GET /api/v1/products
    Gateway->>Product: Request product list
    Product->>ProductDB: Retrieve active products
    ProductDB-->>Product: Product records
    Product->>Category: Retrieve category information
    Category-->>Product: Category details
    Product->>Inventory: Retrieve availability information
    Inventory-->>Product: Stock availability
    Product-->>Gateway: Product listing response
    Gateway-->>Client: 200 OK
    Client-->>Customer: Display products
```

---

# 5. Product Search Sequence Diagram

## 5.1 Description

This workflow describes searching for products using a search term and optional filters.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Product as Product Catalog Service
    participant ProductDB as Product DB

    Customer->>Client: Enter product search term
    Client->>Gateway: GET /api/v1/products?search=phone
    Gateway->>Product: Forward search request
    Product->>Product: Validate search parameters
    Product->>ProductDB: Execute product search
    ProductDB-->>Product: Matching products

    alt Products found
        Product-->>Gateway: Matching product list
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display search results
    else No products found
        Product-->>Gateway: Empty product list
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display no results message
    end
```

---

# 6. Add Product to Cart Sequence Diagram

## 6.1 Description

This workflow describes adding a product to the customer's shopping cart.

### Sequence Flow

1. Customer selects a product and quantity.
2. API Gateway forwards the request to Cart Service.
3. Cart Service validates the customer.
4. Product Catalog Service verifies product existence and active status.
5. Inventory Service checks available stock.
6. Cart Service creates or updates the cart item.
7. Cart information is returned.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Cart as Cart Service
    participant Product as Product Catalog Service
    participant Inventory as Inventory Service
    participant CartDB as Cart DB

    Customer->>Client: Select product and quantity
    Client->>Gateway: POST /api/v1/cart/items
    Gateway->>Cart: Add cart item request
    Cart->>Product: Validate product
    Product-->>Cart: Product details and status
    Cart->>Inventory: Check available stock
    Inventory-->>Cart: Stock availability

    alt Product unavailable or insufficient stock
        Cart-->>Gateway: Cart validation error
        Gateway-->>Client: 400/409 response
        Client-->>Customer: Display error
    else Product available
        Cart->>CartDB: Create or update cart item
        CartDB-->>Cart: Cart item saved
        Cart-->>Gateway: Updated cart
        Gateway-->>Client: 200/201 response
        Client-->>Customer: Display updated cart
    end
```

---

# 7. Update Cart Quantity Sequence Diagram

## 7.1 Description

This workflow describes updating the quantity of an existing cart item.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Cart as Cart Service
    participant Inventory as Inventory Service
    participant CartDB as Cart DB

    Customer->>Client: Change product quantity
    Client->>Gateway: PATCH /api/v1/cart/items/{item_id}
    Gateway->>Cart: Update quantity request
    Cart->>Inventory: Validate available stock
    Inventory-->>Cart: Stock validation result

    alt Quantity exceeds available stock
        Cart-->>Gateway: Insufficient stock
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display stock error
    else Quantity is valid
        Cart->>CartDB: Update cart item quantity
        CartDB-->>Cart: Update successful
        Cart-->>Gateway: Updated cart
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display updated cart
    end
```

---

# 8. Add Product to Wishlist Sequence Diagram

## 8.1 Description

This workflow describes adding a product to the customer's wishlist.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Wishlist as Wishlist Service
    participant Product as Product Catalog Service
    participant WishlistDB as Wishlist DB

    Customer->>Client: Select Add to Wishlist
    Client->>Gateway: POST /api/v1/wishlist/items
    Gateway->>Wishlist: Add wishlist item request
    Wishlist->>Product: Validate product
    Product-->>Wishlist: Product status

    alt Product unavailable or already added
        Wishlist-->>Gateway: Validation response
        Gateway-->>Client: Error or existing item response
        Client-->>Customer: Display result
    else Product valid
        Wishlist->>WishlistDB: Save wishlist item
        WishlistDB-->>Wishlist: Item saved
        Wishlist-->>Gateway: Wishlist updated
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display success message
    end
```

---

# 9. Checkout and Order Creation Sequence Diagram

## 9.1 Description

This workflow describes the checkout process before payment confirmation.

### Sequence Flow

1. Customer submits checkout request.
2. Order Service retrieves cart information.
3. User Service validates customer and delivery address.
4. Product Catalog Service validates products.
5. Inventory Service reserves stock.
6. Pricing Service calculates order totals.
7. Promotion Service validates coupons.
8. Order Service creates an order with `PENDING_PAYMENT` status.
9. Payment Service is called to initiate payment.
10. Checkout response is returned to the customer.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Cart as Cart Service
    participant User as User Service
    participant Product as Product Catalog Service
    participant Inventory as Inventory Service
    participant Pricing as Pricing Service
    participant Promotion as Promotion Service
    participant OrderDB as Order DB

    Customer->>Client: Click Checkout
    Client->>Gateway: POST /api/v1/orders/checkout
    Gateway->>Order: Checkout request

    Order->>User: Validate customer and address
    User-->>Order: Customer and address details

    Order->>Cart: Retrieve cart
    Cart-->>Order: Cart items

    Order->>Product: Validate products
    Product-->>Order: Product details

    Order->>Inventory: Reserve stock
    Inventory-->>Order: Reservation result

    alt Stock reservation failed
        Order-->>Gateway: Checkout failed
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display stock error
    else Stock reserved
        Order->>Promotion: Validate coupon
        Promotion-->>Order: Discount result

        Order->>Pricing: Calculate final amount
        Pricing-->>Order: Pricing breakdown

        Order->>OrderDB: Create PENDING_PAYMENT order
        OrderDB-->>Order: Order created

        Order-->>Gateway: Order and checkout details
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display payment step
    end
```

---

# 10. Payment Initiation Sequence Diagram

## 10.1 Description

This workflow describes creating a Razorpay payment order.

### Sequence Flow

1. Customer requests payment for an internal order.
2. Payment Service validates order and payment eligibility.
3. Payment Service validates the amount and currency with Order Service.
4. Payment Service creates a payment attempt.
5. Payment Service sends a payment-order creation request to Razorpay.
6. Razorpay returns the provider order ID.
7. Payment Service stores the provider reference.
8. Checkout details are returned to the customer.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant Order as Order Service
    participant PaymentDB as Payment DB
    participant Razorpay

    Customer->>Client: Proceed to payment
    Client->>Gateway: POST /api/v1/payments/initiate
    Gateway->>Payment: Payment initiation request

    Payment->>Order: Validate order and amount
    Order-->>Payment: Order and amount details

    Payment->>Payment: Validate attempt limit and expiry
    Payment->>PaymentDB: Create payment attempt
    PaymentDB-->>Payment: Attempt created

    Payment->>Razorpay: Create Razorpay Order
    Razorpay-->>Payment: Provider order ID

    Payment->>PaymentDB: Store provider order reference
    PaymentDB-->>Payment: Payment updated

    Payment-->>Gateway: Checkout information
    Gateway-->>Client: 200 OK
    Client-->>Customer: Open Razorpay Standard Checkout
```

---

# 11. Successful Payment Sequence Diagram

## 11.1 Description

This workflow describes a successful payment using Razorpay Standard Checkout.

The order must not be confirmed merely because the customer returns from the checkout page.

The backend must verify the payment and confirm that the provider payment state is `CAPTURED`.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Razorpay
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service

    Customer->>Client: Complete card payment
    Client->>Razorpay: Submit payment through Standard Checkout
    Razorpay-->>Client: Checkout result
    Client->>Gateway: Submit payment verification details
    Gateway->>Payment: Verify payment request

    Payment->>Razorpay: Verify payment signature and retrieve status
    Razorpay-->>Payment: Payment details

    alt Payment is CAPTURED
        Payment->>PaymentDB: Update payment as CAPTURED
        PaymentDB-->>Payment: Payment updated
        Payment->>Order: Confirm order with verified payment reference
        Order->>Inventory: Finalize stock reservation
        Inventory-->>Order: Stock finalized
        Order-->>Payment: Order confirmed
        Payment->>Notification: Send payment success notification
        Notification-->>Payment: Notification accepted
        Payment-->>Gateway: Payment successful
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display order confirmation
    else Payment not captured
        Payment-->>Gateway: Payment not yet confirmed
        Gateway-->>Client: Pending or appropriate payment response
        Client-->>Customer: Display payment status
    end
```

---

# 12. Payment Webhook Processing Sequence Diagram

## 12.1 Description

This workflow describes processing Razorpay webhook notifications.

Webhook processing is required to handle asynchronous payment updates and provider events.

### Sequence Flow

1. Razorpay sends a webhook event.
2. Payment Service receives the raw request body and signature.
3. Payment Service verifies the webhook signature.
4. Payment Service checks whether the event has already been processed.
5. Payment Service validates the event and payment reference.
6. Payment status is updated according to the payment state rules.
7. Payment Service communicates the verified result to Order Service where appropriate.
8. The webhook response is returned.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Razorpay
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Notification as Notification Service

    Razorpay->>Payment: POST payment webhook
    Payment->>Payment: Verify signature using raw body

    alt Invalid signature
        Payment-->>Razorpay: Reject webhook
    else Valid signature
        Payment->>PaymentDB: Check provider event ID
        PaymentDB-->>Payment: Event lookup result

        alt Duplicate event
            Payment-->>Razorpay: Acknowledge duplicate
        else New event
            Payment->>Payment: Validate event and state transition
            Payment->>PaymentDB: Save event and update payment
            PaymentDB-->>Payment: Update result

            opt Captured payment
                Payment->>Order: Report verified captured payment
                Order-->>Payment: Order processing result
            end

            opt Relevant customer notification
                Payment->>Notification: Request payment notification
                Notification-->>Payment: Notification accepted
            end

            Payment-->>Razorpay: Acknowledge webhook
        end
    end
```

---

# 13. Failed or Expired Payment Sequence Diagram

## 13.1 Description

This workflow describes payment failure or expiration.

The system must distinguish a confirmed failure from an uncertain payment outcome.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant Razorpay
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service

    Customer->>Client: Attempt payment
    Client->>Gateway: Payment status request
    Gateway->>Payment: Verify payment status
    Payment->>Razorpay: Retrieve provider payment status
    Razorpay-->>Payment: Provider status

    alt Confirmed payment failure
        Payment->>PaymentDB: Update payment as FAILED
        Payment->>Order: Report verified payment failure
        Order->>Inventory: Release reservation according to order workflow
        Inventory-->>Order: Reservation released
        Payment->>Notification: Request failure notification
        Payment-->>Gateway: Payment failed
        Gateway-->>Client: Payment failure response
    else Payment window expired
        Payment->>PaymentDB: Update payment as EXPIRED
        Payment->>Order: Report payment expiry
        Order->>Inventory: Release reservation when safe
        Inventory-->>Order: Reservation result
        Payment-->>Gateway: Payment expired
        Gateway-->>Client: Payment expired response
    else Outcome uncertain
        Payment->>PaymentDB: Mark payment as UNKNOWN
        Payment-->>Gateway: Payment status pending verification
        Gateway-->>Client: Pending response
        Note over Payment,Order: Reconcile before retrying or releasing stock
    end
```

---

# 14. Order Cancellation Sequence Diagram

## 14.1 Description

This workflow describes customer cancellation before dispatch.

Cancellation eligibility must be validated against the approved order lifecycle and payment rules.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Order as Order Service
    participant OrderDB as Order DB
    participant Payment as Payment Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service

    Customer->>Client: Request order cancellation
    Client->>Gateway: POST /api/v1/orders/{order_id}/cancel
    Gateway->>Order: Cancellation request
    Order->>OrderDB: Retrieve order
    OrderDB-->>Order: Order details

    alt Order is not eligible for cancellation
        Order-->>Gateway: Cancellation not allowed
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display cancellation restriction
    else Order eligible
        Order->>Payment: Check payment and refund requirement
        Payment-->>Order: Payment information

        alt Payment refund required
            Order->>Payment: Request cancellation refund workflow
            Payment-->>Order: Refund processing result
        end

        Order->>Inventory: Release reserved stock
        Inventory-->>Order: Stock released
        Order->>OrderDB: Update order status
        OrderDB-->>Order: Order updated
        Order->>Notification: Request cancellation notification
        Order-->>Gateway: Cancellation result
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display cancellation result
    end
```

---

# 15. Coupon Application Sequence Diagram

## 15.1 Description

This workflow describes validating and applying a coupon during checkout.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Cart as Cart Service
    participant Promotion as Promotion Service
    participant Pricing as Pricing Service
    participant PromotionDB as Promotion DB

    Customer->>Client: Enter coupon code
    Client->>Gateway: POST /api/v1/cart/apply-coupon
    Gateway->>Cart: Apply coupon request
    Cart->>Promotion: Validate coupon
    Promotion->>PromotionDB: Retrieve coupon rules
    PromotionDB-->>Promotion: Coupon details
    Promotion->>Promotion: Validate expiry and eligibility

    alt Coupon invalid
        Promotion-->>Cart: Coupon validation failed
        Cart-->>Gateway: Coupon error
        Gateway-->>Client: 400 response
        Client-->>Customer: Display coupon error
    else Coupon valid
        Promotion-->>Cart: Discount information
        Cart->>Pricing: Calculate updated total
        Pricing-->>Cart: Updated pricing breakdown
        Cart-->>Gateway: Updated cart total
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display discounted amount
    end
```

---

# 16. Product Review Submission Sequence Diagram

## 16.1 Description

This workflow describes a customer submitting a product review.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Review as Review Service
    participant Order as Order Service
    participant Product as Product Catalog Service
    participant ReviewDB as Review DB

    Customer->>Client: Submit product review
    Client->>Gateway: POST /api/v1/products/{product_id}/reviews
    Gateway->>Review: Review submission request
    Review->>Product: Validate product
    Product-->>Review: Product details
    Review->>Order: Validate purchase eligibility
    Order-->>Review: Purchase validation result

    alt Review not eligible
        Review-->>Gateway: Review validation failed
        Gateway-->>Client: 403/409 response
        Client-->>Customer: Display review restriction
    else Review eligible
        Review->>ReviewDB: Save review
        ReviewDB-->>Review: Review created
        Review-->>Gateway: Review submitted
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display submission result
    end
```

---

# 17. Return Request Sequence Diagram

## 17.1 Description

This workflow describes a customer submitting a return request.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Return as Return Service
    participant Order as Order Service
    participant ReturnDB as Return DB
    participant Notification as Notification Service

    Customer->>Client: Request product return
    Client->>Gateway: POST /api/v1/returns
    Gateway->>Return: Return request
    Return->>Order: Validate order and item
    Order-->>Return: Order and delivery details
    Return->>Return: Validate return eligibility

    alt Return not eligible
        Return-->>Gateway: Return rejected
        Gateway-->>Client: 409 response
        Client-->>Customer: Display rejection reason
    else Return eligible
        Return->>ReturnDB: Create return request
        ReturnDB-->>Return: Return request created
        Return->>Notification: Notify customer
        Return-->>Gateway: Return request submitted
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display return request status
    end
```

---

# 18. Refund Processing Sequence Diagram

## 18.1 Description

This workflow describes an administrator-approved customer refund.

Automatic refunds for late or duplicate successful captures follow the separate automatic refund rules.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Razorpay
    participant Notification as Notification Service

    Admin->>Portal: Review refund request
    Portal->>Gateway: POST /api/v1/admin/payments/{payment_id}/refunds
    Gateway->>Payment: Refund request
    Payment->>Payment: Validate admin permission
    Payment->>PaymentDB: Retrieve captured payment
    PaymentDB-->>Payment: Payment information
    Payment->>Payment: Validate refundable amount and approval

    alt Refund not approved or invalid
        Payment-->>Gateway: Refund rejected
        Gateway-->>Portal: Error response
        Portal-->>Admin: Display rejection
    else Refund approved
        Payment->>PaymentDB: Create refund record
        Payment->>Razorpay: Initiate refund
        Razorpay-->>Payment: Refund reference and status
        Payment->>PaymentDB: Update refund information
        Payment->>Notification: Request refund notification
        Payment-->>Gateway: Refund initiated
        Gateway-->>Portal: 200/202 response
        Portal-->>Admin: Display refund status
    end
```

---

# 19. Admin Product Management Sequence Diagram

## 19.1 Description

This workflow describes an administrator creating a product through Django Admin.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Product as Product Catalog Service
    participant Category as Category Service
    participant ProductDB as Product DB

    Admin->>Portal: Enter product details
    Portal->>Gateway: POST /api/v1/admin/products
    Gateway->>Product: Create product request
    Product->>Product: Validate product data
    Product->>Category: Validate category
    Category-->>Product: Category validation result

    alt Category invalid
        Product-->>Gateway: Validation error
        Gateway-->>Portal: 400 response
        Portal-->>Admin: Display validation error
    else Category valid
        Product->>ProductDB: Save product
        ProductDB-->>Product: Product created
        Product-->>Gateway: Product created response
        Gateway-->>Portal: 201 Created
        Portal-->>Admin: Display product created
    end
```

---

# 20. Inventory Management Sequence Diagram

## 20.1 Description

This workflow describes an administrator updating product stock.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Inventory as Inventory Service
    participant InventoryDB as Inventory DB

    Admin->>Portal: Submit stock adjustment
    Portal->>Gateway: POST /api/v1/admin/inventory/adjustments
    Gateway->>Inventory: Stock adjustment request
    Inventory->>Inventory: Validate adjustment and permission
    Inventory->>InventoryDB: Update inventory and record transaction
    InventoryDB-->>Inventory: Transaction result
    Inventory-->>Gateway: Stock adjustment response
    Gateway-->>Portal: 200 OK
    Portal-->>Admin: Display updated stock
```

---

# 21. Order Notification Sequence Diagram

## 21.1 Description

This workflow describes sending an order confirmation email after an order is confirmed.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Notification as Notification Service
    participant NotificationDB as Notification DB
    participant Email as Email Provider
    actor Customer

    Order->>Notification: Request order confirmation notification
    Notification->>NotificationDB: Create notification record
    NotificationDB-->>Notification: Notification created
    Notification->>Notification: Prepare email template
    Notification->>Email: Send order confirmation email

    alt Email accepted
        Email-->>Notification: Accepted for delivery
        Notification->>NotificationDB: Update delivery status
        Notification-->>Order: Notification accepted
        Email-->>Customer: Deliver email
    else Email failure
        Email-->>Notification: Delivery request failed
        Notification->>NotificationDB: Record failure
        Notification-->>Order: Notification failure recorded
    end
```

---

# 22. Sequence Diagram Design Rules

The following rules must be followed during implementation:

1. API Gateway is the primary entry point for customer-facing API requests.
2. Backend services communicate through synchronous HTTP APIs.
3. Each service owns its database.
4. No service directly accesses another service's database.
5. Business logic must remain within the responsible service.
6. Request and response validation must use Pydantic v2.
7. Database access must follow the repository and service layers.
8. Payment confirmation requires verified captured payment status.
9. Payment webhooks must verify signatures.
10. Webhook processing must be idempotent.
11. Critical operations must support idempotency.
12. Service-to-service calls must have appropriate timeouts.
13. Uncertain payment outcomes must be reconciled before retrying or releasing stock.
14. Notification failures must not silently reverse successful business operations.
15. Administrative operations must enforce authorization.
16. Cross-service workflows must handle partial failures explicitly.

---

# 23. Open Design Decisions

The following details require final design or configuration before implementation:

- Exact checkout orchestration and compensation strategy.
- Inventory reservation expiry and release mechanism.
- Final order status transition rules.
- Exact return-window duration.
- Exact GST rates and product tax classifications.
- Shipping charge and free-shipping threshold values.
- Shipping provider or simulator selection.
- Email testing provider selection.
- Reconciliation implementation and operational controls.
- Local container resource allocation for separate PostgreSQL instances.

These details must be finalized without changing approved user stories unless a formal change request is approved.

---

# 24. Document Approval

**Document ID:** EC-SD-001  
**Document Name:** Sequence Diagram Document  
**Version:** 1.0  
**Status:** Draft for Review  

**Prepared By:** Project Development Team  

**Reviewed By:** Pending  

**Approved By:** Pending  

**Approval Date:** Pending  

**Change Control:** Any modification affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.