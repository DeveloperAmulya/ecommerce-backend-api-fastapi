# Payment Business Rules Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Project ID:** EC-001  
**Document ID:** EC-PBR-001  
**Document Version:** 1.0  
**Status:** Draft – Pending Documentation Review and Approval  
**Business Model:** Single Vendor  
**Payment Provider:** Razorpay  
**Currency:** INR  
**Payment Integration:** Razorpay Standard Checkout  
**Initial Environment:** Razorpay Test Mode  
**Architecture:** Modular Monolith  
**API Version:** `/api/v1/`

---

# 1. Document Purpose

This document defines the payment-related business rules, functional expectations, security requirements, transaction workflows and operational policies for the E-Commerce Backend API.

The purpose is to establish a clear payment-processing approach before implementation begins.

The payment module will integrate Razorpay to support secure online payments through Credit Cards and Debit Cards.

The application will manage payment initiation, payment verification, automatic capture, payment failures, retries, refunds, webhooks, reconciliation, audit logs and payment security.

All payment operations will be managed through the FastAPI backend.

---

# 2. Payment Module Objectives

The main objectives of the payment module are:

1. Integrate Razorpay as the payment gateway.
2. Support Credit Card and Debit Card payments.
3. Implement automatic payment capture.
4. Maintain a maximum of three payment attempts per internal order.
5. Apply a 15-minute payment completion window.
6. Verify payment transactions on the backend.
7. Prevent duplicate payments and duplicate order confirmations.
8. Support full refunds and conditionally approved partial refunds.
9. Implement secure Razorpay webhook processing.
10. Implement automated payment reconciliation.
11. Maintain payment transaction history.
12. Maintain refund history and audit logs.
13. Protect sensitive payment information.
14. Provide customers with clear payment and refund notifications.

---

# 3. Payment Provider and Integration Configuration

| Configuration | Selected Value |
|---|---|
| Payment Provider | Razorpay |
| Integration Method | Standard Checkout |
| Payment Mode | Test Mode |
| Supported Currency | INR |
| Payment Methods | Credit Card, Debit Card |
| Capture Mode | Automatic Capture |
| Maximum Payment Attempts | 3 per internal order |
| Payment Expiry | 15 minutes |
| Refund Estimate | 2 business days |
| Webhook Integration | Enabled |
| Automated Reconciliation | Every 15 minutes |

### Business Rules

1. Razorpay will be the payment gateway for Version 1.
2. The backend will create Razorpay Orders before initiating checkout.
3. The frontend will use Razorpay Standard Checkout.
4. The backend will verify the payment response and authoritative payment status.
5. Razorpay Test Mode will be used during local development and demonstration.
6. Production API credentials and live payment processing are excluded from the initial demonstration.
7. API keys and webhook secrets must be stored securely in environment variables.
8. Real customer card information and real-money transactions must not be used during testing.

---

# 4. Payment Business Rules

## PBR-01: Payment Provider Selection

**Rule:** Razorpay will be the payment provider for Version 1.

Requirements:

- Integrate Razorpay using its supported APIs and Standard Checkout.
- Use the backend to create payment orders.
- Maintain the Razorpay Order ID and Payment ID.
- Verify payments on the backend.
- Use Razorpay Test Mode for development and demonstration.
- Keep payment-provider integration modular so another provider can be considered in the future.

## PBR-02: Maximum Payment Attempts

**Rule:** A customer can make a maximum of three payment attempts per internal order.

Requirements:

1. Maximum payment attempts per order: 3.
2. Each attempt must have a separate internal payment-attempt record.
3. A failed attempt does not automatically cancel the internal order.
4. The order remains `PENDING_PAYMENT` while retry attempts are available and the payment window is active.
5. After three unsuccessful attempts, further payment initiation is prohibited for that order.
6. The order proceeds to the payment-expiry and cancellation process.
7. A captured payment must be verified before order confirmation.
8. Late or duplicate successful captures must be reconciled safely.

**Example:**

| Attempt | Result | Order Status |
|---|---|---|
| 1 | Failed | PENDING_PAYMENT |
| 2 | Failed | PENDING_PAYMENT |
| 3 | Failed | Eligible for expiry/cancellation |
| Any attempt | Captured and verified | CONFIRMED |

The three-attempt limit is an application-level business rule.

## PBR-03: Pending Payment Expiry

**Rule:** The customer has 15 minutes to complete payment after internal order creation.

Requirements:

1. The payment timer starts when the internal order is created with `PENDING_PAYMENT`.
2. The payment completion window is 15 minutes.
3. Customers can make up to three attempts within this window.
4. A successfully captured and verified payment can confirm the order.
5. If no successful payment is confirmed before expiry, the order becomes eligible for expiry/cancellation.
6. Before releasing reserved inventory, the backend must reconcile any payment in `PENDING`, `AUTHORIZED` or `UNKNOWN` status.
7. The expiry process must be idempotent.
8. Repeated expiry-job execution must not cancel the order or release inventory multiple times.

## PBR-04: Late Payment Success After Order Expiry

**Rule:** A payment successfully captured after the internal order expires must be refunded automatically.

Requirements:

1. An expired order must not be reactivated automatically.
2. An expired order must not proceed to fulfilment based on a late payment.
3. The backend must verify the captured payment with Razorpay.
4. The application must initiate a full refund.
5. The refund must be associated with the original payment.
6. Refund status must be tracked independently.
7. The customer must receive a refund notification.
8. Failed or uncertain refund initiation must be flagged for reconciliation and administrator attention.

## PBR-05: Duplicate Successful Payments

**Rule:** Only one successful captured payment can be applied to an internal order.

Requirements:

1. The application must prevent multiple successful captures from confirming the same order more than once.
2. The first valid captured payment accepted by the backend will be associated with order confirmation.
3. Additional captured payments must not trigger another order confirmation or fulfilment.
4. Additional captured payments must be refunded automatically.
5. Every capture and refund must have a separate transaction record.
6. Duplicate refund requests must be prevented through idempotency.
7. Uncertain payment and refund statuses must be reconciled with Razorpay.
8. The customer must be notified about duplicate charges and refunds.

## PBR-06: Refund Approval Policy

**Rule:** Refund approvals will follow role-based permissions and predefined automatic refund scenarios.

| Refund Scenario | Approval Requirement |
|---|---|
| Late payment after order expiry | Automatic system refund |
| Duplicate successful payment | Automatic system refund |
| Customer-requested refund | Authorized administrator approval |
| Admin-initiated manual refund | Authorized administrator only |

Additional requirements:

1. Every refund must reference its original payment.
2. Every refund action must be recorded in an audit log.
3. Only authorized administrators can approve customer-requested refunds.
4. Refund statuses must be tracked independently from payment and order statuses.
5. Duplicate refund operations must be prevented.
6. Failed or uncertain refunds must be flagged for reconciliation.

## PBR-07: Conditional Partial Refunds

**Rule:** Partial refunds are not allowed by default. They may be approved only when there is a valid and meaningful business reason.

Examples of acceptable reasons:

- Damaged product.
- Missing product from an order.
- Approved partial return.
- Another documented and approved business exception.

Requirements:

1. Full refunds are supported.
2. Partial refunds require a meaningful reason.
3. The customer or support team must provide the reason and relevant details.
4. An authorized administrator must review and approve the partial refund.
5. The refund amount must be calculated against the original captured payment.
6. The combined amount of all refunds must never exceed the original captured amount.
7. Every partial refund must have an audit record.
8. The audit record must include the reason, requested amount, approved amount, approver and refund status.
9. Automatic refunds for late payments and duplicate successful payments remain governed by PBR-04 and PBR-05.

## PBR-08: Refund Processing Timeline

**Rule:** The application will communicate an estimated refund timeline of two business days after successful refund initiation.

Requirements:

1. After successful refund initiation, the application records the refund as `PROCESSING`.
2. The customer-facing estimated refund timeline is two business days.
3. Refund status must be tracked using Razorpay webhooks and provider status checks.
4. The application must not mark a refund as `SUCCEEDED` merely because Razorpay accepted the request.
5. When Razorpay confirms success, update the refund status to `SUCCEEDED`.
6. Notify the customer when the refund succeeds or fails.
7. Unresolved refunds must be flagged for reconciliation and administrator attention.
8. Two business days is a customer-facing estimate, not a guaranteed bank or card-issuer crediting time.

## PBR-09: Supported Payment Methods

**Rule:** Version 1 will support only Credit Card and Debit Card payments.

| Payment Method | Version 1 |
|---|---|
| Credit Card | Supported |
| Debit Card | Supported |
| UPI | Excluded |
| Net Banking | Excluded |
| Wallets | Excluded |
| EMI | Excluded |

Additional requirements:

1. Credit Card and Debit Card payments will be enabled through Razorpay.
2. Razorpay Test Mode will be used for the initial demonstration.
3. Additional payment methods can be considered in future releases.
4. The application must not store raw card numbers, CVV or card credentials.

## PBR-10: Payment Amount Validation

**Rule:** The backend is the single source of truth for payment amounts.

Requirements:

1. The backend calculates the final order amount.
2. The calculation includes product prices, discounts, GST and shipping charges.
3. The frontend must not determine or override the payable amount.
4. The backend sends the calculated amount to Razorpay when creating a payment order.
5. INR is the only supported currency in Version 1.
6. Monetary values must use a precision-safe representation.
7. Razorpay amount values must be sent in integer paise.
8. Before confirming an order, the backend must verify that the captured payment amount and currency match the expected order amount and currency.
9. Any mismatch must prevent order confirmation and trigger payment reconciliation.

## PBR-11: Razorpay Webhook Security and Event Processing

**Rule:** All Razorpay webhooks must be securely verified and processed idempotently.

Requirements:

1. A dedicated webhook endpoint must receive Razorpay payment events.
2. Every webhook signature must be verified using the configured webhook secret.
3. Invalid webhook signatures must be rejected.
4. Invalid webhook events must not update payment or order records.
5. Valid webhook events must be stored for auditing and troubleshooting.
6. Duplicate events must not trigger duplicate business operations.
7. Out-of-order events must be handled without incorrectly reverting payment states.
8. Webhook processing failures must be logged and safely retried.
9. The backend must independently verify payment status with Razorpay when necessary.
10. Webhook secrets must be stored in environment variables and never committed to GitHub.

## PBR-12: Customer Closes or Cancels Razorpay Checkout

**Rule:** Closing the Razorpay Checkout window must not automatically mark a payment as failed.

Requirements:

1. Closing checkout alone must not mark the payment `FAILED`.
2. The backend must establish the actual payment status before marking an attempt `CANCELLED`.
3. The internal order remains `PENDING_PAYMENT` while its 15-minute window is active.
4. The customer can retry within the maximum three-attempt limit.
5. If the payment status is uncertain, the backend must reconcile with Razorpay before permitting another attempt that could cause a duplicate charge.
6. If the payment is subsequently confirmed as captured, normal order-confirmation rules apply.

## PBR-13: Separate Payment and Order Status Lifecycles

**Rule:** Payment status and order status must be maintained independently.

Payment statuses:

| Payment Status | Description |
|---|---|
| `INITIATED` | Payment process started |
| `PENDING` | Waiting for provider confirmation |
| `AUTHORIZED` | Payment authorized; capture confirmation pending |
| `CAPTURED` | Payment successfully captured |
| `FAILED` | Payment failed |
| `CANCELLED` | Payment attempt cancelled |
| `EXPIRED` | Payment attempt expired |
| `UNKNOWN` | Payment status cannot currently be established |

Requirements:

1. Payment and order statuses must be stored and managed independently.
2. A failed payment attempt does not automatically cancel the order.
3. A verified captured payment can trigger order confirmation.
4. Frontend success alone must not confirm an order.
5. Payment status transitions must be validated.
6. Payment-attempt history must be maintained.
7. Refund status must be managed independently.

## PBR-14: Payment Data Storage and Security

**Rule:** The application will store payment transaction information but never store sensitive card credentials.

Information that can be stored:

- Internal Payment ID.
- Internal Order ID.
- Razorpay Order ID.
- Razorpay Payment ID.
- Payment amount.
- Currency.
- Payment method.
- Payment status.
- Payment attempt number.
- Payment timestamps.
- Provider transaction references required for reconciliation.
- Card network and last four digits, only if returned by Razorpay and required.

Information that must never be stored:

- Full card number.
- CVV.
- Card PIN.
- OTP.
- Internet banking credentials.

Additional security requirements:

1. Razorpay Checkout handles sensitive card information.
2. API keys and webhook secrets must be stored in environment variables.
3. Payment and refund operations require role-based authorization.
4. Payment-related administrative actions must be audit-logged.
5. Sensitive configuration and data must be appropriately protected.
6. Sensitive information must not appear in application logs or error responses.

## PBR-15: Automated Payment Reconciliation

**Rule:** The application will automatically reconcile internal payment records with Razorpay transaction records.

Requirements:

1. Reconciliation must be triggered whenever a payment webhook or verification result is received.
2. A scheduled reconciliation job must run every 15 minutes for unresolved `PENDING`, `AUTHORIZED` and `UNKNOWN` payments.
3. The application must compare internal payment records with Razorpay payment records.
4. Internal payment statuses must be updated only after verifying the authoritative provider status.
5. The system must identify missing, duplicate and mismatched transactions.
6. Unresolved discrepancies must be flagged for administrator review.
7. Reconciliation history and audit logs must be maintained.
8. Reconciliation operations must be idempotent.
9. Reconciliation must not trigger duplicate refunds or order confirmations.

## PBR-16: Payment Failure and Transaction Notifications

**Rule:** Customers must receive clear payment feedback and notifications for important payment events.

Requirements:

1. Display an immediate payment result in the application.
2. Show clear, customer-friendly failure messages.
3. Do not expose sensitive provider details or internal system errors.
4. Allow retry only while the 15-minute payment window is active and fewer than three attempts have been made.
5. Send email notifications for successful payments.
6. Send email notifications for failed payments.
7. Send email notifications for successful refunds.
8. Prevent duplicate notifications for duplicate webhook events.
9. Use an email testing service during the initial local demonstration instead of sending real customer emails.

## PBR-17: Razorpay Service Unavailability

**Rule:** The application must handle Razorpay outages and communication failures safely.

Requirements:

1. If Razorpay is unavailable before payment initiation, display a temporary service-unavailable message.
2. Keep the order in `PENDING_PAYMENT` while its 15-minute payment window remains active.
3. Do not count a request as a failed payment attempt if no payment attempt was actually created with Razorpay.
4. Record provider communication errors for troubleshooting.
5. If a request times out after it may have reached Razorpay, mark the payment status `UNKNOWN`.
6. Reconcile the payment with Razorpay before allowing another attempt.
7. Allow retries only after establishing that another successful payment has not occurred.
8. Never confirm an order until the backend verifies successful payment capture.

## PBR-18: Payment Audit Trail

**Rule:** The application must maintain a complete audit trail for payment-related operations.

Requirements:

1. Record payment initiation, verification, capture, failure and cancellation events.
2. Record refund requests, approvals, rejections and processing results.
3. Record webhook receipt and processing outcomes.
4. Record reconciliation activities and discrepancies.
5. Store the actor (customer, administrator or system), timestamp and relevant transaction references.
6. Protect audit records against unauthorized modification or deletion.
7. Never include card credentials, OTPs, CVV or API secrets in audit logs.
8. Allow authorized administrators to view payment audit history.

## PBR-19: Idempotency for Payment Initiation and Refunds

**Rule:** The application must implement idempotency to prevent duplicate payment and refund operations.

Requirements:

1. Every payment initiation request must have an idempotency key.
2. Repeating the same request with the same key must not create another payment operation.
3. Reusing an idempotency key with different request data must be rejected.
4. Every refund initiation request must also have an idempotency key.
5. Duplicate refund requests must not create multiple refunds.
6. Idempotency records must be stored in PostgreSQL with appropriate uniqueness constraints.
7. Records must be associated with the relevant order, payment or refund.
8. Concurrent requests must be handled safely using database transactions and appropriate constraints.
9. Application-level idempotency must work alongside Razorpay payment references and webhook-event deduplication.

## PBR-20: Payment Data Access Authorization

**Rule:** Payment information must be protected using role-based and ownership-based access control.

Requirements:

1. Customers can view only their own payment history.
2. Customers can view payment details associated with their own orders.
3. Customers cannot access administrative refund APIs.
4. Authorized administrators can view payment records according to their assigned permissions.
5. Only authorized administrators can approve customer-requested refunds.
6. System-level payment processing and webhook operations must use controlled backend permissions.
7. Unauthorized access attempts must be rejected and logged.
8. Sensitive payment information must be masked in API responses wherever appropriate.

---

# 5. Payment Processing Workflow

The following workflow describes the expected application-level payment lifecycle.

## Step 1: Customer Checkout

1. Customer logs in.
2. Customer adds products to the cart.
3. Customer proceeds to checkout.
4. Backend validates the cart, product prices, stock and shipping address.
5. Backend calculates the final payable amount, including applicable GST and shipping charges.

## Step 2: Internal Order Creation

1. Backend creates an internal order.
2. Order status is set to `PENDING_PAYMENT`.
3. Required inventory is reserved according to the inventory business rules.
4. A 15-minute payment window starts.

## Step 3: Razorpay Order Creation

1. Backend creates a Razorpay Order.
2. Backend records the Razorpay Order ID.
3. Backend creates the internal payment-attempt record.
4. Backend returns the required checkout information to the frontend.

## Step 4: Razorpay Checkout

1. Customer selects Credit Card or Debit Card.
2. Razorpay Standard Checkout handles payment details.
3. Customer completes or closes checkout.
4. Frontend sends the available payment response to the backend.

## Step 5: Backend Payment Verification

1. Backend verifies the Razorpay payment signature.
2. Backend retrieves or verifies the authoritative payment status.
3. Backend validates the amount and currency.
4. Backend checks whether the payment has been captured.
5. If payment is successfully captured and valid, the backend applies the payment to the internal order.
6. Order status changes to `CONFIRMED`.

## Step 6: Webhook Processing

1. Razorpay sends payment-related webhook events.
2. Backend validates the webhook signature.
3. Backend checks event duplication.
4. Backend records the webhook event.
5. Backend processes the event safely.
6. Backend updates payment and order records where appropriate.

## Step 7: Payment Failure and Retry

1. Record the failed or cancelled attempt.
2. Keep the order pending while the payment window is active.
3. Allow another attempt if fewer than three attempts have been made.
4. Reconcile uncertain payment states before allowing another attempt.

## Step 8: Payment Expiry

1. The 15-minute payment window expires.
2. Backend checks unresolved payment statuses.
3. Reconcile uncertain payments before taking expiry action.
4. If no successful payment is established, expire/cancel the order.
5. Release reserved inventory according to the inventory rules.
6. If a late capture is subsequently confirmed, initiate a full refund.

---

# 6. Refund Processing Workflow

## Step 1: Refund Initiation

A refund can originate from:

- Late successful payment after order expiry.
- Duplicate successful payment.
- Approved customer refund request.
- Authorized administrator-initiated refund.

## Step 2: Refund Validation

Backend validates:

1. Original payment exists.
2. Original payment was successfully captured.
3. Requested refund amount is valid.
4. Total previous refunds plus the new refund do not exceed the captured amount.
5. Refund authorization rules are satisfied.
6. A meaningful reason is recorded for a partial refund.

## Step 3: Refund Processing

1. Create an internal refund record.
2. Associate the refund with the original payment.
3. Generate an idempotency key.
4. Initiate the refund through Razorpay.
5. Record the Razorpay refund reference.
6. Set refund status to `PROCESSING`.
7. Track the result through webhooks and provider status checks.

## Step 4: Refund Completion

1. If Razorpay confirms success, update status to `SUCCEEDED`.
2. If Razorpay reports failure, update status to `FAILED`.
3. If the result is uncertain, retain an unresolved state and reconcile.
4. Notify the customer of the result.
5. Maintain the complete refund audit history.

---

# 7. Refund Status Definitions

| Refund Status | Description |
|---|---|
| `PENDING` | Refund request recorded but not yet submitted |
| `PROCESSING` | Refund initiated with Razorpay |
| `SUCCEEDED` | Refund success confirmed by Razorpay |
| `FAILED` | Refund failed |
| `UNKNOWN` | Refund result cannot currently be established |
| `CANCELLED` | Refund request cancelled before completion, where supported |

Refund status must remain independent from payment and order status.

---

# 8. Version 1 Payment Scope

## 8.1 Included Features

| Feature | Version 1 |
|---|---|
| Razorpay Integration | Included |
| Razorpay Test Mode | Included |
| Standard Checkout | Included |
| Credit Card | Included |
| Debit Card | Included |
| Automatic Capture | Included |
| Payment Verification | Included |
| Maximum 3 Payment Attempts | Included |
| 15-Minute Payment Window | Included |
| Full Refund | Included |
| Conditional Partial Refund | Included |
| Refund Approval Workflow | Included |
| Payment Webhooks | Included |
| Webhook Signature Verification | Included |
| Duplicate Event Protection | Included |
| Automated Reconciliation | Included |
| Payment Audit Trail | Included |
| Idempotency | Included |
| Payment Notifications | Included |
| Role-Based Payment Access | Included |
| Local Payment Demonstration | Included |

## 8.2 Excluded Features

| Feature | Version 1 |
|---|---|
| UPI Payments | Excluded |
| Net Banking | Excluded |
| Wallet Payments | Excluded |
| EMI Payments | Excluded |
| Multiple Payment Providers | Excluded |
| Live Payment Processing | Excluded |
| Production Payment Credentials | Excluded |
| Production Deployment | Excluded |

These features can be evaluated for future releases after lead approval.

---

# 9. Payment Module Database Design Considerations

The following tables are proposed for the payment module. Final schema design must be completed during database design and reviewed against the approved user stories.

| Table | Purpose |
|---|---|
| `payments` | Stores the internal payment transaction |
| `payment_attempts` | Stores individual payment attempts |
| `payment_provider_events` | Stores Razorpay webhook events |
| `refunds` | Stores full and partial refund records |
| `payment_idempotency_records` | Prevents duplicate payment and refund operations |
| `payment_reconciliations` | Stores reconciliation execution details |
| `payment_reconciliation_items` | Stores individual reconciliation results |

### Important Database Considerations

1. Use primary keys and foreign keys appropriately.
2. Maintain a relationship between orders and payments.
3. Maintain a relationship between payments and payment attempts.
4. Maintain a relationship between payments and refunds.
5. Add appropriate unique constraints for provider transaction references.
6. Add unique constraints for idempotency keys within their defined scope.
7. Prevent duplicate webhook event processing using provider event identifiers.
8. Use appropriate indexes for payment status, order ID and provider references.
9. Maintain created, updated and processed timestamps.
10. Use database transactions for operations requiring consistent payment and order updates.

---

# 10. Payment API Design Considerations

The following endpoints are proposed for API design. Their final names and mappings must be validated against the approved user stories and API documentation.

| Method | Proposed Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/payments/orders/{order_id}/initiate` | Initiate payment |
| POST | `/api/v1/payments/verify` | Verify payment |
| GET | `/api/v1/payments/{payment_id}` | Retrieve payment details |
| GET | `/api/v1/orders/{order_id}/payments` | Retrieve order payment history |
| POST | `/api/v1/webhooks/razorpay` | Receive Razorpay webhooks |
| POST | `/api/v1/admin/payments/{payment_id}/refunds` | Initiate an authorized refund |
| GET | `/api/v1/refunds/{refund_id}` | Retrieve refund details |

The API design must include:

- Request validation.
- Response schemas.
- Authentication and authorization.
- Error handling.
- Idempotency.
- Payment status validation.
- Audit logging.
- API versioning.

---

# 11. Payment Security Requirements

The payment module must follow these security practices:

1. Never store raw card details.
2. Never store CVV, OTP or card PIN.
3. Verify payment signatures on the backend.
4. Verify Razorpay webhook signatures using the webhook secret.
5. Store credentials in environment variables.
6. Never commit payment credentials to GitHub.
7. Protect payment and refund endpoints using authentication and authorization.
8. Validate order ownership before returning payment details.
9. Validate payment amount and currency.
10. Implement idempotency for payment and refund operations.
11. Prevent duplicate webhook processing.
12. Avoid logging secrets and sensitive payment information.
13. Maintain payment audit logs.
14. Use HTTPS for payment-related communication in deployed environments.

---

# 12. Payment Testing Requirements

The payment module must be tested using Razorpay Test Mode and its official test-payment scenarios.

### Functional Testing

- Successful Credit Card payment.
- Successful Debit Card payment.
- Failed payment.
- Cancelled checkout.
- Payment retry.
- Three unsuccessful attempts.
- Payment-window expiry.
- Successful payment after expiry.
- Duplicate successful payment.
- Full refund.
- Approved partial refund.
- Rejected partial refund.
- Refund failure.
- Payment amount mismatch.
- Currency mismatch.

### Integration Testing

- Razorpay Order creation.
- Payment signature verification.
- Payment status retrieval.
- Automatic capture behavior.
- Webhook signature verification.
- Duplicate webhook delivery.
- Out-of-order webhook events.
- Payment reconciliation.
- Refund initiation and status tracking.

### Security Testing

- Invalid payment signature.
- Invalid webhook signature.
- Unauthorized payment access.
- Unauthorized refund access.
- Customer accessing another customer's payment.
- Duplicate payment initiation.
- Duplicate refund initiation.
- Invalid idempotency-key reuse.
- Sensitive information exposure.

### Reliability Testing

- Razorpay timeout.
- Razorpay temporary unavailability.
- Webhook processing failure.
- Duplicate provider events.
- Payment status `UNKNOWN`.
- Reconciliation after missed webhook.
- Concurrent payment initiation requests.

---

# 13. Payment Module Acceptance Expectations

The payment module can be considered ready for the initial demonstration when:

1. Razorpay Test Mode integration works.
2. Credit Card and Debit Card test payments work.
3. Payment creation is handled by the backend.
4. Payment verification is handled by the backend.
5. Captured payment correctly confirms the internal order.
6. The three-attempt limit is enforced.
7. The 15-minute expiry rule is enforced.
8. Late successful payments are handled through the refund process.
9. Duplicate successful payments are handled safely.
10. Full refunds work.
11. Partial refunds require meaningful reasons and administrator approval.
12. Webhook signatures are verified.
13. Duplicate webhook events are handled safely.
14. Reconciliation works for unresolved transactions.
15. Payment and refund audit records are maintained.
16. Payment ownership and administrator permissions are enforced.
17. Sensitive payment credentials are not stored.
18. Automated tests cover critical payment workflows.

---

# 14. Important Implementation Notes

1. Payment state transitions must be designed explicitly.
2. Do not hold a database transaction open while waiting for an external Razorpay network request.
3. Persist payment-attempt information before initiating provider communication.
4. Use appropriate timeouts and error handling for provider API calls.
5. A timeout must not automatically be treated as a failed payment.
6. An `UNKNOWN` payment must be reconciled before allowing an unsafe retry.
7. Do not rely only on frontend checkout results.
8. Do not rely only on webhooks for final payment verification.
9. Handle webhook events that arrive more than once or out of order.
10. Use background jobs for payment expiry, reconciliation and retryable processing.
11. Protect order confirmation and inventory updates against concurrency issues.
12. Ensure only one payment is applied to an order.
13. Handle extra captured payments through the duplicate-payment refund policy.
14. Verify the actual Razorpay account configuration and API behavior during implementation, especially automatic capture settings.
15. Do not introduce production payment processing before lead approval.

---

# 15. Final Payment Business Rules Summary

| Rule ID | Business Rule | Decision |
|---|---|---|
| PBR-01 | Payment Provider | Razorpay |
| PBR-02 | Maximum Payment Attempts | 3 per order |
| PBR-03 | Pending Payment Expiry | 15 minutes |
| PBR-04 | Late Payment Success | Automatic full refund |
| PBR-05 | Duplicate Successful Payments | Refund additional captures |
| PBR-06 | Refund Approval | Role-based approval |
| PBR-07 | Partial Refund | Only with meaningful reason and admin approval |
| PBR-08 | Refund Timeline | 2 business days estimate |
| PBR-09 | Payment Methods | Credit Card and Debit Card |
| PBR-10 | Payment Amount Validation | Backend authoritative |
| PBR-11 | Webhook Security | Signature verification and idempotency |
| PBR-12 | Checkout Cancellation | Verify actual payment status |
| PBR-13 | Payment and Order Status | Separate lifecycles |
| PBR-14 | Payment Data Security | No sensitive card credentials stored |
| PBR-15 | Payment Reconciliation | Every 15 minutes |
| PBR-16 | Payment Notifications | Application feedback and email |
| PBR-17 | Provider Unavailability | Safe failure and reconciliation |
| PBR-18 | Payment Audit Trail | Complete audit history |
| PBR-19 | Idempotency | Payment and refund operations |
| PBR-20 | Payment Access Authorization | Role-based and ownership-based |

---

# 16. Document Review and Approval

**Document:** Payment Business Rules Document  
**Document ID:** EC-PBR-001  
**Version:** 1.0  
**Current Status:** Draft – Pending Documentation Review and Approval

### Approval Checklist

- [ ] All 20 payment business rules reviewed.
- [ ] Payment workflows reviewed.
- [ ] Refund workflows reviewed.
- [ ] Payment status definitions reviewed.
- [ ] Database design considerations reviewed.
- [ ] API design considerations reviewed.
- [ ] Payment security requirements reviewed.
- [ ] Testing requirements reviewed.
- [ ] Version 1 scope approved.
- [ ] Mapped against approved user stories and acceptance criteria.
- [ ] Final documentation approved and locked.

**Approval Rule:** This document must be reviewed against the approved SRS and the 18 locked Epics before it is marked final. Any change to approved user stories must follow the project's formal change-control process.

---

**End of Document**

**Document ID:** EC-PBR-001  
**Project:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.0