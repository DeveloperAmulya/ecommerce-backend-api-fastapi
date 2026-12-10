# Component Interaction Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-CID-001
**Version:** 1.1
**Status:** Revised Draft for Review
**Architecture Style:** Microservices Architecture
**API Version:** `/api/v1/`
**Business Model:** Single Vendor
**Currency:** INR

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to describe the interactions and dependencies between the major components of the E-Commerce Backend API.

The Component Interaction Diagrams illustrate how the customer application, API Gateway, backend microservices, databases, Django Admin Portal, and external integrations communicate to complete business operations.

This document describes:

* Component responsibilities.
* Communication between services.
* Service-owned database interactions.
* External system integrations.
* Customer request processing.
* Administrative operations.
* Inter-service dependencies.
* Failure handling and interaction rules.

## 1.2 Scope

This document covers:

1. Overall Component Interaction.
2. Customer Authentication Interaction.
3. Product Catalog Interaction.
4. Cart Management Interaction.
5. Wishlist Interaction.
6. Checkout Interaction.
7. Payment Interaction.
8. Order Management Interaction.
9. Inventory Interaction.
10. Coupon and Pricing Interaction.
11. Return and Refund Interaction.
12. Review Interaction.
13. Notification Interaction.
14. Django Admin Interaction.
15. Reporting Interaction.

## 1.3 Architecture Components

The application contains 13 business microservices:

1. Authentication Service
2. User Service
3. Product Catalog Service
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

The API Gateway is an infrastructure component and is not counted as a business microservice.

Category management is part of the Product Catalog Service. Reporting is initially implemented through protected APIs and the Django Admin Portal; a separate Reporting Service is not included in the initial architecture.

---

# 2. Overall Component Interaction

## 2.1 Description

The overall component interaction diagram represents communication between the customer application, API Gateway, backend microservices, service-owned databases, Django Admin Portal, and external integrations.

The API Gateway acts as the entry point for customer-facing and protected administrative API requests.

Backend services communicate with each other through synchronous HTTP APIs using HTTPX.

Each database-owning service manages its own logical PostgreSQL database, credentials, and Alembic migration history.

During initial local development, one PostgreSQL container/server hosts the separate logical databases.

## 2.2 Component Interaction Diagram

```mermaid
flowchart TB
    Customer[Customer]
    Admin[Administrator]

    subgraph ClientLayer["Client Layer"]
        WebApp[Customer Web Application]
        AdminPortal[Django Admin Portal]
    end

    subgraph GatewayLayer["API Gateway Layer"]
        Gateway[FastAPI API Gateway]
    end

    subgraph ServiceLayer["13 Backend Business Microservices"]
        Auth[Authentication Service]
        User[User Service]
        Catalog[Product Catalog Service]
        Inventory[Inventory Service]
        Cart[Cart Service]
        Wishlist[Wishlist Service]
        Pricing[Pricing Service]
        Promotion[Promotion Service]
        Order[Order Service]
        Payment[Payment Service]
        Return[Return Service]
        Review[Review Service]
        Notification[Notification Service]
    end

    subgraph DatabaseLayer["One PostgreSQL Server - 13 Logical Databases"]
        AuthDB[(Authentication DB)]
        UserDB[(User DB)]
        CatalogDB[(Catalog DB)]
        InventoryDB[(Inventory DB)]
        CartDB[(Cart DB)]
        WishlistDB[(Wishlist DB)]
        PricingDB[(Pricing DB)]
        PromotionDB[(Promotion DB)]
        OrderDB[(Order DB)]
        PaymentDB[(Payment DB)]
        ReturnDB[(Return DB)]
        ReviewDB[(Review DB)]
        NotificationDB[(Notification DB)]
    end

    subgraph ExternalSystems["External Integrations"]
        Razorpay[Razorpay Test Mode]
        Email[Email Provider or Simulator]
    end

    Customer --> WebApp
    Admin --> AdminPortal

    WebApp --> Gateway
    AdminPortal --> Gateway

    Gateway --> Auth
    Gateway --> User
    Gateway --> Catalog
    Gateway --> Inventory
    Gateway --> Cart
    Gateway --> Wishlist
    Gateway --> Pricing
    Gateway --> Promotion
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Return
    Gateway --> Review

    Auth --> AuthDB
    User --> UserDB
    Catalog --> CatalogDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Order --> OrderDB
    Payment --> PaymentDB
    Return --> ReturnDB
    Review --> ReviewDB
    Notification --> NotificationDB

    Cart --> Catalog
    Cart --> Inventory
    Cart --> Pricing
    Cart --> Promotion

    Wishlist --> Catalog

    Order --> User
    Order --> Cart
    Order --> Catalog
    Order --> Inventory
    Order --> Pricing
    Order --> Promotion
    Order --> Payment
    Order --> Notification

    Payment --> Razorpay
    Payment --> Order
    Payment --> Notification

    Return --> Order
    Return --> Payment
    Return --> Inventory
    Return --> Notification

    Review --> Catalog
    Review --> Order

    Notification --> Email
    Notification --> User
```

## 2.3 Interaction Rules

* Customer requests enter through the API Gateway.
* Django Admin communicates with backend services through protected APIs.
* Backend services communicate through synchronous HTTP APIs.
* Each service accesses only its own logical database.
* One PostgreSQL server initially hosts the 13 logical databases.
* The API Gateway does not contain core business logic.
* Category operations are handled by Product Catalog Service.
* Notification delivery is owned by Notification Service.
* Reporting does not require a separate microservice initially.
* No message broker is mandatory in the initial architecture.
* Critical background work must be persisted and recoverable.

---

# 3. Customer Authentication Component Interaction

## 3.1 Description

This diagram represents interactions between the customer application, API Gateway, Authentication Service, User Service, and their respective databases.

Authentication Service owns customer credentials, password verification, and token management.

User Service owns customer profile and address information.

## 3.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]
    Auth[Authentication Service]
    User[User Service]

    AuthDB[(Authentication DB)]
    UserDB[(User DB)]

    Customer --> Client
    Client -->|Registration or Login Request| Gateway
    Gateway --> Auth

    Auth -->|Credential Lookup or Creation| AuthDB
    AuthDB --> Auth

    Auth -->|Create Customer Profile| User
    User --> UserDB
    UserDB --> User
    User --> Auth

    Auth -->|Authentication Result and Tokens| Gateway
    Gateway --> Client
    Client --> Customer
```

## 3.3 Responsibilities

* Authentication Service manages credentials and token lifecycle.
* User Service manages customer profiles and addresses.
* Authentication DB stores authentication-related records.
* User DB stores profile and address records.
* API Gateway routes incoming requests.
* Authentication Service is responsible for issuing and validating authentication tokens.

## 3.4 Registration Failure Handling

Registration involves two service-owned data stores. It must not be treated as one distributed database transaction.

```mermaid
flowchart TD
    Start([Registration Request])
    Validate[Validate Registration Data]
    CreateCredentials[Create Credentials in Authentication DB]
    CallUser[Call User Service]
    CreateProfile[Create Customer Profile]
    Success[Mark Registration Complete]
    Failure[Record Incomplete Registration State]
    Retry[Retry or Reconcile Profile Creation]
    End([Registration Result])

    Start --> Validate
    Validate --> CreateCredentials
    CreateCredentials --> CallUser
    CallUser --> CreateProfile
    CreateProfile -->|Success| Success
    CreateProfile -->|Failure| Failure
    Failure --> Retry
    Retry --> CallUser
    Success --> End
```

The implementation must support safe retries and reconciliation of incomplete registrations. It must avoid creating duplicate customer profiles.

---

# 4. Product Catalog Component Interaction

## 4.1 Description

This diagram represents how product information, category information, and stock availability are retrieved.

Category management is part of Product Catalog Service. There is no separate Category Service or Category DB.

Product Catalog Service owns product and category information. Inventory Service owns stock information.

## 4.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]
    Catalog[Product Catalog Service]
    Inventory[Inventory Service]

    CatalogDB[(Catalog DB)]
    InventoryDB[(Inventory DB)]

    Customer --> Client
    Client -->|Product Listing Request| Gateway
    Gateway --> Catalog

    Catalog --> CatalogDB
    CatalogDB --> Catalog

    Catalog -->|Retrieve Stock Availability| Inventory
    Inventory --> InventoryDB
    InventoryDB --> Inventory
    Inventory --> Catalog

    Catalog -->|Product Response with Availability| Gateway
    Gateway --> Client
    Client --> Customer
```

## 4.3 Responsibilities

* Product Catalog Service manages products and categories.
* Catalog DB stores product and category records.
* Inventory Service provides stock availability.
* Inventory DB stores stock and reservation records.
* Product Catalog Service prepares the product response.

## 4.4 Interaction Rules

* Category creation, update, retrieval, and deletion are handled by Product Catalog Service.
* Product Catalog Service owns product-category relationships.
* Inventory Service is the source of truth for stock availability.
* Product Catalog Service must not directly access Inventory DB.
* Stock availability displayed to customers is informational and may change before checkout.

---

# 5. Cart Management Component Interaction

## 5.1 Description

This diagram represents interactions between Cart Service, Product Catalog Service, Inventory Service, Pricing Service, and Promotion Service.

Cart Service owns cart information. It obtains product details, stock availability, pricing, and coupon validation through service APIs.

## 5.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Cart[Cart Service]
    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Pricing[Pricing Service]
    Promotion[Promotion Service]

    CartDB[(Cart DB)]

    Customer --> Client
    Client -->|Cart Request| Gateway
    Gateway --> Cart

    Cart -->|Validate Product| Catalog
    Catalog --> Cart

    Cart -->|Check Stock Availability| Inventory
    Inventory --> Cart

    Cart --> CartDB
    CartDB --> Cart

    Cart -->|Calculate Cart Amount| Pricing
    Pricing --> Cart

    Cart -->|Validate Coupon| Promotion
    Promotion --> Cart

    Cart --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 5.3 Responsibilities

* Cart Service manages carts and cart items.
* Product Catalog Service validates product information.
* Inventory Service provides current stock availability.
* Pricing Service calculates cart pricing.
* Promotion Service validates coupon eligibility.
* Cart DB stores cart information.

## 5.4 Interaction Rules

* Cart Service owns cart data.
* Cart operations must validate product references.
* Stock checks during cart operations are informational.
* Adding an item to a cart does not reserve stock.
* Inventory reservation is performed during checkout.
* Final payable amount is calculated by backend services, not trusted from customer-submitted totals.

---

# 6. Wishlist Component Interaction

## 6.1 Description

This diagram represents interactions between Wishlist Service and Product Catalog Service.

Wishlist Service owns wishlist records, while Product Catalog Service validates product references.

## 6.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Wishlist[Wishlist Service]
    Catalog[Product Catalog Service]

    WishlistDB[(Wishlist DB)]

    Customer --> Client
    Client -->|Wishlist Request| Gateway
    Gateway --> Wishlist

    Wishlist -->|Validate Product| Catalog
    Catalog --> Wishlist

    Wishlist --> WishlistDB
    WishlistDB --> Wishlist

    Wishlist --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 6.3 Responsibilities

* Wishlist Service manages wishlist records.
* Product Catalog Service validates product information.
* Wishlist DB stores wishlist and wishlist item records.

## 6.4 Interaction Rules

* Wishlist Service owns wishlist data.
* Product references are validated through Product Catalog Service.
* Wishlist Service must not directly access Catalog DB.
* Wishlist operations must enforce customer ownership.

---

# 7. Checkout Component Interaction

## 7.1 Description

This diagram represents the interaction between multiple services during customer checkout.

Order Service coordinates the checkout workflow by communicating with User, Cart, Product Catalog, Inventory, Promotion, Pricing, and Payment Services.

Checkout is a distributed business workflow. It is not a distributed database transaction.

## 7.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Order[Order Service]
    User[User Service]
    Cart[Cart Service]
    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Promotion[Promotion Service]
    Pricing[Pricing Service]
    Payment[Payment Service]
    Notification[Notification Service]

    OrderDB[(Order DB)]

    Customer --> Client
    Client -->|Checkout Request| Gateway
    Gateway --> Order

    Order -->|Validate Customer and Address| User
    User --> Order

    Order -->|Retrieve Cart| Cart
    Cart --> Order

    Order -->|Validate Products| Catalog
    Catalog --> Order

    Order -->|Reserve Stock| Inventory
    Inventory --> Order

    Order -->|Validate Coupon| Promotion
    Promotion --> Order

    Order -->|Calculate Final Amount| Pricing
    Pricing --> Order

    Order --> OrderDB
    OrderDB --> Order

    Order -->|Initiate Payment| Payment
    Payment --> Order

    Order --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 7.3 Responsibilities

* Order Service coordinates checkout and owns order lifecycle.
* User Service validates customer and address information.
* Cart Service provides cart information.
* Product Catalog Service validates product references and product status.
* Inventory Service reserves stock.
* Promotion Service validates coupons and discounts.
* Pricing Service calculates the final payable amount.
* Payment Service initiates payment.
* Order DB stores order and checkout workflow information.
* Notification Service handles customer notifications.

## 7.4 Important Rules

* Order Service coordinates checkout.
* Order is created in `PENDING_PAYMENT` status before payment confirmation.
* Stock reservation must be concurrency-safe.
* Inventory Service owns stock reservation and release.
* Order Service owns order status.
* Payment Service owns payment status.
* Order amount must be calculated by backend services.
* Checkout must not trust customer-submitted totals.
* Cross-service operations must support failure handling.
* There is no distributed database transaction across services.
* Checkout progress and important operation results must be persisted.
* Failed checkout operations must use explicit compensation or recovery actions.
* Retrying a checkout request must not create duplicate orders or reservations.

## 7.5 Checkout Failure Handling

```mermaid
flowchart TD
    Start([Checkout Request])
    Validate[Validate Customer, Address and Cart]
    Reserve[Reserve Inventory]
    Promotion[Validate Promotion]
    Calculate[Calculate Final Amount]
    CreateOrder[Create Pending Order]
    InitiatePayment[Initiate Payment]
    Success[Return Payment Checkout Details]
    Failure[Record Checkout Failure]
    Compensate[Release Reservation or Perform Required Compensation]
    End([Checkout Result])

    Start --> Validate
    Validate --> Reserve
    Reserve -->|Success| Promotion
    Reserve -->|Failure| Failure

    Promotion -->|Valid| Calculate
    Promotion -->|Invalid| Failure

    Calculate --> CreateOrder
    CreateOrder --> InitiatePayment

    InitiatePayment -->|Success| Success
    InitiatePayment -->|Failure| Failure

    Failure --> Compensate
    Success --> End
    Compensate --> End
```

The implementation must define recovery behavior for each failure point. Compensation must be idempotent and must not incorrectly release stock associated with a successfully completed order.

---

# 8. Payment Component Interaction

## 8.1 Description

This diagram represents interactions between Payment Service, Order Service, Razorpay Test Mode, Payment DB, and Notification Service.

Payment Service owns payment attempts, payment status, provider references, and refund transactions.

Order Service owns order status.

## 8.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Payment[Payment Service]
    Order[Order Service]
    Razorpay[Razorpay Test Mode]
    PaymentDB[(Payment DB)]
    Notification[Notification Service]

    Customer --> Client
    Client -->|Payment Initiation| Gateway
    Gateway --> Payment

    Payment -->|Validate Order and Amount| Order
    Order --> Payment

    Payment --> PaymentDB
    PaymentDB --> Payment

    Payment -->|Create Provider Order| Razorpay
    Razorpay -->|Provider Order ID| Payment

    Payment -->|Return Checkout Details| Gateway
    Gateway --> Client

    Client -->|Customer Completes Payment| Razorpay

    Razorpay -->|Webhook Event| Payment
    Payment -->|Verify Provider Payment Status| Razorpay
    Razorpay --> Payment

    Payment -->|Persist Verified Payment Result| PaymentDB
    PaymentDB --> Payment

    Payment -->|Notify Order of Verified Result| Order
    Order --> Payment

    Payment -->|Request Payment Notification| Notification
```

## 8.3 Responsibilities

* Payment Service manages payment lifecycle and refund transactions.
* Order Service validates order details and updates order status.
* Razorpay Test Mode handles the payment provider workflow.
* Payment DB stores payment attempts, provider references, webhook events, and payment records.
* Notification Service handles payment-related notifications.

## 8.4 Payment Rules

* Initial integration uses Razorpay Standard Checkout Test Mode or a controlled mock.
* Currency is INR.
* Credit Card and Debit Card payment flows are tested using provider-approved test details.
* Automatic Capture is used as the selected initial payment configuration.
* Backend verifies captured payment status before treating payment as successful.
* Webhook signature verification is mandatory.
* Webhook events must be durably accepted before acknowledgment.
* Duplicate webhook processing must be prevented through idempotency.
* Payment and order statuses remain separate.
* Payment Service owns payment and refund transaction states.
* Order Service owns order lifecycle states.
* Late successful payments follow the approved automatic refund rule.
* Duplicate successful captures follow the approved automatic refund rule.
* Refund requests and results must be persisted and safely retryable.
* Real card numbers, CVV, PIN, and OTP must not be stored by the application.

## 8.5 Webhook Processing Interaction

```mermaid
flowchart TD
    Provider[Razorpay]
    Payment[Payment Service]
    Verify[Verify Webhook Signature]
    Check[Check Duplicate Event]
    Persist[Persist Webhook Event]
    Ack[Acknowledge Webhook]
    Process[Process Persisted Event]
    VerifyPayment[Verify Captured Payment Details]
    UpdatePayment[Update Payment State]
    NotifyOrder[Notify Order Service]
    PaymentDB[(Payment DB)]
    Order[Order Service]

    Provider --> Payment
    Payment --> Verify

    Verify -->|Invalid| Reject[Reject Event]
    Verify -->|Valid| Check

    Check -->|Duplicate| Ack
    Check -->|New Event| Persist

    Persist --> PaymentDB
    PaymentDB --> Ack

    Ack --> Process
    Process --> VerifyPayment
    VerifyPayment -->|Verified| UpdatePayment
    UpdatePayment --> PaymentDB
    UpdatePayment --> NotifyOrder
    NotifyOrder --> Order
```

A webhook must not be acknowledged as successfully accepted before its event has been durably stored. Event processing must be idempotent and recoverable.

---

# 9. Order Management Component Interaction

## 9.1 Description

Order Service owns order creation, order status, order history, and order lifecycle operations.

It communicates with other services to validate and execute order-related operations. It does not directly access other services' databases.

## 9.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Order[Order Service]
    User[User Service]
    Cart[Cart Service]
    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Payment[Payment Service]
    Notification[Notification Service]

    OrderDB[(Order DB)]

    Customer --> Client
    Client -->|Order Request or Order History| Gateway
    Gateway --> Order

    Order --> User
    User --> Order

    Order --> Cart
    Cart --> Order

    Order --> Catalog
    Catalog --> Order

    Order --> Inventory
    Inventory --> Order

    Order --> Payment
    Payment --> Order

    Order --> OrderDB
    OrderDB --> Order

    Order --> Notification

    Order --> Gateway
    Gateway --> Client
```

## 9.3 Responsibilities

* Order Service owns order records and lifecycle.
* User Service provides customer and address validation.
* Cart Service provides cart information.
* Product Catalog Service provides product validation.
* Inventory Service manages stock reservation and finalization.
* Payment Service provides payment status.
* Notification Service handles order-related notifications.
* Order DB stores order records and status history.

## 9.4 Interaction Rules

* Order status must not be directly updated by Payment Service.
* Payment Service communicates verified payment outcomes to Order Service.
* Order Service determines the appropriate order lifecycle transition.
* Inventory finalization or release is requested through Inventory Service.
* Order history is retrieved through Order Service APIs.
* Order operations must enforce customer ownership and authorization.
* Order state transitions must be validated and persisted.

---

# 10. Inventory Component Interaction

## 10.1 Description

This diagram represents how Inventory Service interacts with Order Service, Product Catalog Service, and its own database.

Inventory Service owns stock information, stock adjustments, and stock reservations.

## 10.2 Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Customer[Customer]
    Gateway[API Gateway]

    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Order[Order Service]

    InventoryDB[(Inventory DB)]

    Admin -->|Stock Adjustment Request| Gateway
    Gateway --> Inventory

    Customer -->|Checkout Request| Gateway
    Gateway --> Order

    Order -->|Reserve Stock| Inventory
    Inventory --> InventoryDB
    InventoryDB --> Inventory
    Inventory --> Order

    Order -->|Finalize or Release Reservation| Inventory
    Inventory --> InventoryDB
    InventoryDB --> Inventory

    Catalog -->|Product Reference or Validation| Inventory
    Inventory --> Catalog
```

## 10.3 Responsibilities

* Inventory Service owns stock information.
* Order Service requests stock reservation, finalization, and release.
* Product Catalog Service provides product references and validation.
* Inventory DB stores stock and reservation records.
* Administrators update stock through protected APIs.

## 10.4 Interaction Rules

* Inventory Service is the source of truth for stock.
* Stock reservation must be concurrency-safe.
* A cart operation does not reserve stock.
* Reservation operations must be idempotent.
* Reservation expiry and release must be handled through persisted state and recoverable processing.
* Inventory must not be updated directly by Order Service or Product Catalog Service.
* Only eligible returned items may be added back to sellable stock, according to the approved return and inventory rules.

---

# 11. Coupon and Pricing Component Interaction

## 11.1 Description

This diagram represents the interaction between Promotion Service, Pricing Service, Cart Service, and Order Service.

Promotion Service owns coupon and discount rules.

Pricing Service calculates product pricing, applicable taxes, shipping charges, discounts supplied by the promotion workflow, and payable totals according to the approved business rules.

## 11.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Cart[Cart Service]
    Promotion[Promotion Service]
    Pricing[Pricing Service]
    Order[Order Service]

    PromotionDB[(Promotion DB)]
    PricingDB[(Pricing DB)]

    Customer --> Client
    Client -->|Cart or Checkout Request| Gateway

    Gateway --> Cart
    Cart -->|Validate Coupon| Promotion
    Promotion --> PromotionDB
    PromotionDB --> Promotion
    Promotion --> Cart

    Cart -->|Calculate Cart Pricing| Pricing
    Pricing --> PricingDB
    PricingDB --> Pricing
    Pricing --> Cart

    Gateway --> Order
    Order -->|Validate Coupon| Promotion
    Promotion --> Order

    Order -->|Calculate Final Order Amount| Pricing
    Pricing --> Order
```

## 11.3 Responsibilities

* Promotion Service manages coupon and discount rules.
* Pricing Service calculates applicable pricing, taxes, shipping charges, and totals.
* Cart Service provides cart information.
* Order Service uses backend-calculated totals during checkout.
* Promotion DB stores promotion and coupon records.
* Pricing DB stores pricing and tax configuration owned by Pricing Service.

## 11.4 Interaction Rules

* Coupon validation is owned by Promotion Service.
* Final amount calculation is owned by Pricing Service.
* Cart totals are indicative until checkout validation.
* Order Service must use backend-calculated totals.
* Customer-submitted discount amounts, tax amounts, and totals must not be trusted.
* Promotion validation and pricing calculation must use consistent input data for a checkout attempt.

---

# 12. Return and Refund Component Interaction

## 12.1 Description

This diagram represents interactions between Return Service, Order Service, Payment Service, Inventory Service, and Notification Service.

Return Service owns the return workflow and return status.

Payment Service owns refund transactions and refund status.

Order Service owns order lifecycle and order information.

## 12.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Admin[Administrator]
    Client[Customer Web Application]
    Portal[Django Admin Portal]
    Gateway[API Gateway]

    Return[Return Service]
    Order[Order Service]
    Payment[Payment Service]
    Inventory[Inventory Service]
    Notification[Notification Service]

    ReturnDB[(Return DB)]

    Customer --> Client
    Client -->|Return Request| Gateway
    Gateway --> Return

    Return -->|Validate Order and Items| Order
    Order --> Return

    Return --> ReturnDB
    ReturnDB --> Return

    Admin --> Portal
    Portal --> Gateway
    Gateway --> Return

    Return -->|Eligible Returned Stock Update| Inventory
    Inventory --> Return

    Return -->|Refund Request| Payment
    Payment --> Return

    Return -->|Return Status Notification| Notification
```

## 12.3 Responsibilities

* Return Service manages return requests, approvals, and return status.
* Order Service validates order and item details.
* Inventory Service updates eligible returned stock.
* Payment Service handles applicable refund transactions.
* Notification Service informs the customer.
* Return DB stores return requests and status history.

## 12.4 Interaction Rules

* Return Service owns the return lifecycle.
* Payment Service owns refund transaction processing.
* Order Service remains the owner of order status.
* Return Service must validate return eligibility through Order Service APIs.
* Refund requests must be idempotent.
* Inventory updates must follow the approved return inspection and stock eligibility rules.
* A return approval must not be treated as proof that a refund has completed.
* Notification failures must not silently reverse a successful return or refund operation.

---

# 13. Review Component Interaction

## 13.1 Description

This diagram represents the interaction between Review Service, Product Catalog Service, Order Service, and Review DB.

Review Service owns product reviews and ratings.

Order Service validates purchase eligibility. Product Catalog Service validates product references.

## 13.2 Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Review[Review Service]
    Catalog[Product Catalog Service]
    Order[Order Service]

    ReviewDB[(Review DB)]

    Customer --> Client
    Client -->|Submit or Retrieve Review| Gateway
    Gateway --> Review

    Review -->|Validate Product| Catalog
    Catalog --> Review

    Review -->|Validate Purchase Eligibility| Order
    Order --> Review

    Review --> ReviewDB
    ReviewDB --> Review

    Review --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 13.3 Responsibilities

* Review Service manages reviews and ratings.
* Product Catalog Service validates product references.
* Order Service validates purchase eligibility.
* Review DB stores review records.

## 13.4 Interaction Rules

* Review Service owns review and rating records.
* Product references are validated through Product Catalog Service.
* Purchase eligibility is validated through Order Service APIs.
* Review Service must not directly access Order DB or Catalog DB.
* Review operations must enforce customer ownership and the approved review eligibility rules.

---

# 14. Notification Component Interaction

## 14.1 Description

This diagram represents how backend services request notifications.

Notification Service owns notification requests, delivery attempts, and delivery status.

Other services request notifications through Notification Service APIs. Notification Service integrates with the configured email provider or simulator.

## 14.2 Component Interaction Diagram

```mermaid
flowchart TD
    Order[Order Service]
    Payment[Payment Service]
    Return[Return Service]
    User[User Service]

    Notification[Notification Service]
    NotificationDB[(Notification DB)]
    Email[Email Provider or Simulator]

    Order -->|Order Notification Request| Notification
    Payment -->|Payment Notification Request| Notification
    Return -->|Return Notification Request| Notification

    Notification -->|Retrieve Recipient Details| User
    User --> Notification

    Notification --> NotificationDB
    NotificationDB --> Notification

    Notification -->|Send Email| Email
    Email -->|Delivery Result| Notification
    Notification --> NotificationDB
```

## 14.3 Responsibilities

* Notification Service manages notification requests.
* User Service provides required recipient information.
* Notification DB stores notification and delivery records.
* Email Provider or Simulator handles email delivery.

## 14.4 Interaction Rules

* Notification Service owns notification delivery.
* Business services must not integrate directly with the email provider.
* Notification requests and delivery attempts must be persisted.
* Failed notification delivery must support retry.
* Notification failure must not silently reverse successful business operations.
* Notification requests should be idempotent to avoid duplicate customer messages.

---

# 15. Django Admin Component Interaction

## 15.1 Description

This diagram represents how administrators interact with backend services through Django Admin.

Django Admin provides the administrative interface. The API Gateway routes protected administrative requests to the responsible microservices.

Django Admin does not directly access backend PostgreSQL databases.

## 15.2 Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Portal[Django Admin Portal]
    Gateway[FastAPI API Gateway]

    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Order[Order Service]
    Payment[Payment Service]
    Promotion[Promotion Service]
    Review[Review Service]
    Return[Return Service]
    User[User Service]

    Admin --> Portal
    Portal -->|Authenticated Admin API Request| Gateway

    Gateway --> Catalog
    Gateway --> Inventory
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Promotion
    Gateway --> Review
    Gateway --> Return
    Gateway --> User

    Catalog --> Gateway
    Inventory --> Gateway
    Order --> Gateway
    Payment --> Gateway
    Promotion --> Gateway
    Review --> Gateway
    Return --> Gateway
    User --> Gateway

    Gateway --> Portal
    Portal --> Admin
```

## 15.3 Responsibilities

* Django Admin provides the administrative user interface.
* API Gateway routes protected administrative requests.
* Backend services enforce business rules and authorization.
* Each microservice owns its own business data.
* Django Admin does not directly access backend PostgreSQL databases.

## 15.4 Interaction Rules

* Administrative requests must be authenticated and authorized.
* Gateway authentication does not replace service-level authorization.
* Each service validates permissions for its own operations.
* Administrative actions must be recorded where auditability is required.
* Category administration is handled by Product Catalog Service.
* Stock adjustments are handled by Inventory Service.
* Payment and refund operations are handled by Payment Service.
* Return approvals and workflow operations are handled by Return Service.

---

# 16. Reporting Component Interaction

## 16.1 Description

This diagram represents how reporting functionality retrieves business information for administrators.

The initial implementation does not introduce a separate Reporting microservice.

Django Admin uses protected APIs to retrieve information from the responsible services. Its backend may aggregate responses for administrative reports.

## 16.2 Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Portal[Django Admin Portal]
    Gateway[API Gateway]

    Order[Order Service]
    Payment[Payment Service]
    Catalog[Product Catalog Service]
    Inventory[Inventory Service]
    Promotion[Promotion Service]

    Admin --> Portal
    Portal -->|Protected Reporting Request| Gateway

    Gateway -->|Order Data Request| Order
    Order --> Gateway

    Gateway -->|Payment and Refund Data Request| Payment
    Payment --> Gateway

    Gateway -->|Product Data Request| Catalog
    Catalog --> Gateway

    Gateway -->|Stock Data Request| Inventory
    Inventory --> Gateway

    Gateway -->|Coupon Usage Request| Promotion
    Promotion --> Gateway

    Gateway --> Portal
    Portal -->|Display Aggregated Report| Admin
```

## 16.3 Responsibilities

* Django Admin provides the reporting interface.
* Django Admin backend coordinates authorized reporting API requests.
* Order Service provides order information.
* Payment Service provides payment and refund information.
* Product Catalog Service provides product information.
* Inventory Service provides stock information.
* Promotion Service provides coupon usage information.

The initial implementation uses synchronous API aggregation. A separate analytics platform or Reporting microservice is outside the initial scope.

## 16.4 Interaction Rules

* Reporting data is retrieved through protected service APIs.
* Reporting functionality must not directly query service-owned databases.
* Each service remains the source of truth for its own data.
* Reports may combine responses from multiple services.
* Reporting aggregation failures must be handled without misrepresenting incomplete data as a complete report.

---

# 17. Component Communication Rules

The following rules must be followed during implementation:

1. API Gateway is the primary entry point for customer-facing requests.
2. Django Admin communicates through protected backend APIs.
3. Backend services communicate through synchronous HTTP APIs initially.
4. Each service owns its logical PostgreSQL database.
5. One PostgreSQL container/server initially hosts the 13 logical databases.
6. No direct cross-service database access is permitted.
7. Category management belongs to Product Catalog Service.
8. Core business logic belongs to the responsible microservice.
9. Pydantic v2 is used for request and response validation.
10. SQLAlchemy 2.x is used for ORM operations.
11. Psycopg 3 is used as the PostgreSQL driver.
12. Alembic is used for independent service database migrations.
13. HTTPX is used for inter-service HTTP communication.
14. Critical operations must support idempotency.
15. Service calls must have appropriate timeouts.
16. Partial failures must be handled explicitly.
17. Checkout must use persisted workflow state and recovery mechanisms.
18. Inventory reservations must be concurrency-safe.
19. Payment confirmation requires verified captured payment status.
20. Webhook events must be signature-verified and processed idempotently.
21. Payment and order statuses must remain separate.
22. Return Service owns the return workflow.
23. Payment Service owns refund transactions.
24. Notification Service owns notification delivery.
25. Notification failures must not silently reverse successful business operations.
26. Services must not assume a distributed database transaction.
27. Correlation IDs should be propagated across service calls for traceability.
28. Retry logic must be limited to appropriate transient failures and safe operations.

---

# 18. Architecture Constraints

The initial implementation follows these approved architectural decisions:

* Microservices architecture.
* Monorepo repository organization.
* FastAPI API Gateway.
* FastAPI backend business services.
* 13 business microservices.
* Product Catalog Service owns product and category management.
* No separate Category Service.
* No mandatory Reporting Service initially.
* Django Admin communicates through protected APIs.
* One PostgreSQL container/server initially.
* 13 separate logical PostgreSQL databases.
* Service-specific database credentials and permissions.
* No cross-service database access.
* SQLAlchemy 2.x.
* Psycopg 3.
* Independent Alembic migration histories.
* Pydantic v2.
* Synchronous HTTP communication using HTTPX.
* No message broker mandatory in the initial implementation.
* Persisted and recoverable processing for critical background work.
* Docker and Docker Compose for local development.
* Jenkins CI.
* Razorpay Standard Checkout Test Mode or a controlled mock.
* INR as the initial currency.
* Production deployment is outside the initial local-demo scope.

---

# 19. Open Design Decisions

The following business or implementation details require confirmation against the approved SRS and user stories before implementation:

* Exact checkout workflow state transitions.
* Inventory reservation expiry duration and recovery policy.
* Final order state transition rules.
* Return-window duration and eligibility conditions.
* GST rates and product tax classifications.
* Shipping configuration values and calculation rules.
* Email testing provider or simulator.
* Detailed reporting fields and aggregation requirements.
* Operational retry limits and background worker polling intervals.
* Local resource allocation for the services and shared PostgreSQL container.

The following are already established architecture decisions and must not be reopened as unresolved choices in this document:

* Microservices architecture.
* The 13 business service boundaries.
* Category management within Product Catalog Service.
* No mandatory Reporting Service initially.
* One PostgreSQL container/server with separate logical databases.
* Synchronous HTTP communication initially.
* No mandatory message broker initially.
* Django Admin access through protected APIs.

Any change to an approved architecture decision must follow formal change control.

---

# 20. Document Approval

**Document ID:** EC-CID-001
**Document Name:** Component Interaction Diagram Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, service ownership, database boundaries, or architecture decisions must be reviewed and formally approved before implementation.

## 20.1 Version History

| Version | Description                                                                                                                                                                      | Status                   |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| 1.0     | Initial Component Interaction Diagram Document                                                                                                                                   | Draft for Review         |
| 1.1     | Corrected service boundaries, database architecture, reporting approach, checkout coordination, payment handling, and component interactions to align with approved architecture | Revised Draft for Review |
