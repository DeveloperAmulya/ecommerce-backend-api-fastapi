# Sequence Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-SD-001
**Version:** 1.1
**Status:** Revised Draft for Review
**Architecture Style:** Microservices
**API Version:** `/api/v1/`
**Currency:** INR

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to describe the interactions between actors, the API Gateway, backend microservices, databases, and external integrations through UML Sequence Diagrams.

These diagrams define the expected execution order of important business workflows before implementation.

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
11. Payment Webhook Processing
12. Failed or Expired Payment
13. Order Cancellation
14. Coupon Application
15. Product Review Submission
16. Return Request
17. Refund Processing
18. Admin Product Management
19. Inventory Management
20. Order Notification

## 1.3 Architecture Components

### External Actors and Applications

* Customer
* Administrator
* Customer Web Application
* Django Admin Portal

### Infrastructure

* API Gateway
* PostgreSQL Server
* Background Workers

### Business Microservices

1. Authentication Service
2. User Service
3. Catalog Service
4. Inventory Service
5. Cart Service
6. Wishlist Service
7. Pricing Service
8. Promotion Service
9. Order Service
10. Payment Service
11. Return Service
12. Review Service
13. Notification Service

### External Integrations

* Razorpay Test Mode or Controlled Payment Mock
* Email Testing Provider
* Shipping Simulator or Provider, if included in the approved scope

**Architecture rules:**

* Category functionality is part of Catalog Service.
* API Gateway is infrastructure, not a business microservice.
* Django Admin Portal communicates with backend services through protected APIs exposed through the Gateway.
* Each database-owning service owns its logical database, credentials, models, and migration history.
* No service directly accesses another service's database.

---

# 2. Customer Registration Sequence Diagram

## 2.1 Description

This workflow describes how a new customer registers an account.

Authentication Service owns credentials and authentication-related information. User Service owns customer profile information.

## 2.2 Sequence Flow

1. Customer submits registration details.
2. API Gateway forwards the request to Authentication Service.
3. Authentication Service validates the registration data.
4. Authentication Service checks email availability in its own database.
5. Authentication Service securely hashes the password.
6. Authentication Service requests User Service to create the customer profile.
7. User Service stores the profile in its own database.
8. Authentication Service stores the credential record.
9. Registration result is returned.

## 2.3 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Auth as Authentication Service
    participant User as User Service
    participant AuthDB as Authentication DB
    participant UserDB as User DB

    Customer->>Client: Submit registration details
    Client->>Gateway: POST /api/v1/auth/register
    Gateway->>Auth: Forward registration request

    Auth->>Auth: Validate registration data
    Auth->>AuthDB: Check email availability
    AuthDB-->>Auth: Availability result

    alt Email already registered
        Auth-->>Gateway: Email already registered
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display registration error
    else Email available
        Auth->>Auth: Hash password
        Auth->>User: Create customer profile
        User->>UserDB: Insert customer profile
        UserDB-->>User: Profile created
        User-->>Auth: Customer ID

        Auth->>AuthDB: Store credential record
        AuthDB-->>Auth: Credential stored

        Auth-->>Gateway: Registration successful
        Gateway-->>Client: 201 Created
        Client-->>Customer: Registration successful
    end
```

**Design note:** Account creation across Authentication and User Services must handle partial failures. Use an explicit provisioning state and a controlled retry or compensation mechanism. Do not assume a distributed database transaction.

---

# 3. Customer Login Sequence Diagram

## 3.1 Description

This workflow describes customer authentication using email and password.

Authentication Service owns credential validation and token issuance.

## 3.2 Sequence Diagram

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

    Auth->>AuthDB: Retrieve credential record
    AuthDB-->>Auth: Credential record

    alt Invalid credentials
        Auth-->>Gateway: Authentication failed
        Gateway-->>Client: 401 Unauthorized
        Client-->>Customer: Display login error
    else Valid credentials
        Auth->>Auth: Verify password hash
        Auth->>Auth: Generate access token
        Auth->>Auth: Generate refresh token
        Auth->>AuthDB: Store refresh token/session record
        AuthDB-->>Auth: Token record stored

        Auth-->>Gateway: Return authentication response
        Gateway-->>Client: 200 OK
        Client-->>Customer: Login successful
    end
```

---

# 4. Product Browsing Sequence Diagram

## 4.1 Description

This workflow describes how a customer views available products.

Catalog Service owns product and category information. Inventory Service owns stock availability.

## 4.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Catalog as Catalog Service
    participant Inventory as Inventory Service
    participant CatalogDB as Catalog DB

    Customer->>Client: Open product listing
    Client->>Gateway: GET /api/v1/products
    Gateway->>Catalog: Request product list

    Catalog->>CatalogDB: Retrieve active products and categories
    CatalogDB-->>Catalog: Product records

    opt Availability information requested
        Catalog->>Inventory: Retrieve stock availability
        Inventory-->>Catalog: Availability information
    end

    Catalog-->>Gateway: Product listing response
    Gateway-->>Client: 200 OK
    Client-->>Customer: Display products
```

---

# 5. Product Search Sequence Diagram

## 5.1 Description

This workflow describes searching for products using a search term and optional filters.

Catalog Service owns product search and filtering.

## 5.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Catalog as Catalog Service
    participant CatalogDB as Catalog DB

    Customer->>Client: Enter search term
    Client->>Gateway: GET /api/v1/products?search=phone
    Gateway->>Catalog: Forward search request

    Catalog->>Catalog: Validate search parameters
    Catalog->>CatalogDB: Search products using filters
    CatalogDB-->>Catalog: Matching product records

    alt Products found
        Catalog-->>Gateway: Product results
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display search results
    else No products found
        Catalog-->>Gateway: Empty result list
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display no results
    end
```

---

# 6. Add Product to Cart Sequence Diagram

## 6.1 Description

This workflow describes adding a product to the customer's shopping cart.

Cart Service owns cart data. Catalog Service validates product information. Inventory Service may provide an availability check.

Adding a product to a cart does not reserve stock.

## 6.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Cart as Cart Service
    participant Catalog as Catalog Service
    participant Inventory as Inventory Service
    participant CartDB as Cart DB

    Customer->>Client: Select product and quantity
    Client->>Gateway: POST /api/v1/cart/items
    Gateway->>Cart: Add cart item request

    Cart->>Catalog: Validate product and active status
    Catalog-->>Cart: Product validation result

    opt Availability check
        Cart->>Inventory: Check available stock
        Inventory-->>Cart: Availability information
    end

    alt Product invalid or unavailable
        Cart-->>Gateway: Cart validation error
        Gateway-->>Client: 400/409 response
        Client-->>Customer: Display error
    else Product valid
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

Cart Service validates the cart operation. Inventory availability is checked for customer feedback, but final stock reservation occurs during checkout.

## 7.2 Sequence Diagram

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

    Cart->>Inventory: Check availability
    Inventory-->>Cart: Availability result

    alt Requested quantity exceeds available stock
        Cart-->>Gateway: Availability validation error
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display stock message
    else Quantity is acceptable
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

Wishlist Service owns wishlist data. Catalog Service validates product existence and status.

## 8.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Wishlist as Wishlist Service
    participant Catalog as Catalog Service
    participant WishlistDB as Wishlist DB

    Customer->>Client: Select Add to Wishlist
    Client->>Gateway: POST /api/v1/wishlist/items
    Gateway->>Wishlist: Add wishlist item request

    Wishlist->>Catalog: Validate product
    Catalog-->>Wishlist: Product status

    alt Product invalid or already in wishlist
        Wishlist-->>Gateway: Validation result
        Gateway-->>Client: Appropriate response
        Client-->>Customer: Display result
    else Product valid
        Wishlist->>WishlistDB: Save wishlist item
        WishlistDB-->>Wishlist: Item saved

        Wishlist-->>Gateway: Wishlist updated
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display success
    end
```

---

# 9. Checkout and Order Creation Sequence Diagram

## 9.1 Description

This workflow describes checkout orchestration and order creation.

Order Service coordinates checkout. Other services remain responsible for their own business data and operations.

## 9.2 Sequence Flow

1. Customer submits checkout request.
2. Gateway forwards the request to Order Service.
3. Order Service validates the customer and delivery address through User Service.
4. Order Service retrieves cart information.
5. Catalog Service validates products and their current status.
6. Promotion Service validates the submitted coupon, if any.
7. Pricing Service calculates the applicable totals.
8. Inventory Service attempts to reserve stock.
9. Order Service persists the order in its own database.
10. Order Service requests Payment Service to initiate payment.
11. Checkout response is returned to the customer.

If a critical step fails, Order Service coordinates appropriate compensation. The system must not leave stock reservations or pending orders unmanaged.

## 9.3 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Order as Order Service
    participant User as User Service
    participant Cart as Cart Service
    participant Catalog as Catalog Service
    participant Promotion as Promotion Service
    participant Pricing as Pricing Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant OrderDB as Order DB

    Customer->>Client: Click Checkout
    Client->>Gateway: POST /api/v1/orders/checkout
    Gateway->>Order: Checkout request

    Order->>User: Validate customer and delivery address
    User-->>Order: Customer and address details

    Order->>Cart: Retrieve cart
    Cart-->>Order: Cart items

    Order->>Catalog: Validate products and status
    Catalog-->>Order: Product details

    opt Coupon submitted
        Order->>Promotion: Validate coupon
        Promotion-->>Order: Coupon eligibility and discount
    end

    Order->>Pricing: Calculate final order amount
    Pricing-->>Order: Pricing breakdown

    Order->>Inventory: Reserve required stock
    Inventory-->>Order: Reservation result

    alt Stock reservation failed
        Order-->>Gateway: Checkout failed
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display stock error
    else Stock reserved
        Order->>OrderDB: Persist pending order and reservation reference
        OrderDB-->>Order: Order created

        Order->>Payment: Initiate payment for order
        Payment-->>Order: Payment initiation result

        alt Payment initiation successful
            Order-->>Gateway: Checkout and payment details
            Gateway-->>Client: 201 Created
            Client-->>Customer: Display payment step
        else Payment initiation failed
            Order->>Inventory: Release reservation when safe
            Inventory-->>Order: Reservation result
            Order->>OrderDB: Record checkout failure state
            Order-->>Gateway: Checkout initiation failed
            Gateway-->>Client: Appropriate error response
        end
    end
```

**Design note:** The exact ordering and compensation policy must be finalized in the checkout design. Payment outcomes that are uncertain must be reconciled before releasing stock or allowing a new payment attempt.

---

# 10. Payment Initiation Sequence Diagram

## 10.1 Description

This workflow describes creating a payment request through Razorpay Test Mode or a controlled payment mock.

Payment Service owns payment attempts and provider references. Order Service owns the order lifecycle.

## 10.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant Order as Order Service
    participant PaymentDB as Payment DB
    participant Provider as Razorpay Test Mode / Mock

    Customer->>Client: Proceed to payment
    Client->>Gateway: POST /api/v1/payments/initiate
    Gateway->>Payment: Payment initiation request

    Payment->>Order: Validate order and payable amount
    Order-->>Payment: Order and amount details

    Payment->>Payment: Validate currency and payment eligibility
    Payment->>PaymentDB: Create payment attempt
    PaymentDB-->>Payment: Attempt created

    Payment->>Provider: Create provider payment order
    Provider-->>Payment: Provider order reference

    Payment->>PaymentDB: Store provider reference
    PaymentDB-->>Payment: Payment updated

    Payment-->>Gateway: Checkout information
    Gateway-->>Client: 200 OK
    Client-->>Customer: Open payment checkout
```

**Security note:** Real card numbers, CVV, PIN, and OTP must not be stored by this application.

---

# 11. Successful Payment Sequence Diagram

## 11.1 Description

This workflow describes successful payment processing.

The customer returning from the payment page is not sufficient to confirm an order.

Payment Service must verify the provider response and establish the valid payment state. Order Service owns order confirmation.

## 11.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Provider as Razorpay Test Mode / Mock
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service

    Customer->>Client: Complete test payment
    Client->>Provider: Submit payment through checkout
    Provider-->>Client: Checkout result

    Client->>Gateway: Submit payment verification details
    Gateway->>Payment: Verify payment request

    Payment->>Provider: Verify signature and retrieve payment status
    Provider-->>Payment: Verified payment details

    alt Payment successfully captured
        Payment->>PaymentDB: Persist CAPTURED payment state
        PaymentDB-->>Payment: Payment updated

        Payment->>Order: Report verified payment result
        Order->>Inventory: Finalize stock reservation
        Inventory-->>Order: Reservation finalized

        Order->>Order: Apply valid order state transition
        Order-->>Payment: Order processing result

        Payment->>Notification: Request payment notification
        Notification-->>Payment: Notification accepted

        Payment-->>Gateway: Payment verification successful
        Gateway-->>Client: 200 OK
        Client-->>Customer: Display order confirmation
    else Payment not confirmed
        Payment-->>Gateway: Payment pending or unsuccessful
        Gateway-->>Client: Appropriate payment status
        Client-->>Customer: Display payment status
    end
```

---

# 12. Payment Webhook Processing Sequence Diagram

## 12.1 Description

This workflow describes asynchronous payment event processing.

Payment Service receives the webhook, verifies its signature, handles duplicate events, and updates its payment records.

## 12.2 Sequence Flow

1. Payment provider sends webhook event.
2. Payment Service receives the raw request body and signature.
3. Payment Service verifies the signature.
4. Payment Service checks the provider event ID for duplicates.
5. Payment Service validates the event and payment reference.
6. Payment Service persists the event and applicable payment state.
7. Payment Service reports relevant verified payment outcomes to Order Service.
8. The webhook is acknowledged according to processing rules.

## 12.3 Sequence Diagram

```mermaid
sequenceDiagram
    participant Provider as Razorpay Test Mode / Mock
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Notification as Notification Service

    Provider->>Payment: POST payment webhook
    Payment->>Payment: Verify signature using raw body

    alt Invalid signature
        Payment-->>Provider: Reject webhook
    else Valid signature
        Payment->>PaymentDB: Check provider event ID
        PaymentDB-->>Payment: Event lookup result

        alt Duplicate event
            Payment-->>Provider: Acknowledge duplicate
        else New event
            Payment->>Payment: Validate event and state transition
            Payment->>PaymentDB: Persist event and payment update
            PaymentDB-->>Payment: Update result

            opt Verified captured payment
                Payment->>Order: Report captured payment
                Order-->>Payment: Processing result
            end

            opt Relevant notification
                Payment->>Notification: Request notification
                Notification-->>Payment: Notification accepted
            end

            Payment-->>Provider: Acknowledge webhook
        end
    end
```

**Design note:** Webhook processing must be idempotent. Critical processing must be durably recorded so that a temporary service failure does not lose an event.

---

# 13. Failed or Expired Payment Sequence Diagram

## 13.1 Description

This workflow describes payment failure, expiry, and uncertain provider outcomes.

Payment Service owns payment state. Order Service owns order state. Inventory Service owns reservation state.

## 13.2 Sequence Diagram

```mermaid
sequenceDiagram
    participant Gateway as API Gateway
    participant Payment as Payment Service
    participant Provider as Razorpay Test Mode / Mock
    participant PaymentDB as Payment DB
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Notification as Notification Service

    Gateway->>Payment: Check payment status
    Payment->>Provider: Retrieve provider payment status
    Provider-->>Payment: Provider status

    alt Confirmed payment failure
        Payment->>PaymentDB: Persist FAILED payment state
        Payment->>Order: Report verified payment failure
        Order->>Inventory: Request reservation release when eligible
        Inventory-->>Order: Release result
        Payment->>Notification: Request failure notification
        Payment-->>Gateway: Payment failed
        Gateway-->>Gateway: Return failure response
    else Payment expired
        Payment->>PaymentDB: Persist EXPIRED payment state
        Payment->>Order: Report payment expiry
        Order->>Inventory: Release reservation when safe
        Inventory-->>Order: Reservation result
        Payment-->>Gateway: Payment expired
    else Outcome uncertain
        Payment->>PaymentDB: Persist pending reconciliation state
        Payment-->>Gateway: Payment verification pending
        Note over Payment,Order: Reconcile provider state before retrying or releasing stock
    end
```

**Design note:** Do not treat a network timeout as a confirmed payment failure. Reconciliation is required before retrying or releasing reserved stock.

---

# 14. Order Cancellation Sequence Diagram

## 14.1 Description

This workflow describes a customer requesting order cancellation.

Order Service owns cancellation eligibility and the order lifecycle. Payment Service owns refund processing. Inventory Service owns stock release.

## 14.2 Sequence Diagram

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

    Customer->>Client: Request cancellation
    Client->>Gateway: POST /api/v1/orders/{order_id}/cancel
    Gateway->>Order: Cancellation request

    Order->>OrderDB: Retrieve order
    OrderDB-->>Order: Order details

    alt Order not eligible
        Order-->>Gateway: Cancellation not allowed
        Gateway-->>Client: 409 Conflict
        Client-->>Customer: Display restriction
    else Order eligible
        Order->>Payment: Check payment and refund requirement
        Payment-->>Order: Payment information

        opt Refund required
            Order->>Payment: Request refund workflow
            Payment-->>Order: Refund processing reference/status
        end

        Order->>Inventory: Release applicable stock reservation
        Inventory-->>Order: Release result

        Order->>OrderDB: Persist cancellation state
        OrderDB-->>Order: Order updated

        Order->>Notification: Request cancellation notification
        Notification-->>Order: Notification accepted

        Order-->>Gateway: Cancellation result
        Gateway-->>Client: Appropriate success response
        Client-->>Customer: Display cancellation result
    end
```

---

# 15. Coupon Application Sequence Diagram

## 15.1 Description

This workflow describes validating and applying a coupon during cart or checkout.

Promotion Service owns coupon rules and eligibility. Pricing Service calculates the applicable totals.

## 15.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Cart as Cart Service
    participant Promotion as Promotion Service
    participant PromotionDB as Promotion DB
    participant Pricing as Pricing Service

    Customer->>Client: Enter coupon code
    Client->>Gateway: POST /api/v1/cart/apply-coupon
    Gateway->>Cart: Apply coupon request

    Cart->>Promotion: Validate coupon and eligibility
    Promotion->>PromotionDB: Retrieve coupon rules
    PromotionDB-->>Promotion: Coupon details
    Promotion->>Promotion: Validate expiry and usage rules

    alt Coupon invalid
        Promotion-->>Cart: Validation failed
        Cart-->>Gateway: Coupon error
        Gateway-->>Client: Appropriate error response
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

**Design note:** Coupon validation during cart interaction is preliminary. Final eligibility and applicable discount must be recalculated during checkout.

---

# 16. Product Review Submission Sequence Diagram

## 16.1 Description

This workflow describes a customer submitting a product review.

Review Service owns review data. Catalog Service validates the product. Order Service verifies purchase eligibility where required by the approved requirements.

## 16.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Client as Web Application
    participant Gateway as API Gateway
    participant Review as Review Service
    participant Catalog as Catalog Service
    participant Order as Order Service
    participant ReviewDB as Review DB

    Customer->>Client: Submit product review
    Client->>Gateway: POST /api/v1/products/{product_id}/reviews
    Gateway->>Review: Review submission request

    Review->>Catalog: Validate product
    Catalog-->>Review: Product validation result

    Review->>Order: Validate purchase eligibility
    Order-->>Review: Purchase eligibility result

    alt Review not eligible
        Review-->>Gateway: Validation failed
        Gateway-->>Client: 403/409 response
        Client-->>Customer: Display restriction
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

Return Service owns the return workflow. Order Service provides order and delivery information. Return eligibility is evaluated using approved return rules.

## 17.2 Sequence Diagram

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

    Return->>Order: Validate order and order item
    Order-->>Return: Order and delivery details

    Return->>Return: Validate return eligibility

    alt Return not eligible
        Return-->>Gateway: Return rejected
        Gateway-->>Client: 409 response
        Client-->>Customer: Display reason
    else Return eligible
        Return->>ReturnDB: Create return request
        ReturnDB-->>Return: Return request created

        Return->>Notification: Request return notification
        Notification-->>Return: Notification accepted

        Return-->>Gateway: Return request submitted
        Gateway-->>Client: 201 Created
        Client-->>Customer: Display return status
    end
```

---

# 18. Refund Processing Sequence Diagram

## 18.1 Description

This workflow describes an administrator-approved refund.

Payment Service owns payment and refund transactions. Return Service owns the return approval workflow when a refund is associated with a product return.

The Django Admin Portal communicates with backend services through the API Gateway.

## 18.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Return as Return Service
    participant Payment as Payment Service
    participant PaymentDB as Payment DB
    participant Provider as Razorpay Test Mode / Mock
    participant Notification as Notification Service

    Admin->>Portal: Review return/refund request
    Portal->>Gateway: Request refund action
    Gateway->>Return: Validate return approval
    Return-->>Gateway: Approved return reference

    Gateway->>Payment: Initiate authorized refund
    Payment->>PaymentDB: Retrieve captured payment
    PaymentDB-->>Payment: Payment details

    Payment->>Payment: Validate refundable amount and permissions

    alt Refund not permitted
        Payment-->>Gateway: Refund rejected
        Gateway-->>Portal: Error response
        Portal-->>Admin: Display rejection
    else Refund permitted
        Payment->>PaymentDB: Create refund record
        Payment->>Provider: Initiate provider refund
        Provider-->>Payment: Refund reference and status

        Payment->>PaymentDB: Persist refund status
        Payment->>Notification: Request refund notification
        Notification-->>Payment: Notification accepted

        Payment-->>Gateway: Refund result
        Gateway-->>Portal: 200/202 response
        Portal-->>Admin: Display refund status
    end
```

**Design note:** A refund being initiated does not necessarily mean it has completed. Provider confirmation or reconciliation must update the final refund state.

---

# 19. Admin Product Management Sequence Diagram

## 19.1 Description

This workflow describes an administrator creating a product through Django Admin Portal.

Catalog Service owns products and categories. There is no separate Category Service.

## 19.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Catalog as Catalog Service
    participant CatalogDB as Catalog DB

    Admin->>Portal: Enter product details
    Portal->>Gateway: POST /api/v1/admin/products
    Gateway->>Catalog: Create product request

    Catalog->>Catalog: Validate product data
    Catalog->>Catalog: Validate category reference

    alt Product or category data invalid
        Catalog-->>Gateway: Validation error
        Gateway-->>Portal: 400 response
        Portal-->>Admin: Display validation error
    else Valid product data
        Catalog->>CatalogDB: Save product
        CatalogDB-->>Catalog: Product created

        Catalog-->>Gateway: Product created response
        Gateway-->>Portal: 201 Created
        Portal-->>Admin: Display success
    end
```

---

# 20. Inventory Management Sequence Diagram

## 20.1 Description

This workflow describes an administrator adjusting product stock.

Inventory Service owns stock balances, reservations, and inventory transactions.

## 20.2 Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant Portal as Django Admin Portal
    participant Gateway as API Gateway
    participant Inventory as Inventory Service
    participant InventoryDB as Inventory DB

    Admin->>Portal: Submit stock adjustment
    Portal->>Gateway: POST /api/v1/admin/inventory/adjustments
    Gateway->>Inventory: Stock adjustment request

    Inventory->>Inventory: Validate request and admin authorization
    Inventory->>InventoryDB: Begin transaction
    Inventory->>InventoryDB: Update stock balance
    Inventory->>InventoryDB: Record inventory transaction
    Inventory->>InventoryDB: Commit transaction
    InventoryDB-->>Inventory: Transaction result

    Inventory-->>Gateway: Stock adjustment response
    Gateway-->>Portal: 200 OK
    Portal-->>Admin: Display updated stock
```

---

# 21. Order Notification Sequence Diagram

## 21.1 Description

This workflow describes sending an order confirmation notification after the relevant order state transition.

Notification Service owns notification records and delivery attempts.

Critical notification work must be persisted so that it can be retried if the email provider is temporarily unavailable.

## 21.2 Sequence Diagram

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant OrderDB as Order DB
    participant Worker as Background Worker
    participant Notification as Notification Service
    participant NotificationDB as Notification DB
    participant Email as Email Testing Provider
    actor Customer

    Order->>OrderDB: Persist order state and notification work record
    OrderDB-->>Order: Transaction committed

    Worker->>OrderDB: Retrieve pending notification work
    OrderDB-->>Worker: Pending work item

    Worker->>Notification: Request order confirmation notification
    Notification->>NotificationDB: Create notification record
    NotificationDB-->>Notification: Notification created

    Notification->>Email: Send order confirmation email

    alt Email accepted
        Email-->>Notification: Accepted for delivery
        Notification->>NotificationDB: Update delivery status
        Notification-->>Worker: Notification accepted
        Email-->>Customer: Deliver email
    else Email request failed
        Email-->>Notification: Delivery request failed
        Notification->>NotificationDB: Record failure and retry state
        Notification-->>Worker: Retry scheduled
    end
```

---

# 22. Sequence Diagram Design Rules

The following rules must be followed during implementation:

1. API Gateway is the primary entry point for customer-facing API requests.
2. Django Admin Portal communicates through protected Gateway APIs.
3. Backend services communicate using authenticated synchronous HTTP APIs initially.
4. Each service owns its database and migration history.
5. No service directly accesses another service's database.
6. Business logic must remain within the responsible service.
7. Category functionality belongs to Catalog Service.
8. Request and response validation must use Pydantic v2.
9. Database access must follow the service's defined application and repository layers.
10. Payment confirmation requires verified provider payment status.
11. Payment webhooks must verify signatures using the raw request body.
12. Webhook processing must be idempotent.
13. Critical operations must support idempotency and safe retry behavior.
14. Service-to-service calls must have explicit timeouts.
15. Retry only when the operation is safe to retry.
16. Uncertain payment outcomes must be reconciled before retrying or releasing stock.
17. Inventory reservation and release are owned by Inventory Service.
18. Order lifecycle transitions are owned by Order Service.
19. Payment and refund transaction states are owned by Payment Service.
20. Return workflow states are owned by Return Service.
21. Notification failures must not reverse successful business operations.
22. Critical background work must be persisted and recoverable.
23. Cross-service workflows must handle partial failures explicitly.
24. Correlation IDs must be propagated across service calls.
25. No real card numbers, CVV, PIN, or OTP must be stored.

---

# 23. Open Design Decisions

The following details require final confirmation against the approved SRS, Epics, and Acceptance Criteria before implementation:

* Exact checkout orchestration and compensation strategy.
* Inventory reservation expiry and release mechanism.
* Final order status transition rules.
* Payment attempt limits and payment completion window.
* Payment capture behavior and provider reconciliation rules.
* Refund approval and automatic refund rules.
* Exact return-window duration.
* GST rates and product tax classifications.
* Shipping charge and free-shipping threshold values.
* Shipping provider or simulator selection.
* Email testing provider selection.
* Background worker and persisted work-record implementation.
* Reconciliation implementation and operational controls.

These decisions must not silently change approved user stories or acceptance criteria. Any requirement change must follow formal change control.

---

# 24. Database Architecture Reference

For local development, one PostgreSQL server/container may host separate logical databases.

Each database-owning service must have:

* Its own database.
* Its own database credentials and privileges.
* Its own SQLAlchemy configuration.
* Its own Alembic migration history.
* No direct access to another service's database.

Example logical database allocation:

| Service        | Logical Database |
| -------------- | ---------------- |
| Authentication | auth_db          |
| User           | user_db          |
| Catalog        | catalog_db       |
| Inventory      | inventory_db     |
| Cart           | cart_db          |
| Wishlist       | wishlist_db      |
| Pricing        | pricing_db       |
| Promotion      | promotion_db     |
| Order          | order_db         |
| Payment        | payment_db       |
| Return         | return_db        |
| Review         | review_db        |
| Notification   | notification_db  |

The shared PostgreSQL server is a local-development deployment convenience. It does not create shared database ownership.

---

# 25. Document Approval

**Document ID:** EC-SD-001
**Document Name:** Sequence Diagram Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Related Documents:**

* EC-SA-001 – System Architecture Overview
* EC-HLD-001 – High-Level Design Document
* EC-LLD-001 – Low-Level Design Document
* EC-CAD-001 – Component Architecture Document
* Approved SRS, Epics, User Stories, and Acceptance Criteria

**Change Control:** Any modification affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.

