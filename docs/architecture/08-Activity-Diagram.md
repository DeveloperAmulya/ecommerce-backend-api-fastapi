# Activity Diagram Document

**Project Name:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-AD-001  
**Version:** 1.0  
**Status:** Draft for Review  
**Architecture Style:** Microservices  
**API Version:** `/api/v1/`  
**Business Model:** Single Vendor  
**Currency:** INR  

---

# 1. Introduction

## 1.1 Purpose

The purpose of this document is to describe the business workflows of the E-Commerce Backend API using UML Activity Diagrams.

Activity diagrams represent the sequence of activities, decisions, conditions, alternate flows, and completion points within the system.

They help developers understand how business processes execute before implementation.

## 1.2 Scope

This document covers the following activities:

1. Customer Registration
2. Customer Login
3. Product Browsing
4. Product Search
5. Add Product to Cart
6. Update Cart Quantity
7. Wishlist Management
8. Checkout Process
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
20. Order Notification

---

# 2. Customer Registration Activity Diagram

## 2.1 Description

This activity describes how a new customer creates an account.

### Activity Flow

1. Customer opens the registration page.
2. Customer enters registration details.
3. System validates the input.
4. System checks whether the email is already registered.
5. If the email exists, an error is displayed.
6. Otherwise, the password is securely hashed.
7. Customer profile and authentication credentials are created.
8. Registration confirmation is returned.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Registration Page]
    B --> C[Enter Customer Details]
    C --> D[Submit Registration]
    D --> E[Validate Registration Data]
    E --> F{Input Valid?}

    F -- No --> G[Display Validation Errors]
    G --> C

    F -- Yes --> H[Check Email Availability]
    H --> I{Email Already Exists?}

    I -- Yes --> J[Display Email Already Registered]
    J --> C

    I -- No --> K[Hash Password]
    K --> L[Create Customer Profile]
    L --> M[Store Authentication Credentials]
    M --> N[Return Registration Success]
    N --> O([End])
```

---

# 3. Customer Login Activity Diagram

## 3.1 Description

This activity describes customer authentication using email and password.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Login Page]
    B --> C[Enter Email and Password]
    C --> D[Submit Login]
    D --> E[Validate Input]
    E --> F{Input Valid?}

    F -- No --> G[Display Validation Error]
    G --> C

    F -- Yes --> H[Retrieve Authentication Credentials]
    H --> I[Verify Password]

    I --> J{Credentials Valid?}

    J -- No --> K[Return Authentication Error]
    K --> C

    J -- Yes --> L[Generate Access Token]
    L --> M[Generate Refresh Token]
    M --> N[Store Refresh Token Record]
    N --> O[Return Authentication Response]
    O --> P[Customer Logged In]
    P --> Q([End])
```

---

# 4. Product Browsing Activity Diagram

## 4.1 Description

This activity describes how customers browse available products.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Listing]
    B --> C[Request Product Information]
    C --> D[Retrieve Active Products]
    D --> E[Retrieve Category Information]
    E --> F[Retrieve Inventory Availability]
    F --> G[Prepare Product Response]
    G --> H{Products Available?}

    H -- Yes --> I[Display Product Listing]
    H -- No --> J[Display No Products Available]

    I --> K[Customer Selects Product]
    J --> L([End])
    K --> M[Open Product Details]
    M --> L
```

---

# 5. Product Search Activity Diagram

## 5.1 Description

This activity describes searching for products using search terms and optional filters.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Search]
    B --> C[Enter Search Term]
    C --> D[Select Optional Filters]
    D --> E[Submit Search]
    E --> F[Validate Search Parameters]
    F --> G{Search Parameters Valid?}

    G -- No --> H[Display Validation Error]
    H --> C

    G -- Yes --> I[Execute Product Search]
    I --> J{Matching Products Found?}

    J -- Yes --> K[Display Search Results]
    J -- No --> L[Display No Results Found]

    K --> M([End])
    L --> M
```

---

# 6. Add Product to Cart Activity Diagram

## 6.1 Description

This activity describes adding a product to the shopping cart.

### Activity Flow

1. Customer selects a product.
2. Customer specifies quantity.
3. System validates the product.
4. System checks product availability.
5. System checks stock availability.
6. If valid, cart item is created or updated.
7. Updated cart is returned.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Select Product]
    B --> C[Enter Quantity]
    C --> D[Submit Add to Cart]
    D --> E[Validate Product]
    E --> F{Product Active?}

    F -- No --> G[Display Product Unavailable]
    G --> Z([End])

    F -- Yes --> H[Check Stock Availability]
    H --> I{Sufficient Stock?}

    I -- No --> J[Display Insufficient Stock]
    J --> Z

    I -- Yes --> K[Retrieve Existing Cart]
    K --> L{Product Already in Cart?}

    L -- Yes --> M[Update Cart Item Quantity]
    L -- No --> N[Create Cart Item]

    M --> O[Save Updated Cart]
    N --> O
    O --> P[Return Cart Details]
    P --> Z
```

---

# 7. Update Cart Quantity Activity Diagram

## 7.1 Description

This activity describes changing the quantity of an existing cart item.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Shopping Cart]
    B --> C[Select Cart Item]
    C --> D[Enter New Quantity]
    D --> E[Submit Quantity Update]
    E --> F[Validate Quantity]
    F --> G{Quantity Valid?}

    G -- No --> H[Display Quantity Error]
    H --> D

    G -- Yes --> I[Check Inventory Availability]
    I --> J{Stock Sufficient?}

    J -- No --> K[Display Insufficient Stock]
    K --> D

    J -- Yes --> L[Update Cart Item]
    L --> M[Recalculate Cart Summary]
    M --> N[Display Updated Cart]
    N --> O([End])
```

---

# 8. Wishlist Management Activity Diagram

## 8.1 Description

This activity describes adding and removing products from a customer's wishlist.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Wishlist]
    B --> C{Select Action}

    C -- Add Product --> D[Select Product]
    D --> E[Validate Product]
    E --> F{Product Valid?}

    F -- No --> G[Display Validation Error]
    G --> Z([End])

    F -- Yes --> H{Already in Wishlist?}
    H -- Yes --> I[Display Already Added]
    H -- No --> J[Save Wishlist Item]
    J --> K[Display Updated Wishlist]

    C -- Remove Product --> L[Select Wishlist Item]
    L --> M[Remove Wishlist Item]
    M --> N[Display Updated Wishlist]

    I --> Z
    K --> Z
    N --> Z
```

---

# 9. Checkout Activity Diagram

## 9.1 Description

This activity describes the complete checkout workflow before payment confirmation.

### Activity Flow

1. Customer initiates checkout.
2. System validates authentication.
3. System retrieves cart details.
4. System validates customer address.
5. System validates products.
6. System checks and reserves inventory.
7. System validates coupon.
8. System calculates subtotal, GST, shipping, and discount.
9. System calculates final payable amount.
10. System creates an order with `PENDING_PAYMENT` status.
11. System prepares payment initiation details.
12. Customer proceeds to payment.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Clicks Checkout]
    B --> C[Validate Authentication]
    C --> D{Authenticated?}

    D -- No --> E[Return Unauthorized Response]
    E --> Z([End])

    D -- Yes --> F[Retrieve Cart Details]
    F --> G{Cart Contains Items?}

    G -- No --> H[Display Empty Cart Error]
    H --> Z

    G -- Yes --> I[Validate Delivery Address]
    I --> J{Address Valid?}

    J -- No --> K[Request Valid Address]
    K --> Z

    J -- Yes --> L[Validate Products]
    L --> M[Check Inventory]

    M --> N{Stock Available?}
    N -- No --> O[Return Stock Validation Error]
    O --> Z

    N -- Yes --> P[Reserve Inventory]
    P --> Q[Validate Coupon]
    Q --> R{Coupon Applied?}

    R -- Yes --> S[Calculate Discount]
    R -- No --> T[Continue Without Discount]

    S --> U[Calculate Pricing]
    T --> U

    U --> V[Calculate Subtotal GST Shipping and Total]
    V --> W[Create Order as PENDING_PAYMENT]
    W --> X[Prepare Payment Details]
    X --> Y[Display Payment Step]
    Y --> Z
```

---

# 10. Payment Initiation Activity Diagram

## 10.1 Description

This activity describes creating a Razorpay payment order for an internal order.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Proceeds to Payment]
    B --> C[Receive Payment Initiation Request]
    C --> D[Validate Internal Order]
    D --> E{Order Eligible for Payment?}

    E -- No --> F[Reject Payment Initiation]
    F --> Z([End])

    E -- Yes --> G[Validate Payment Amount and Currency]
    G --> H[Check Attempt Limit]
    H --> I{Attempt Limit Available?}

    I -- No --> J[Reject Additional Attempt]
    J --> Z

    I -- Yes --> K[Check 15 Minute Payment Window]
    K --> L{Payment Window Valid?}

    L -- No --> M[Reject Expired Payment]
    M --> Z

    L -- Yes --> N[Create Payment Attempt]
    N --> O[Create Razorpay Order]
    O --> P{Provider Request Successful?}

    P -- No --> Q[Record Initiation Failure or Uncertain Outcome]
    Q --> Z

    P -- Yes --> R[Store Provider Order Reference]
    R --> S[Return Checkout Details]
    S --> T[Customer Opens Razorpay Checkout]
    T --> Z
```

---

# 11. Successful Payment Activity Diagram

## 11.1 Description

This activity describes successful payment confirmation.

The backend must verify that the payment has reached the `CAPTURED` state before confirming the order.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Completes Checkout]
    B --> C[Receive Checkout Result]
    C --> D[Verify Payment Signature]
    D --> E{Signature Valid?}

    E -- No --> F[Reject Verification]
    F --> Z([End])

    E -- Yes --> G[Retrieve Provider Payment Status]
    G --> H{Payment Captured?}

    H -- No --> I[Keep Payment Unconfirmed]
    I --> J[Return Pending or Appropriate Status]
    J --> Z

    H -- Yes --> K[Validate Amount and Currency]
    K --> L{Amount and Currency Match?}

    L -- No --> M[Flag Payment for Investigation]
    M --> Z

    L -- Yes --> N[Update Payment as CAPTURED]
    N --> O[Confirm Order]
    O --> P[Finalize Inventory Reservation]
    P --> Q[Request Order Notification]
    Q --> R[Display Order Confirmation]
    R --> Z
```

---

# 12. Failed or Expired Payment Activity Diagram

## 12.1 Description

This activity describes handling failed, expired, and uncertain payment outcomes.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Retrieve Payment Status]
    B --> C[Verify Provider Status]
    C --> D{Provider Outcome}

    D -- Failed --> E[Mark Payment FAILED]
    E --> F[Execute Approved Failure Workflow]
    F --> Z([End])

    D -- Pending --> G[Keep Payment PENDING]
    G --> Z

    D -- Authorized --> H[Mark Payment AUTHORIZED]
    H --> I[Continue Capture Verification]
    I --> Z

    D -- Captured --> J[Execute Successful Payment Workflow]
    J --> Z

    D -- Unknown --> K[Mark Payment UNKNOWN]
    K --> L[Schedule or Perform Reconciliation]
    L --> M{Final Status Identified?}

    M -- No --> N[Keep Payment Unresolved]
    N --> Z

    M -- Yes --> O[Apply Verified Final State]
    O --> Z

    D -- Expired --> P[Check for Late Successful Payment]
    P --> Q{Late Capture Found?}

    Q -- Yes --> R[Initiate Automatic Full Refund]
    R --> S[Keep Order Unconfirmed]
    S --> Z

    Q -- No --> T[Mark Payment EXPIRED]
    T --> U[Release Inventory When Safe]
    U --> Z
```

---

# 13. Payment Reconciliation Activity Diagram

## 13.1 Description

This activity describes periodically reconciling unresolved payment records.

The planned reconciliation interval is every 15 minutes for unresolved `PENDING`, `AUTHORIZED`, and `UNKNOWN` payments.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Start Reconciliation Job]
    B --> C[Retrieve Unresolved Payments]
    C --> D[Retrieve Provider Payment Status]
    D --> E[Compare Internal and Provider Records]
    E --> F{Status Match?}

    F -- Yes --> G[Update Reconciliation Result]
    G --> H{Payment Captured?}

    H -- Yes --> I[Notify Order Service]
    H -- No --> J[Retain Verified Status]

    F -- No --> K[Record Mismatch]
    K --> L[Investigate Payment and Provider Details]
    L --> M{Mismatch Resolved?}

    M -- Yes --> N[Update Payment and Reconciliation Records]
    M -- No --> O[Flag for Administrative Review]

    I --> P[Complete Reconciliation Item]
    J --> P
    N --> P
    O --> P

    P --> Q{More Payments?}
    Q -- Yes --> C
    Q -- No --> R[Complete Reconciliation Run]
    R --> S([End])
```

---

# 14. Order Cancellation Activity Diagram

## 14.1 Description

This activity describes customer cancellation of an order before dispatch.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Customer Opens Order]
    B --> C[Request Order Cancellation]
    C --> D[Retrieve Order Details]
    D --> E[Validate Order Status]
    E --> F{Cancellation Allowed?}

    F -- No --> G[Reject Cancellation]
    G --> Z([End])

    F -- Yes --> H[Check Payment Status]
    H --> I{Payment Status}

    I -- Captured --> J[Start Applicable Refund Workflow]
    I -- Pending --> K[Verify Payment Outcome]
    I -- Failed --> L[Continue Cancellation]
    I -- Unknown --> M[Reconcile Payment First]

    K --> N{Payment Resolved?}
    N -- No --> O[Keep Cancellation Unresolved]
    O --> Z
    N -- Yes --> H

    M --> P{Final Payment State Known?}
    P -- No --> O
    P -- Yes --> H

    J --> Q[Update Order Cancellation State]
    L --> Q
    Q --> R[Release Eligible Inventory]
    R --> S[Send Cancellation Notification]
    S --> Z
```

---

# 15. Coupon Application Activity Diagram

## 15.1 Description

This activity describes validating and applying a coupon to the shopping cart.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Shopping Cart]
    B --> C[Enter Coupon Code]
    C --> D[Submit Coupon]
    D --> E[Retrieve Coupon Details]
    E --> F{Coupon Exists?}

    F -- No --> G[Display Invalid Coupon]
    G --> Z([End])

    F -- Yes --> H[Validate Coupon Status]
    H --> I{Coupon Active?}

    I -- No --> J[Display Coupon Inactive]
    J --> Z

    I -- Yes --> K[Validate Expiry]
    K --> L{Coupon Not Expired?}

    L -- No --> M[Display Coupon Expired]
    M --> Z

    L -- Yes --> N[Validate Customer and Usage Rules]
    N --> O{Eligible?}

    O -- No --> P[Display Eligibility Error]
    P --> Z

    O -- Yes --> Q[Calculate Discount]
    Q --> R[Recalculate Cart Total]
    R --> S[Display Updated Pricing]
    S --> Z
```

---

# 16. Product Review Submission Activity Diagram

## 16.1 Description

This activity describes submitting a review for a product.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Product Details]
    B --> C[Select Write Review]
    C --> D[Enter Rating and Review]
    D --> E[Submit Review]
    E --> F[Validate Review Data]
    F --> G{Review Data Valid?}

    G -- No --> H[Display Validation Errors]
    H --> D

    G -- Yes --> I[Validate Product]
    I --> J[Check Purchase Eligibility]
    J --> K{Eligible to Review?}

    K -- No --> L[Reject Review]
    L --> Z([End])

    K -- Yes --> M[Save Review]
    M --> N[Apply Moderation Rules]
    N --> O[Return Review Status]
    O --> P[Display Submission Result]
    P --> Z
```

---

# 17. Return Request Activity Diagram

## 17.1 Description

This activity describes a customer requesting a return for an eligible order item.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Order History]
    B --> C[Select Delivered Order Item]
    C --> D[Submit Return Request]
    D --> E[Validate Order and Item]
    E --> F[Check Return Window]
    F --> G{Eligible for Return?}

    G -- No --> H[Reject Return Request]
    H --> Z([End])

    G -- Yes --> I[Create Return Request]
    I --> J[Set Return Status]
    J --> K[Notify Administrator]
    K --> L[Administrator Reviews Request]
    L --> M{Return Approved?}

    M -- No --> N[Record Rejection]
    N --> O[Notify Customer]
    O --> Z

    M -- Yes --> P[Proceed with Return Process]
    P --> Q[Record Returned Item]
    Q --> R[Initiate Applicable Refund Workflow]
    R --> S[Update Return Status]
    S --> T[Notify Customer]
    T --> Z
```

---

# 18. Refund Processing Activity Diagram

## 18.1 Description

This activity describes an administrator-approved customer refund.

Automatic refunds for late or duplicate captures follow the separate payment rules.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Administrator Opens Refund Request]
    B --> C[Retrieve Payment Details]
    C --> D[Validate Captured Payment]
    D --> E{Payment Eligible for Refund?}

    E -- No --> F[Reject Refund Request]
    F --> Z([End])

    E -- Yes --> G[Calculate Refundable Amount]
    G --> H[Check Previous Successful Refunds]
    H --> I{Refund Amount Valid?}

    I -- No --> J[Reject Invalid Refund Amount]
    J --> Z

    I -- Yes --> K[Administrator Approves Refund]
    K --> L{Approval Granted?}

    L -- No --> M[Record Rejection]
    M --> Z

    L -- Yes --> N[Create Refund Record]
    N --> O[Send Refund Request to Razorpay]
    O --> P{Provider Accepted Request?}

    P -- No --> Q[Record Refund Failure or Uncertain Status]
    Q --> Z

    P -- Yes --> R[Update Refund as PROCESSING]
    R --> S[Track Provider Refund Status]
    S --> T{Refund Succeeded?}

    T -- Yes --> U[Update Refund as SUCCEEDED]
    T -- No --> V[Update Refund Failure or Pending Status]

    U --> W[Notify Customer]
    V --> W
    W --> Z
```

---

# 19. Admin Product Management Activity Diagram

## 19.1 Description

This activity describes an administrator creating or updating a product through Django Admin.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Administrator Logs In]
    B --> C[Open Django Admin Portal]
    C --> D[Select Product Management]
    D --> E{Select Action}

    E -- Create --> F[Enter New Product Details]
    E -- Update --> G[Select Existing Product]
    G --> H[Modify Product Details]

    F --> I[Submit Product Data]
    H --> I

    I --> J[Validate Product Data]
    J --> K{Valid?}

    K -- No --> L[Display Validation Errors]
    L --> I

    K -- Yes --> M[Validate Category]
    M --> N{Category Valid?}

    N -- No --> O[Display Category Error]
    O --> I

    N -- Yes --> P[Save Product Through Product Service]
    P --> Q[Display Operation Result]
    Q --> R([End])
```

---

# 20. Inventory Management Activity Diagram

## 20.1 Description

This activity describes an administrator adjusting stock quantities.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Administrator Opens Inventory]
    B --> C[Select Product]
    C --> D[Enter Stock Adjustment]
    D --> E[Submit Adjustment]
    E --> F[Validate Administrator Permission]
    F --> G{Authorized?}

    G -- No --> H[Reject Operation]
    H --> Z([End])

    G -- Yes --> I[Validate Adjustment Quantity]
    I --> J{Adjustment Valid?}

    J -- No --> K[Display Validation Error]
    K --> D

    J -- Yes --> L[Update Inventory]
    L --> M[Create Inventory Transaction]
    M --> N[Return Updated Stock]
    N --> O([End])
```

---

# 21. Order Notification Activity Diagram

## 21.1 Description

This activity describes sending notifications after relevant order or payment events.

### Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Receive Notification Request]
    B --> C[Validate Notification Request]
    C --> D{Request Valid?}

    D -- No --> E[Record Validation Failure]
    E --> Z([End])

    D -- Yes --> F[Check Duplicate Notification]
    F --> G{Already Processed?}

    G -- Yes --> H[Skip Duplicate Notification]
    H --> Z

    G -- No --> I[Load Notification Template]
    I --> J[Prepare Email Content]
    J --> K[Send Email Request]
    K --> L{Email Provider Accepted?}

    L -- Yes --> M[Record Accepted Delivery Status]
    L -- No --> N[Record Delivery Failure]

    M --> O[Return Notification Result]
    N --> O
    O --> Z
```

---

# 22. Activity Diagram Design Rules

The following rules must be followed during implementation:

1. Each activity must represent a clearly defined business process.
2. Start and end points must be identified.
3. Decisions must represent explicit business conditions.
4. Validation failures must have defined alternate flows.
5. Customer and administrator actions must be distinguished.
6. Backend service responsibilities must remain separated.
7. Payment confirmation requires verified captured status.
8. Payment webhook processing must be idempotent.
9. Uncertain payment outcomes must be reconciled.
10. Inventory reservation and release must be concurrency-safe.
11. Cross-service workflows must account for partial failures.
12. Refund approval must follow administrator authorization rules.
13. Notification failures must not silently reverse successful business operations.
14. Database transactions must remain within service ownership boundaries.

---

# 23. Open Design Decisions

The following details require final confirmation before implementation:

- Exact checkout orchestration and compensation strategy.
- Inventory reservation expiry and release mechanism.
- Final order status transition rules.
- Exact return-window duration.
- GST rates and product tax classifications.
- Shipping charge and free-shipping threshold values.
- Shipping provider or simulator selection.
- Email testing provider selection.
- Payment reconciliation implementation.
- Refund status transition rules.

These details must be finalized without silently changing approved user stories.

---

# 24. Document Approval

**Document ID:** EC-AD-001  
**Document Name:** Activity Diagram Document  
**Version:** 1.0  
**Status:** Draft for Review  

**Prepared By:** Project Development Team  

**Reviewed By:** Pending  

**Approved By:** Pending  

**Approval Date:** Pending  

**Change Control:** Any modification affecting approved business requirements, user stories, payment rules, or architecture decisions must be reviewed and formally approved before implementation.