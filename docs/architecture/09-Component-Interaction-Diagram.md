# Component Interaction Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-CID-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices Architecture  
**API Version:** `/api/v1/`  
**Business Model:** Single Vendor  
**Currency:** INR  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to describe the interactions and dependencies between the major components of the E-Commerce Backend API.

The Component Interaction Diagram illustrates how different application components communicate to complete business operations.

It provides an understanding of:

- Component responsibilities.
- Communication between services.
- Database interactions.
- External system integrations.
- Customer request processing.
- Administrative operations.
- Inter-service dependencies.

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

---

# 2. Overall Component Interaction Diagram

## 2.1 Description

The overall component interaction diagram represents the high-level communication between the customer application, API Gateway, backend microservices, databases, Django Admin Portal, and external integrations.

The API Gateway acts as the entry point for customer-facing requests.

Backend services communicate through synchronous HTTP APIs.

Each database-owning service manages its own PostgreSQL instance.

### Component Interaction Diagram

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

    subgraph ServiceLayer["Backend Microservices Layer"]
        Auth[Authentication Service]
        User[User Service]
        Product[Product Catalog Service]
        Category[Category Service]
        Inventory[Inventory Service]
        Cart[Cart Service]
        Wishlist[Wishlist Service]
        Order[Order Service]
        Payment[Payment Service]
        Pricing[Pricing Service]
        Promotion[Promotion Service]
        Review[Review Service]
        Return[Return Service]
        Notification[Notification Service]
    end

    subgraph DatabaseLayer["Service-Owned PostgreSQL Databases"]
        AuthDB[(Authentication DB)]
        UserDB[(User DB)]
        ProductDB[(Product DB)]
        CategoryDB[(Category DB)]
        InventoryDB[(Inventory DB)]
        CartDB[(Cart DB)]
        WishlistDB[(Wishlist DB)]
        OrderDB[(Order DB)]
        PaymentDB[(Payment DB)]
        PricingDB[(Pricing DB)]
        PromotionDB[(Promotion DB)]
        ReviewDB[(Review DB)]
        ReturnDB[(Return DB)]
        NotificationDB[(Notification DB)]
    end

    subgraph ExternalSystems["External Integrations"]
        Razorpay[Razorpay Test Mode]
        Email[Email Provider]
        Shipping[Shipping Provider or Simulator]
    end

    Customer --> WebApp
    Admin --> AdminPortal

    WebApp --> Gateway
    AdminPortal --> Gateway

    Gateway --> Auth
    Gateway --> User
    Gateway --> Product
    Gateway --> Category
    Gateway --> Inventory
    Gateway --> Cart
    Gateway --> Wishlist
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Pricing
    Gateway --> Promotion
    Gateway --> Review
    Gateway --> Return

    Auth --> AuthDB
    User --> UserDB
    Product --> ProductDB
    Category --> CategoryDB
    Inventory --> InventoryDB
    Cart --> CartDB
    Wishlist --> WishlistDB
    Order --> OrderDB
    Payment --> PaymentDB
    Pricing --> PricingDB
    Promotion --> PromotionDB
    Review --> ReviewDB
    Return --> ReturnDB
    Notification --> NotificationDB

    Product --> Category
    Product --> Inventory
    Cart --> Product
    Cart --> Inventory
    Cart --> Pricing
    Cart --> Promotion

    Wishlist --> Product

    Order --> User
    Order --> Cart
    Order --> Product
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

    Review --> Product
    Review --> Order

    Notification --> Email
    Order --> Shipping
```

## 2.2 Interaction Rules

- Customer requests enter through the API Gateway.
- Django Admin communicates with backend services through protected APIs.
- Backend services communicate using synchronous HTTP.
- Each service accesses only its own database.
- External provider integrations are handled by the responsible service.
- The API Gateway does not contain core business logic.
- No message broker is included in the initial architecture.

---

# 3. Customer Authentication Component Interaction

## 3.1 Description

This diagram represents interactions between the customer application, API Gateway, Authentication Service, User Service, and their databases.

### Component Interaction Diagram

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

    Auth -->|Credential Lookup| AuthDB
    AuthDB -->|Credential Information| Auth

    Auth -->|Create Customer Profile| User
    User --> UserDB
    UserDB --> User
    User --> Auth

    Auth -->|Authentication Result and Tokens| Gateway
    Gateway --> Client
    Client --> Customer
```

## 3.2 Responsibilities

- Authentication Service handles credentials and token management.
- User Service manages customer profile information.
- Authentication DB stores authentication-related records.
- User DB stores customer profile and address records.
- API Gateway routes incoming requests.

---

# 4. Product Catalog Component Interaction

## 4.1 Description

This diagram represents how product information is retrieved with category and inventory information.

### Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]
    Product[Product Catalog Service]
    Category[Category Service]
    Inventory[Inventory Service]
    ProductDB[(Product DB)]
    CategoryDB[(Category DB)]
    InventoryDB[(Inventory DB)]

    Customer --> Client
    Client -->|Product Listing Request| Gateway
    Gateway --> Product

    Product --> ProductDB
    ProductDB --> Product

    Product --> Category
    Category --> CategoryDB
    CategoryDB --> Category
    Category --> Product

    Product --> Inventory
    Inventory --> InventoryDB
    InventoryDB --> Inventory
    Inventory --> Product

    Product --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 4.2 Responsibilities

- Product Catalog Service manages product information.
- Category Service manages product categories.
- Inventory Service provides stock availability.
- Product Catalog Service prepares the product response.

---

# 5. Cart Management Component Interaction

## 5.1 Description

This diagram represents interactions between Cart Service, Product Catalog Service, Inventory Service, Pricing Service, and Promotion Service.

### Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Cart[Cart Service]
    Product[Product Catalog Service]
    Inventory[Inventory Service]
    Pricing[Pricing Service]
    Promotion[Promotion Service]

    CartDB[(Cart DB)]

    Customer --> Client
    Client -->|Cart Request| Gateway
    Gateway --> Cart

    Cart -->|Validate Product| Product
    Product --> Cart

    Cart -->|Check Availability| Inventory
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

## 5.2 Responsibilities

- Cart Service manages cart and cart items.
- Product Catalog Service validates products.
- Inventory Service checks available stock.
- Pricing Service calculates applicable pricing.
- Promotion Service validates coupons and discounts.
- Cart DB stores cart information.

---

# 6. Wishlist Component Interaction

## 6.1 Description

This diagram represents interactions between Wishlist Service and Product Catalog Service.

### Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]
    Wishlist[Wishlist Service]
    Product[Product Catalog Service]
    WishlistDB[(Wishlist DB)]

    Customer --> Client
    Client -->|Wishlist Request| Gateway
    Gateway --> Wishlist

    Wishlist -->|Validate Product| Product
    Product --> Wishlist

    Wishlist --> WishlistDB
    WishlistDB --> Wishlist

    Wishlist --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 6.2 Responsibilities

- Wishlist Service manages wishlist records.
- Product Catalog Service validates product information.
- Wishlist DB stores wishlist and wishlist item records.

---

# 7. Checkout Component Interaction

## 7.1 Description

This diagram represents the interaction between multiple services during customer checkout.

### Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Order[Order Service]
    User[User Service]
    Cart[Cart Service]
    Product[Product Catalog Service]
    Inventory[Inventory Service]
    Pricing[Pricing Service]
    Promotion[Promotion Service]
    Payment[Payment Service]

    OrderDB[(Order DB)]

    Customer --> Client
    Client -->|Checkout Request| Gateway
    Gateway --> Order

    Order -->|Validate Customer and Address| User
    User --> Order

    Order -->|Retrieve Cart| Cart
    Cart --> Order

    Order -->|Validate Products| Product
    Product --> Order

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

## 7.2 Responsibilities

- Order Service coordinates checkout.
- User Service validates customer and address information.
- Cart Service provides cart information.
- Product Catalog Service validates products.
- Inventory Service reserves stock.
- Promotion Service validates discounts.
- Pricing Service calculates final payable amount.
- Payment Service initiates payment.
- Order DB stores order information.

## 7.3 Important Rules

- The order is created in `PENDING_PAYMENT` status.
- Stock reservation must be concurrency-safe.
- Order amount must be calculated by backend services.
- Checkout must not trust customer-submitted totals.
- Cross-service operations must support failure handling.
- There is no distributed database transaction across services.

---

# 8. Payment Component Interaction

## 8.1 Description

This diagram represents the interaction between Payment Service, Order Service, Razorpay, Payment DB, and Notification Service.

### Component Interaction Diagram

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
    Payment -->|Verify Payment and Capture Status| Razorpay
    Razorpay --> Payment

    Payment -->|Verified Captured Payment| Order
    Order --> Payment

    Payment --> Notification
    Notification --> Payment

    Payment --> PaymentDB
```

## 8.2 Responsibilities

- Payment Service manages payment lifecycle.
- Order Service validates order details and updates order status.
- Razorpay handles the payment provider workflow.
- Payment DB stores payment attempts and payment records.
- Notification Service handles payment notifications.

## 8.3 Payment Rules

- Razorpay Standard Checkout is used.
- Initial integration uses Test Mode.
- Currency is INR.
- Credit Card and Debit Card are supported in Version 1.
- Automatic Capture is selected.
- Backend verifies captured payment status before order confirmation.
- Webhook signature verification is mandatory.
- Duplicate webhook processing must be prevented.
- Late successful payments follow the automatic refund rule.
- Duplicate successful captures follow the automatic refund rule.
- Payment and order statuses remain separate.

---

# 9. Inventory Component Interaction

## 9.1 Description

This diagram represents how Inventory Service interacts with Order Service, Product Catalog Service, and its own database.

### Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Customer[Customer]
    Gateway[API Gateway]

    Product[Product Catalog Service]
    Inventory[Inventory Service]
    Order[Order Service]

    InventoryDB[(Inventory DB)]

    Admin -->|Stock Adjustment| Gateway
    Gateway --> Inventory

    Customer -->|Checkout| Gateway
    Gateway --> Order

    Order -->|Reserve Stock| Inventory
    Inventory --> InventoryDB
    InventoryDB --> Inventory
    Inventory --> Order

    Order -->|Finalize or Release Reservation| Inventory
    Inventory --> InventoryDB

    Product -->|Product Reference or Validation| Inventory
    Inventory --> Product
```

## 9.2 Responsibilities

- Inventory Service owns stock information.
- Order Service requests stock reservation and release.
- Product Catalog Service provides product information.
- Inventory DB stores stock and reservation records.
- Administrator updates stock through protected APIs.

---

# 10. Coupon and Pricing Component Interaction

## 10.1 Description

This diagram represents the interaction between Promotion Service, Pricing Service, Cart Service, and Order Service.

### Component Interaction Diagram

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

## 10.2 Responsibilities

- Promotion Service manages coupon rules.
- Pricing Service calculates GST, shipping, discounts, and totals.
- Cart Service provides cart information.
- Order Service uses backend-calculated totals during checkout.

---

# 11. Review Component Interaction

## 11.1 Description

This diagram represents the interaction between Review Service, Product Catalog Service, Order Service, and Review DB.

### Component Interaction Diagram

```mermaid
flowchart TD
    Customer[Customer]
    Client[Customer Web Application]
    Gateway[API Gateway]

    Review[Review Service]
    Product[Product Catalog Service]
    Order[Order Service]

    ReviewDB[(Review DB)]

    Customer --> Client
    Client -->|Submit Review| Gateway
    Gateway --> Review

    Review -->|Validate Product| Product
    Product --> Review

    Review -->|Validate Purchase Eligibility| Order
    Order --> Review

    Review --> ReviewDB
    ReviewDB --> Review

    Review --> Gateway
    Gateway --> Client
    Client --> Customer
```

## 11.2 Responsibilities

- Review Service manages reviews and ratings.
- Product Catalog Service validates product references.
- Order Service validates purchase eligibility.
- Review DB stores review records.

---

# 12. Return and Refund Component Interaction

## 12.1 Description

This diagram represents interactions between Return Service, Order Service, Payment Service, Inventory Service, and Notification Service.

### Component Interaction Diagram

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

    Return -->|Validate Order| Order
    Order --> Return

    Return --> ReturnDB
    ReturnDB --> Return

    Admin --> Portal
    Portal --> Gateway
    Gateway --> Return

    Return -->|Approved Return Inventory Update| Inventory
    Inventory --> Return

    Return -->|Refund Coordination| Payment
    Payment --> Return

    Return --> Notification
    Notification --> Return
```

## 12.2 Responsibilities

- Return Service manages return requests.
- Order Service validates order and item details.
- Inventory Service updates eligible returned stock.
- Payment Service handles applicable refunds.
- Notification Service informs the customer.
- Return DB stores return requests and their status history.

---

# 13. Notification Component Interaction

## 13.1 Description

This diagram represents how backend services request notifications.

### Component Interaction Diagram

```mermaid
flowchart TD
    Order[Order Service]
    Payment[Payment Service]
    Return[Return Service]
    User[User Service]

    Notification[Notification Service]
    NotificationDB[(Notification DB)]
    Email[Email Provider]

    Order -->|Order Event Notification Request| Notification
    Payment -->|Payment Event Notification Request| Notification
    Return -->|Return Event Notification Request| Notification

    Notification -->|Retrieve Recipient Details| User
    User --> Notification

    Notification --> NotificationDB
    NotificationDB --> Notification

    Notification -->|Send Email| Email
    Email --> Notification
```

## 13.2 Responsibilities

- Notification Service manages notification requests.
- User Service provides required recipient information.
- Notification DB stores notification and delivery records.
- Email Provider handles email delivery.

---

# 14. Django Admin Component Interaction

## 14.1 Description

This diagram represents how administrators interact with the backend through Django Admin.

### Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Portal[Django Admin Portal]
    Gateway[FastAPI API Gateway]

    Product[Product Catalog Service]
    Category[Category Service]
    Inventory[Inventory Service]
    Order[Order Service]
    Payment[Payment Service]
    Promotion[Promotion Service]
    Review[Review Service]
    Return[Return Service]
    Reporting[Reporting Component]

    Admin --> Portal
    Portal --> Gateway

    Gateway --> Product
    Gateway --> Category
    Gateway --> Inventory
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Promotion
    Gateway --> Review
    Gateway --> Return
    Gateway --> Reporting

    Product --> Gateway
    Category --> Gateway
    Inventory --> Gateway
    Order --> Gateway
    Payment --> Gateway
    Promotion --> Gateway
    Review --> Gateway
    Return --> Gateway
    Reporting --> Gateway

    Gateway --> Portal
    Portal --> Admin
```

## 14.2 Responsibilities

- Django Admin provides the administrative user interface.
- API Gateway routes protected administrative requests.
- Backend services enforce business rules and authorization.
- Django Admin does not directly access backend PostgreSQL databases.

---

# 15. Reporting Component Interaction

## 15.1 Description

This diagram represents how reporting functionality retrieves business information from backend services.

### Component Interaction Diagram

```mermaid
flowchart TD
    Admin[Administrator]
    Portal[Django Admin Portal]
    Gateway[API Gateway]

    Order[Order Service]
    Payment[Payment Service]
    Product[Product Catalog Service]
    Inventory[Inventory Service]
    Promotion[Promotion Service]
    Reporting[Reporting Component]

    Admin --> Portal
    Portal --> Gateway
    Gateway --> Reporting

    Reporting -->|Order Information| Order
    Order --> Reporting

    Reporting -->|Payment Information| Payment
    Payment --> Reporting

    Reporting -->|Product Information| Product
    Product --> Reporting

    Reporting -->|Stock Information| Inventory
    Inventory --> Reporting

    Reporting -->|Coupon Information| Promotion
    Promotion --> Reporting

    Reporting --> Gateway
    Gateway --> Portal
    Portal --> Admin
```

## 15.2 Responsibilities

- Reporting Component aggregates information through authorized service APIs.
- Order Service provides order information.
- Payment Service provides payment and refund information.
- Product Catalog Service provides product information.
- Inventory Service provides stock information.
- Promotion Service provides coupon usage information.

The initial implementation uses synchronous API aggregation. A separate analytics platform is outside the initial scope.

---

# 16. Component Communication Rules

The following rules must be followed during implementation:

1. API Gateway is the primary entry point for customer-facing requests.
2. Django Admin communicates through protected backend APIs.
3. Backend services communicate through synchronous HTTP.
4. Each service owns its PostgreSQL database.
5. No direct cross-service database access is permitted.
6. Core business logic belongs to the responsible microservice.
7. Pydantic v2 is used for request and response validation.
8. SQLAlchemy 2.x is used for ORM operations.
9. Psycopg 3 is used as the PostgreSQL driver.
10. Alembic is used for database migrations.
11. HTTPX is used for inter-service HTTP communication.
12. Critical operations must support idempotency.
13. Service calls must have appropriate timeouts.
14. Partial failures must be handled explicitly.
15. Payment confirmation requires verified captured payment status.
16. Webhook events must be signature-verified and processed idempotently.
17. Payment and order statuses must remain separate.
18. Notification failures must not silently reverse successful business operations.

---

# 17. Architecture Constraints

The initial implementation follows these architectural decisions:

- Microservices architecture.
- FastAPI API Gateway.
- FastAPI backend services.
- Pydantic v2.
- PostgreSQL with separate instances for database-owning services.
- SQLAlchemy 2.x.
- Psycopg 3.
- Alembic migrations.
- Synchronous HTTP communication.
- No message broker initially.
- Django Admin communicates through protected APIs.
- Monorepo repository organization.
- Docker and Docker Compose.
- Jenkins CI.
- Razorpay Standard Checkout Test Mode.

---

# 18. Open Design Decisions

The following decisions require final confirmation before implementation:

- Final service dependency boundaries.
- Checkout orchestration and compensation strategy.
- Inventory reservation expiry and release mechanism.
- Final order state transitions.
- Return-window duration.
- GST rates and product tax classifications.
- Shipping configuration values.
- Shipping provider or simulator.
- Email testing provider.
- Reporting aggregation strategy.
- Local resource allocation for multiple PostgreSQL instances.

These decisions must be reviewed against the approved SRS and user stories.

---

# 19. Document Approval

**Document ID:** EC-CID-001  
**Document Name:** Component Interaction Diagram Document  
**Version:** 1.0  
**Status:** Draft for Review  

**Prepared By:** Project Development Team  

**Reviewed By:** Pending  

**Approved By:** Pending  

**Approval Date:** Pending  

**Change Control:** Any change affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.