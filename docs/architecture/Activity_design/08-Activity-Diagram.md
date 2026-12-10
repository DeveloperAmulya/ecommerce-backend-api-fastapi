# Activity Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System
**Project ID:** EC-001
**Document ID:** EC-AD-001
**Version:** 1.1
**Status:** Revised Draft for Review
**Architecture Style:** Microservices
**API Version:** `/api/v1/`
**Business Model:** Single Vendor
**Currency:** INR

---

# 1. Introduction

## 1.1 Purpose

This document describes the major business workflows of the E-Commerce Backend API using UML Activity Diagrams.

The diagrams represent activities, decisions, alternate flows, service interactions, and completion points. They provide a workflow reference for implementation and testing.

## 1.2 Scope

This document covers:

1. Customer Registration
2. Customer Login
3. Product Browsing
4. Product Search
5. Add Product to Cart
6. Update Cart Quantity
7. Wishlist Management
8. Checkout
9. Payment Initiation
10. Successful Payment
11. Failed or Expired Payment
12. Payment Reconciliation
13. Order Cancellation
14. Coupon Application
15. Product Review Submission
16. Return Request
17. Refund Processing
18. Admin Product Management
19. Inventory Management
20. Order Notifications

## 1.3 Architecture and Workflow Principles

* The API Gateway is the entry point for external client requests.
* Each microservice owns its business logic and database.
* Services communicate through authenticated REST APIs.
* No service directly accesses another service's database.
* Category functionality belongs to Catalog Service.
* Pricing calculations belong to Pricing Service.
* Coupon validation belongs to Promotion Service.
* Inventory Service owns stock and reservation operations.
* Order Service owns the order lifecycle.
* Payment Service owns payment and refund transaction states.
* Return Service owns the return workflow.
* Notification Service owns notification delivery.
* Django Admin Portal accesses protected APIs through the API Gateway.
* Cross-service workflows must handle partial failures and support safe retries.
* Payment and inventory operations must be idempotent where applicable.

---

# 2. Customer Registration Activity Diagram

## 2.1 Description

This activity describes customer registration.

Authentication Service owns authentication credentials. User Service owns customer profiles and addresses. Registration requires coordination between these services.

## 2.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Registration Page]
    B --> C[Enter Registration Details]
    C --> D[Submit Registration]
    D --> E[API Gateway Validates Request]
    E --> F[Authentication Service Validates Input]
    F --> G{Input Valid?}
    G -- No --> H[Return Validation Errors]
    H --> C
    G -- Yes --> I[Check Email Availability]
    I --> J{Email Already Exists?}
    J -- Yes --> K[Return Email Already Registered]
    K --> C
    J -- No --> L[Hash Password]
    L --> M[Create Authentication Credentials]
    M --> N[Request User Service to Create Profile]
    N --> O{Profile Created?}
    O -- Yes --> P[Mark Registration Complete]
    P --> Q[Return Registration Success]
    Q --> R([End])
    O -- No --> S[Record Incomplete Registration State]
    S --> T[Schedule Safe Retry or Reconciliation]
    T --> U[Return Appropriate Registration Status]
    U --> R
```

**Responsibility:** API Gateway, Authentication Service, User Service.

**Important:** Authentication credentials and customer profiles must not be stored in a shared database. Partial registration failures must be recoverable.

---

# 3. Customer Login Activity Diagram

## 3.1 Description

This activity describes customer authentication using email and password.

Authentication Service verifies credentials and manages token issuance and refresh-token records.

## 3.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Login Page]
    B --> C[Enter Email and Password]
    C --> D[Submit Login]
    D --> E[API Gateway Receives Request]
    E --> F[Authentication Service Validates Input]
    F --> G{Input Valid?}
    G -- No --> H[Return Validation Error]
    H --> C
    G -- Yes --> I[Retrieve Credentials]
    I --> J[Verify Password Hash]
    J --> K{Credentials Valid?}
    K -- No --> L[Return Authentication Error]
    L --> C
    K -- Yes --> M[Check Account Status]
    M --> N{Account Allowed to Login?}
    N -- No --> O[Reject Login]
    O --> Z([End])
    N -- Yes --> P[Generate Access Token]
    P --> Q[Generate Refresh Token]
    Q --> R[Store Refresh Token Record Securely]
    R --> S[Return Authentication Response]
    S --> T[Customer Logged In]
    T --> Z
```

**Responsibility:** API Gateway and Authentication Service.

**Important:** Token validation at the Gateway does not replace service-level authorization.

---

# 4. Product Browsing Activity Diagram

## 4.1 Description

This activity describes how customers browse active products and view their availability.

Catalog Service owns product and category information. Inventory Service owns stock information.

## 4.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Listing]
    B --> C[Request Product Information]
    C --> D[API Gateway Routes Request]
    D --> E[Catalog Service Retrieves Active Products]
    E --> F[Retrieve Category Information]
    F --> G[Request Inventory Availability]
    G --> H[Inventory Service Returns Availability]
    H --> I[Prepare Product Response]
    I --> J{Products Available?}
    J -- Yes --> K[Display Product Listing]
    J -- No --> L[Display No Products Available]
    K --> M{Customer Selects Product?}
    M -- Yes --> N[Request Product Details]
    N --> O[Display Product Details]
    O --> Z([End])
    M -- No --> Z
    L --> Z
```

**Responsibility:** Catalog Service and Inventory Service.

**Important:** Product availability shown during browsing is informational. Final stock validation occurs during checkout.

---

# 5. Product Search Activity Diagram

## 5.1 Description

This activity describes searching for products using search terms and optional filters.

## 5.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Search]
    B --> C[Enter Search Term]
    C --> D[Select Optional Filters]
    D --> E[Submit Search]
    E --> F[API Gateway Routes Request]
    F --> G[Catalog Service Validates Parameters]
    G --> H{Parameters Valid?}
    H -- No --> I[Return Validation Error]
    I --> C
    H -- Yes --> J[Execute Product Search]
    J --> K{Matching Products Found?}
    K -- Yes --> L[Return Search Results]
    K -- No --> M[Return Empty Search Results]
    L --> N[Display Results]
    M --> N
    N --> Z([End])
```

**Responsibility:** Catalog Service.

---

# 6. Add Product to Cart Activity Diagram

## 6.1 Description

This activity describes adding a product to a customer's cart.

Cart Service owns cart data. Catalog Service validates product information, and Inventory Service provides current availability.

## 6.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Select Product]
    B --> C[Enter Quantity]
    C --> D[Submit Add to Cart]
    D --> E[API Gateway Validates Authentication]
    E --> F[Cart Service Validates Request]
    F --> G[Request Product Information]
    G --> H{Product Active?}
    H -- No --> I[Return Product Unavailable]
    I --> Z([End])
    H -- Yes --> J[Request Inventory Availability]
    J --> K{Availability Sufficient?}
    K -- No --> L[Return Insufficient Stock]
    L --> Z
    K -- Yes --> M[Retrieve Existing Cart]
    M --> N{Product Already in Cart?}
    N -- Yes --> O[Update Cart Item Quantity]
    N -- No --> P[Create Cart Item]
    O --> Q[Save Updated Cart]
    P --> Q
    Q --> R[Return Updated Cart]
    R --> Z
```

**Responsibility:** Cart Service, Catalog Service, Inventory Service.

**Important:** The availability check here does not reserve stock. Inventory Service performs the authoritative reservation during checkout.

---

# 7. Update Cart Quantity Activity Diagram

## 7.1 Description

This activity describes changing the quantity of an existing cart item.

## 7.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Shopping Cart]
    B --> C[Select Cart Item]
    C --> D[Enter New Quantity]
    D --> E[Submit Quantity Update]
    E --> F[Cart Service Validates Ownership and Quantity]
    F --> G{Request Valid?}
    G -- No --> H[Return Validation Error]
    H --> D
    G -- Yes --> I[Request Product and Stock Availability]
    I --> J{Product Active and Availability Sufficient?}
    J -- No --> K[Return Availability Error]
    K --> D
    J -- Yes --> L[Update Cart Item]
    L --> M[Recalculate Cart Summary]
    M --> N[Return Updated Cart]
    N --> Z([End])
```

**Responsibility:** Cart Service, Catalog Service, Inventory Service.

**Important:** Cart totals and stock information may change before checkout. Checkout must revalidate both.

---

# 8. Wishlist Management Activity Diagram

## 8.1 Description

This activity describes adding and removing products from a customer's wishlist.

## 8.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Wishlist]
    B --> C{Select Action}
    C -- Add Product --> D[Select Product]
    D --> E[Catalog Service Validates Product]
    E --> F{Product Valid?}
    F -- No --> G[Return Product Validation Error]
    G --> Z([End])
    F -- Yes --> H[Wishlist Service Checks Existing Item]
    H --> I{Already in Wishlist?}
    I -- Yes --> J[Return Already Added]
    I -- No --> K[Save Wishlist Item]
    K --> L[Return Updated Wishlist]
    C -- Remove Product --> M[Select Wishlist Item]
    M --> N[Validate Wishlist Ownership]
    N --> O{Authorized?}
    O -- No --> P[Reject Operation]
    O -- Yes --> Q[Remove Wishlist Item]
    Q --> R[Return Updated Wishlist]
    J --> Z
    L --> Z
    P --> Z
    R --> Z
```

**Responsibility:** Wishlist Service and Catalog Service.

---

# 9. Checkout Activity Diagram

## 9.1 Description

This activity describes checkout before payment confirmation.

Order Service coordinates the checkout workflow. Inventory Service handles stock reservation, Promotion Service validates coupons, and Pricing Service calculates the final payable amount.

Cross-service operations must not assume a single database transaction.

## 9.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Initiates Checkout]
    B --> C[API Gateway Validates Authentication]
    C --> D{Authenticated?}
    D -- No --> E[Return Unauthorized]
    E --> Z([End])
    D -- Yes --> F[Order Service Retrieves Cart]
    F --> G{Cart Contains Items?}
    G -- No --> H[Return Empty Cart Error]
    H --> Z
    G -- Yes --> I[Validate Delivery Address]
    I --> J{Address Valid?}
    J -- No --> K[Request Valid Address]
    K --> Z
    J -- Yes --> L[Validate Product Information]
    L --> M[Request Inventory Reservation]
    M --> N{Reservation Successful?}
    N -- No --> O[Return Stock Error]
    O --> Z
    N -- Yes --> P[Request Coupon Validation]
    P --> Q{Coupon Applicable?}
    Q -- Yes --> R[Promotion Service Returns Discount]
    Q -- No --> S[Continue Without Coupon]
    R --> T[Request Pricing Calculation]
    S --> T
    T --> U[Calculate Subtotal Tax Shipping and Discount]
    U --> V[Create Order in Pending Payment State]
    V --> W[Persist Checkout Workflow State]
    W --> X[Request Payment Initiation]
    X --> Y{Payment Initiation Prepared?}
    Y -- Yes --> AA[Return Payment Checkout Details]
    Y -- No --> AB[Record Failure and Apply Safe Compensation]
    AA --> Z
    AB --> Z
```

**Responsibility:** Order Service, Cart Service, User Service, Catalog Service, Inventory Service, Promotion Service, Pricing Service, Payment Service.

**Important:**

* The order workflow must persist its progress.
* Inventory reservation must be concurrency-safe and idempotent.
* If a later checkout step fails, the workflow must handle eligible reservation release and other compensation.
* Exact compensation rules and final order states remain subject to approved business rules.

---

# 10. Payment Initiation Activity Diagram

## 10.1 Description

This activity describes creating a payment attempt for an internal order through Razorpay Test Mode or a controlled mock.

Payment Service owns payment attempts and provider references.

## 10.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Proceeds to Payment]
    B --> C[API Gateway Routes Request]
    C --> D[Payment Service Retrieves Order Details]
    D --> E{Order Eligible for Payment?}
    E -- No --> F[Reject Payment Initiation]
    F --> Z([End])
    E -- Yes --> G[Validate Amount and Currency]
    G --> H[Check Payment Attempt Limit]
    H --> I{Attempt Limit Available?}
    I -- No --> J[Reject Additional Attempt]
    J --> Z
    I -- Yes --> K[Check Payment Window]
    K --> L{Payment Window Valid?}
    L -- No --> M[Reject Expired Payment]
    M --> Z
    L -- Yes --> N[Create Payment Attempt]
    N --> O[Create Provider Order]
    O --> P{Provider Request Successful?}
    P -- No --> Q[Record Failure or Uncertain Outcome]
    Q --> Z
    P -- Yes --> R[Store Provider Order Reference]
    R --> S[Return Checkout Details]
    S --> T[Customer Opens Provider Checkout]
    T --> Z
```

**Responsibility:** Payment Service and Order Service.

**Important:** Payment Service must validate the order amount and currency against trusted order information. Client-provided amounts must not be treated as authoritative.

---

# 11. Successful Payment Activity Diagram

## 11.1 Description

This activity describes successful payment confirmation.

The backend must verify provider evidence and confirm that payment has reached the required captured state before the order is confirmed.

## 11.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Receive Provider Checkout Result or Webhook]
    B --> C[Payment Service Verifies Signature or Provider Evidence]
    C --> D{Evidence Valid?}
    D -- No --> E[Reject or Record Invalid Event]
    E --> Z([End])
    D -- Yes --> F[Retrieve Provider Payment Status]
    F --> G{Payment Captured?}
    G -- No --> H[Keep Payment Unconfirmed]
    H --> Z
    G -- Yes --> I[Validate Amount Currency and References]
    I --> J{Details Match?}
    J -- No --> K[Flag Payment for Investigation]
    K --> Z
    J -- Yes --> L[Update Payment as Captured]
    L --> M[Persist Payment Processing Result]
    M --> N[Notify Order Service of Verified Payment]
    N --> O[Order Service Validates Payment Result]
    O --> P[Confirm Order]
    P --> Q[Request Inventory Reservation Finalization]
    Q --> R[Request Notification]
    R --> S[Return or Display Order Confirmation]
    S --> Z
```

**Responsibility:** Payment Service, Order Service, Inventory Service, Notification Service.

**Important:**

* Payment Service owns payment state; Order Service owns order state.
* Payment confirmation must be idempotent.
* Inventory finalization must be handled by Inventory Service.
* A notification failure must not reverse a successfully confirmed order.

---

# 12. Failed or Expired Payment Activity Diagram

## 12.1 Description

This activity describes failed, expired, pending, authorized, captured, and uncertain payment outcomes.

## 12.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Retrieve Payment Status]
    B --> C[Verify Provider Status]
    C --> D{Provider Outcome}
    D -- Failed --> E[Mark Payment Failed]
    E --> F[Apply Approved Failure Workflow]
    F --> Z([End])
    D -- Pending --> G[Keep Payment Pending]
    G --> Z
    D -- Authorized --> H[Mark Payment Authorized]
    H --> I[Continue Capture Verification]
    I --> Z
    D -- Captured --> J[Execute Successful Payment Workflow]
    J --> Z
    D -- Unknown --> K[Mark Payment Unknown]
    K --> L[Schedule Reconciliation]
    L --> M{Final Status Identified?}
    M -- No --> N[Keep Payment Unresolved]
    N --> Z
    M -- Yes --> O[Apply Verified Final Payment State]
    O --> Z
    D -- Expired --> P[Check for Late Successful Capture]
    P --> Q{Late Capture Found?}
    Q -- Yes --> R[Create Idempotent Refund Workflow]
    R --> S[Keep Order Unconfirmed Until Resolved]
    S --> Z
    Q -- No --> T[Mark Payment Expired]
    T --> U[Request Inventory Release When Safe]
    U --> Z
```

**Responsibility:** Payment Service, Order Service, Inventory Service.

**Important:** A timeout or missing response does not prove that payment failed. Uncertain outcomes must be reconciled before retrying or releasing resources where doing so could cause inconsistency.

---

# 13. Payment Reconciliation Activity Diagram

## 13.1 Description

This activity describes reconciling unresolved payment records against the payment provider.

The reconciliation process is handled by Payment Service using persisted records and controlled background processing.

The planned reconciliation interval is every 15 minutes, subject to final implementation configuration.

## 13.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Start Reconciliation Worker]
    B --> C[Retrieve Unresolved Payment Records]
    C --> D[Retrieve Provider Payment Status]
    D --> E[Compare Internal and Provider Records]
    E --> F{Status Match?}
    F -- Yes --> G[Persist Reconciliation Result]
    G --> H{Payment Captured?}
    H -- Yes --> I[Notify Order Service]
    H -- No --> J[Retain Verified Payment State]
    F -- No --> K[Record Mismatch]
    K --> L[Investigate Provider and Internal Details]
    L --> M{Mismatch Resolved?}
    M -- Yes --> N[Update Payment and Reconciliation Records]
    M -- No --> O[Flag for Administrative Review]
    I --> P[Complete Reconciliation Item]
    J --> P
    N --> P
    O --> P
    P --> Q{More Unresolved Payments?}
    Q -- Yes --> C
    Q -- No --> R[Complete Reconciliation Run]
    R --> S([End])
```

**Responsibility:** Payment Service and Order Service.

**Important:** Reconciliation must be safe to rerun. It must not create duplicate payment updates, order confirmations, or refunds.

---

# 14. Order Cancellation Activity Diagram

## 14.1 Description

This activity describes customer cancellation of an eligible order.

Order Service owns cancellation eligibility and order state transitions. Payment Service handles refunds, while Inventory Service handles eligible reservation or stock release operations.

## 14.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Opens Order]
    B --> C[Request Order Cancellation]
    C --> D[Order Service Retrieves Order]
    D --> E[Validate Order Ownership and Status]
    E --> F{Cancellation Allowed?}
    F -- No --> G[Reject Cancellation]
    G --> Z([End])
    F -- Yes --> H[Request Payment State]
    H --> I{Payment State}
    I -- Captured --> J[Request Applicable Refund Workflow]
    I -- Pending --> K[Verify Payment Outcome]
    I -- Failed --> L[Continue Cancellation]
    I -- Unknown --> M[Request Payment Reconciliation]
    K --> N{Payment Resolved?}
    N -- No --> O[Keep Cancellation Unresolved]
    O --> Z
    N -- Yes --> H
    M --> P{Final Payment State Known?}
    P -- No --> O
    P -- Yes --> H
    J --> Q[Update Order Cancellation Workflow]
    L --> Q
    Q --> R[Request Eligible Inventory Release]
    R --> S[Request Cancellation Notification]
    S --> Z
```

**Responsibility:** Order Service, Payment Service, Inventory Service, Notification Service.

**Important:** Order Service must not directly update Payment or Inventory databases. Cancellation and refund states must be coordinated through service APIs and persisted workflow state.

---

# 15. Coupon Application Activity Diagram

## 15.1 Description

This activity describes validating and applying a coupon to a customer's cart.

Promotion Service owns coupon rules and usage validation. Pricing Service calculates the final payable amount.

## 15.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Shopping Cart]
    B --> C[Enter Coupon Code]
    C --> D[Submit Coupon]
    D --> E[API Gateway Routes Request]
    E --> F[Promotion Service Retrieves Coupon]
    F --> G{Coupon Exists?}
    G -- No --> H[Return Invalid Coupon]
    H --> Z([End])
    G -- Yes --> I[Validate Coupon Status and Expiry]
    I --> J{Coupon Active and Valid?}
    J -- No --> K[Return Coupon Error]
    K --> Z
    J -- Yes --> L[Validate Customer and Usage Rules]
    L --> M{Eligible?}
    M -- No --> N[Return Eligibility Error]
    N --> Z
    M -- Yes --> O[Return Validated Discount Information]
    O --> P[Pricing Service Recalculates Cart Pricing]
    P --> Q[Return Updated Pricing]
    Q --> Z
```

**Responsibility:** Promotion Service and Pricing Service.

**Important:** Coupon eligibility and usage limits must be revalidated during checkout. A cart-level validation does not guarantee final redemption.

---

# 16. Product Review Submission Activity Diagram

## 16.1 Description

This activity describes submitting a product review.

Review Service owns review records and moderation status. Purchase eligibility must be verified against trusted order information.

## 16.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Details]
    B --> C[Select Write Review]
    C --> D[Enter Rating and Review]
    D --> E[Submit Review]
    E --> F[Review Service Validates Input]
    F --> G{Review Data Valid?}
    G -- No --> H[Return Validation Errors]
    H --> D
    G -- Yes --> I[Validate Product Through Catalog Service]
    I --> J[Request Purchase Eligibility Verification]
    J --> K{Eligible to Review?}
    K -- No --> L[Reject Review]
    L --> Z([End])
    K -- Yes --> M[Save Review]
    M --> N[Apply Moderation Rules]
    N --> O[Persist Review Status]
    O --> P[Return Review Result]
    P --> Z
```

**Responsibility:** Review Service, Catalog Service, Order Service.

**Important:** Review Service must not directly access Order Service's database to verify purchases.

---

# 17. Return Request Activity Diagram

## 17.1 Description

This activity describes a customer requesting a return for an eligible order item.

Return Service owns return requests, eligibility workflow, approval, and return status.

## 17.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Opens Order History]
    B --> C[Select Delivered Order Item]
    C --> D[Submit Return Request]
    D --> E[Return Service Validates Request]
    E --> F[Verify Order and Item Details]
    F --> G[Check Return Eligibility and Window]
    G --> H{Eligible for Return?}
    H -- No --> I[Reject Return Request]
    I --> Z([End])
    H -- Yes --> J[Create Return Request]
    J --> K[Set Initial Return Status]
    K --> L[Request Administrator Review]
    L --> M[Administrator Reviews Request]
    M --> N{Return Approved?}
    N -- No --> O[Record Rejection]
    O --> P[Request Customer Notification]
    P --> Z
    N -- Yes --> Q[Proceed with Return Process]
    Q --> R[Record Return Receipt or Required Evidence]
    R --> S[Update Return Status]
    S --> T[Request Applicable Refund from Payment Service]
    T --> U[Track Refund Workflow]
    U --> V[Request Customer Notification]
    V --> Z
```

**Responsibility:** Return Service, Order Service, Payment Service, Notification Service.

**Important:** Return approval does not itself mean the refund has succeeded. Return and refund statuses must remain distinct.

---

# 18. Refund Processing Activity Diagram

## 18.1 Description

This activity describes an administrator-approved refund.

Payment Service owns refund records and provider interactions. Return Service owns the associated return workflow.

Automatic refunds for late or duplicate captures follow the applicable payment rules.

## 18.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Receive Authorized Refund Request]
    B --> C[Payment Service Retrieves Payment Details]
    C --> D[Validate Captured Payment]
    D --> E{Payment Eligible for Refund?}
    E -- No --> F[Reject Refund Request]
    F --> Z([End])
    E -- Yes --> G[Calculate Refundable Amount]
    G --> H[Check Previous Successful Refunds]
    H --> I{Refund Amount Valid?}
    I -- No --> J[Reject Invalid Refund Amount]
    J --> Z
    I -- Yes --> K[Validate Required Approval]
    K --> L{Approval Granted?}
    L -- No --> M[Record Rejection]
    M --> Z
    L -- Yes --> N[Create Refund Record]
    N --> O[Submit Refund to Provider]
    O --> P{Provider Accepted Request?}
    P -- No --> Q[Record Failure or Uncertain Status]
    Q --> Z
    P -- Yes --> R[Mark Refund as Processing]
    R --> S[Track Provider Refund Status]
    S --> T{Refund Succeeded?}
    T -- Yes --> U[Mark Refund as Succeeded]
    T -- No --> V[Retain Pending or Failed State]
    U --> W[Notify Related Workflow and Customer]
    V --> W
    W --> Z
```

**Responsibility:** Payment Service, Return Service, Notification Service.

**Important:**

* Refund amount must not exceed the remaining refundable captured amount.
* Refund operations must be idempotent.
* Provider acceptance is not the same as completed refund.
* Administrator authorization must be enforced by the relevant service.

---

# 19. Admin Product Management Activity Diagram

## 19.1 Description

This activity describes an administrator creating or updating a product through Django Admin Portal.

The portal accesses Catalog Service through protected APIs via the API Gateway. It must not directly access the Catalog database.

## 19.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Administrator Logs In]
    B --> C[Authenticate Through Protected API]
    C --> D{Authentication Successful?}
    D -- No --> E[Reject Access]
    E --> Z([End])
    D -- Yes --> F[Open Django Admin Portal]
    F --> G[Select Product Management]
    G --> H{Select Action}
    H -- Create --> I[Enter New Product Details]
    H -- Update --> J[Select Existing Product]
    J --> K[Modify Product Details]
    I --> L[Submit Product Data]
    K --> L
    L --> M[API Gateway Validates Token]
    M --> N[Catalog Service Checks Authorization]
    N --> O{Authorized?}
    O -- No --> P[Reject Operation]
    P --> Z
    O -- Yes --> Q[Validate Product Data]
    Q --> R{Valid?}
    R -- No --> S[Return Validation Errors]
    S --> Z
    R -- Yes --> T[Validate Category Within Catalog]
    T --> U{Category Valid?}
    U -- No --> V[Return Category Error]
    V --> Z
    U -- Yes --> W[Create or Update Product]
    W --> X[Return Operation Result]
    X --> Z
```

**Responsibility:** Django Admin Portal, API Gateway, Catalog Service.

**Important:** Category functionality is part of Catalog Service; no separate Category Service is introduced.

---

# 20. Inventory Management Activity Diagram

## 20.1 Description

This activity describes an administrator adjusting stock quantities.

Inventory Service owns stock quantities, reservations, and inventory transactions.

## 20.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Administrator Opens Inventory]
    B --> C[Select Product]
    C --> D[Enter Stock Adjustment]
    D --> E[Submit Adjustment]
    E --> F[API Gateway Validates Authentication]
    F --> G[Inventory Service Validates Permission]
    G --> H{Authorized?}
    H -- No --> I[Reject Operation]
    I --> Z([End])
    H -- Yes --> J[Validate Product Reference]
    J --> K[Validate Adjustment Quantity]
    K --> L{Adjustment Valid?}
    L -- No --> M[Return Validation Error]
    M --> Z
    L -- Yes --> N[Apply Concurrency-Safe Stock Update]
    N --> O[Create Inventory Transaction]
    O --> P[Persist Updated Inventory]
    P --> Q[Return Updated Stock]
    Q --> Z
```

**Responsibility:** Inventory Service, API Gateway.

**Important:** Stock adjustments, reservations, releases, and reservation finalization must be concurrency-safe and recorded as inventory transactions.

---

# 21. Order Notification Activity Diagram

## 21.1 Description

This activity describes sending notifications after relevant order, payment, cancellation, and return events.

Notification Service owns notification templates, delivery attempts, and notification status.

## 21.2 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Receive Notification Request or Event]
    B --> C[Validate Notification Request]
    C --> D{Request Valid?}
    D -- No --> E[Record Validation Failure]
    E --> Z([End])
    D -- Yes --> F[Check Idempotency or Duplicate Record]
    F --> G{Already Processed?}
    G -- Yes --> H[Skip Duplicate Processing]
    H --> Z
    G -- No --> I[Persist Notification Work]
    I --> J[Load Notification Template]
    J --> K[Prepare Notification Content]
    K --> L[Submit Email Request to Provider]
    L --> M{Provider Accepted?}
    M -- Yes --> N[Record Accepted Delivery Status]
    M -- No --> O[Record Failure and Retry Eligibility]
    N --> P[Update Notification Result]
    O --> P
    P --> Z
```

**Responsibility:** Notification Service and external email provider.

**Important:**

* Other services must request notifications through Notification Service.
* Email provider integration belongs to Notification Service, not Payment Service or Order Service.
* Notification work must be persisted before background processing.
* Notification failure must not silently reverse a successful order or payment operation.
* Provider acceptance does not necessarily mean the customer received or read the message.

---

# 22. Activity Diagram Design Rules

The following rules must be followed during implementation:

1. Each activity must represent a clearly defined business process.
2. Start and end points must be identified.
3. Decisions must represent explicit business conditions.
4. Validation failures must have defined alternate flows.
5. Customer and administrator actions must be distinguished.
6. Backend service responsibilities must remain separated.
7. Each service must own its database and business state.
8. Cross-service communication must use authenticated APIs.
9. Payment confirmation requires verified provider evidence and captured status.
10. Payment webhook processing must be idempotent.
11. Webhook events must be durably accepted before acknowledgment.
12. Uncertain payment outcomes must be reconciled.
13. Inventory reservation, adjustment, and release must be concurrency-safe.
14. Checkout and cancellation workflows must account for partial failures.
15. Refund approval must follow administrator authorization rules.
16. Refund processing and return processing must have separate ownership.
17. Notification failures must not silently reverse successful business operations.
18. Database transactions must remain within service ownership boundaries.
19. Client-provided prices and payment amounts must not be treated as authoritative.
20. API Gateway validation must not replace service-level authorization.

---

# 23. Open Design Decisions

The following details require confirmation before implementation:

1. Exact checkout orchestration and compensation strategy.
2. Inventory reservation expiry and release mechanism.
3. Final order status transition rules.
4. Exact return-window duration.
5. GST rates and product tax classifications.
6. Shipping charge and free-shipping threshold values.
7. Shipping provider or simulator selection.
8. Email testing provider selection.
9. Payment reconciliation implementation and final scheduling configuration.
10. Refund status transition rules.
11. Payment attempt limits and payment-window configuration.
12. Product review moderation rules.
13. Exact notification retry and failure-handling policy.

These details must be finalized without silently changing approved user stories or acceptance criteria.

---

# 24. Architecture Alignment

This document follows the approved architecture decisions:

| Area                   | Approved responsibility                         |
| ---------------------- | ----------------------------------------------- |
| API Gateway            | External API entry point and routing            |
| Authentication Service | Credentials, authentication, tokens             |
| User Service           | Customer profiles and addresses                 |
| Catalog Service        | Products and categories                         |
| Inventory Service      | Stock and reservations                          |
| Cart Service           | Shopping cart                                   |
| Wishlist Service       | Customer wishlist                               |
| Pricing Service        | Pricing, tax and shipping calculations          |
| Promotion Service      | Coupons and discounts                           |
| Order Service          | Order lifecycle and checkout coordination       |
| Payment Service        | Payment attempts, transactions and refunds      |
| Return Service         | Return workflow                                 |
| Review Service         | Product reviews and moderation                  |
| Notification Service   | Notification processing and delivery            |
| Django Admin Portal    | Administrative interface through protected APIs |

All services retain their own logical databases and service-specific credentials. The initial local environment may use one PostgreSQL server/container hosting separate logical databases.

---

# 25. Document Approval

**Document ID:** EC-AD-001
**Document Name:** Activity Diagram Document
**Version:** 1.1
**Status:** Revised Draft for Review
**Prepared By:** Project Development Team
**Reviewed By:** Pending
**Approved By:** Pending
**Approval Date:** Pending

**Change Control:** Any modification affecting approved business requirements, user stories, acceptance criteria, payment rules, or architecture decisions must be reviewed and formally approved before implementation.
