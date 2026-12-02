# Payment APIs Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-PAY-API-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the REST API contracts for Payment Management.

Payment Service manages payment initiation, payment attempts, provider communication, payment verification, webhook processing, refunds, reconciliation and payment audit records.

## 1.2 Payment Architecture Decisions

The following decisions are finalized for Version 1:

| Component | Decision |
|---|---|
| Payment Provider | Razorpay |
| Integration | Standard Checkout |
| Payment Mode | Test Mode |
| Currency | INR |
| Supported Methods | Credit Card and Debit Card only |
| Capture Configuration | Automatic Capture |
| Payment Verification | Backend verification |
| Webhook | Required |
| Payment Attempts | Maximum 3 per internal order |
| Payment Window | 15 minutes |
| Production Live Payments | Deferred |

No real card information or live money will be used during the initial local demonstration.

# 2. Payment API Base URL

`/api/v1/payments`

Webhook base URL:

`/api/v1/webhooks/payments`

# 3. Payment API Endpoint Catalogue

| No. | Method | Endpoint | Purpose | Access |
|---:|---|---|---|---|
| 1 | POST | /api/v1/payments/initiate | Initiate payment | Authenticated Customer |
| 2 | GET | /api/v1/payments/{payment_id}/status | Retrieve payment status | Customer / Admin |
| 3 | GET | /api/v1/payments | Retrieve payment records | Customer / Admin |
| 4 | POST | /api/v1/webhooks/payments/razorpay | Receive Razorpay webhook | Provider signature verification |
| 5 | POST | /api/v1/admin/payments/{payment_id}/refunds | Initiate authorized refund | Admin |
| 6 | GET | /api/v1/refunds/{refund_id} | Retrieve refund status | Customer / Admin |
| 7 | POST | /api/v1/admin/payments/reconciliation | Start reconciliation | Admin / Internal |
| 8 | GET | /api/v1/admin/payments/reconciliation/{reconciliation_id} | Retrieve reconciliation summary | Admin |
| 9 | GET | /api/v1/admin/payments/reconciliation/{reconciliation_id}/items | Retrieve reconciliation items | Admin |

These endpoints implement the proposed Payment Service contract. Final mapping must be checked against the approved EPIC-09 stories.

# 4. Initiate Payment API

## Endpoint

`POST /api/v1/payments/initiate`

## Purpose

Initiate a payment for an eligible order using Razorpay Standard Checkout.

## Headers

```http
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: <unique-key>
```

## Request Body – Proposed

```json
{
  "order_id": "order-uuid",
  "payment_method": "CARD"
}
```

The customer identifier must be obtained from the authenticated identity, not trusted from the request body.

## Processing Flow

1. Validate customer authentication.
2. Validate order ownership.
3. Retrieve the authoritative order amount from Order Service.
4. Validate amount and INR currency.
5. Check the order's payment eligibility.
6. Check the payment attempt limit.
7. Check the 15-minute payment window.
8. Create a payment record or attempt using idempotent processing.
9. Create the corresponding Razorpay Order through the provider API.
10. Persist the provider reference.
11. Return the required Checkout information to the frontend.

## Success Response – Proposed

HTTP 201

```json
{
  "success": true,
  "message": "Payment initiated successfully",
  "data": {
    "payment_id": "payment-uuid",
    "order_id": "order-uuid",
    "provider": "RAZORPAY",
    "provider_order_id": "razorpay-order-id",
    "amount": 330000,
    "currency": "INR",
    "payment_status": "PENDING",
    "checkout": {
      "key_id": "<test-key-id>",
      "order_id": "razorpay-order-id"
    }
  }
}
```

The example uses paise for the provider-facing amount. The internal application must use a clearly defined rupee-to-paise conversion policy.

Secret keys must never be returned to the client.

# 5. Razorpay Standard Checkout Integration

## 5.1 Frontend Responsibilities

The frontend:

1. Receives the Checkout configuration from the backend.
2. Opens Razorpay Standard Checkout.
3. Allows the customer to select an eligible card payment method.
4. Receives the provider's Checkout result.
5. Sends the required verification information to the backend.

The frontend must not determine whether the order is successfully paid.

## 5.2 Backend Responsibilities

The backend:

1. Creates the Razorpay Order.
2. Validates the internal order amount and currency.
3. Verifies the Checkout signature using the official verification procedure.
4. Retrieves or confirms the provider payment state.
5. Confirms successful capture.
6. Updates Payment Service records.
7. Communicates the verified result to Order Service through its authenticated API.

Automatic Capture is configured in Razorpay Test Mode. The backend must still verify the actual captured status before treating the payment as successful.

# 6. Payment Verification API

The final verification route must be selected and documented in the implementation contract.

Proposed endpoint:

`POST /api/v1/payments/verify`

## Request Body – Proposed

```json
{
  "payment_id": "payment-uuid",
  "razorpay_order_id": "razorpay-order-id",
  "razorpay_payment_id": "razorpay-payment-id",
  "razorpay_signature": "<checkout-signature>"
}
```

## Verification Rules

1. The payment must belong to the authenticated customer's order.
2. Provider order reference must match the stored reference.
3. Signature must be verified on the backend.
4. The provider payment must be checked.
5. Amount must match the internal payment amount.
6. Currency must match INR.
7. Captured state must be verified before order confirmation.
8. Repeated verification must be idempotent.

A successful signature verification alone must not be treated as proof that payment has been captured.

# 7. Payment Status API

## Endpoint

`GET /api/v1/payments/{payment_id}/status`

## Purpose

Retrieve the current payment status.

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Payment status retrieved successfully",
  "data": {
    "payment_id": "payment-uuid",
    "order_id": "order-uuid",
    "provider": "RAZORPAY",
    "payment_status": "CAPTURED",
    "amount": 3300.00,
    "currency": "INR",
    "captured_at": "2026-12-02T10:05:00Z"
  }
}
```

The customer can access only payment information associated with their own orders. Administrators require the appropriate permission.

# 8. Payment List API

## Endpoint

`GET /api/v1/payments`

## Purpose

Retrieve payment records visible to the authenticated customer or authorized administrator.

Proposed query parameters:

| Parameter | Purpose |
|---|---|
| page | Page number |
| page_size | Page size |
| payment_status | Filter by status |
| order_id | Filter by order |
| start_date | Start date |
| end_date | End date |

Customer access must be restricted to their own payment records.

# 9. Razorpay Webhook API

## Endpoint

`POST /api/v1/webhooks/payments/razorpay`

## Purpose

Receive asynchronous payment and refund event notifications from Razorpay.

## Webhook Processing Flow

1. Receive the raw HTTP request body.
2. Read the webhook signature header.
3. Verify the signature using the configured webhook secret and provider-required procedure.
4. Reject invalid signatures.
5. Identify the provider event.
6. Deduplicate using the provider event identifier.
7. Persist the verified event safely.
8. Process the event according to its type.
9. Apply valid payment or refund state transitions.
10. Notify Order Service when the verified business outcome requires an update.
11. Record the processing result.

## Supported Event Categories

The final event list must be based on the Razorpay integration configuration and official documentation.

Relevant event categories include:

- Payment authorized.
- Payment captured.
- Payment failed.
- Refund processed.
- Refund-related status changes.

## Important Rules

- Verify the signature against the raw body.
- Do not trust webhook payloads before signature verification.
- Webhooks can be delivered more than once.
- Events may arrive out of order.
- Duplicate events must not create duplicate business effects.
- A failed webhook processing attempt must be safely recoverable.
- A browser callback is not a substitute for webhook processing.

## Response

Return the provider-appropriate successful acknowledgement after the event has been safely accepted for processing.

Do not acknowledge an event as successfully processed if it was neither safely persisted nor processed according to the agreed recovery design.

# 10. Refund API

## Endpoint

`POST /api/v1/admin/payments/{payment_id}/refunds`

## Purpose

Initiate an authorized refund for a captured payment.

## Request Body – Proposed

```json
{
  "refund_amount": 3300.00,
  "reason": "Approved customer refund",
  "refund_type": "FULL"
}
```

## Business Rules

1. Only authorized administrators can approve customer-requested refunds.
2. Refunds must be associated with a valid captured payment.
3. Refund amount must be positive.
4. Total successful and processing refunds must not exceed the eligible captured amount.
5. Partial refunds require a meaningful reason and authorized administrator approval.
6. Refund initiation must be idempotent.
7. Provider response and refund status must be recorded.
8. Refund processing status must be tracked separately from payment status.

Automatic full refunds for late successful payments and duplicate successful captures follow the finalized payment rules and do not require the normal customer-requested refund approval workflow.

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Refund initiated successfully",
  "data": {
    "refund_id": "refund-uuid",
    "payment_id": "payment-uuid",
    "provider_refund_id": "razorpay-refund-id",
    "refund_amount": 3300.00,
    "refund_status": "PROCESSING"
  }
}
```

# 11. Refund Status API

## Endpoint

`GET /api/v1/refunds/{refund_id}`

## Purpose

Retrieve refund status.

## Response – Proposed

```json
{
  "success": true,
  "message": "Refund status retrieved successfully",
  "data": {
    "refund_id": "refund-uuid",
    "payment_id": "payment-uuid",
    "refund_amount": 3300.00,
    "currency": "INR",
    "refund_status": "SUCCEEDED",
    "created_at": "2026-12-02T10:10:00Z"
  }
}
```

Customer ownership and administrator permissions must be enforced.

The customer-facing estimate is two business days after successful refund initiation. This is an estimate, not a guaranteed issuer credit date.

# 12. Payment Reconciliation APIs

## Start Reconciliation

`POST /api/v1/admin/payments/reconciliation`

Purpose:

Start a reconciliation operation for unresolved payment and refund records.

The finalized policy requires reconciliation of unresolved `PENDING`, `AUTHORIZED` and `UNKNOWN` payments every 15 minutes.

## Retrieve Reconciliation

`GET /api/v1/admin/payments/reconciliation/{reconciliation_id}`

Purpose:

Retrieve reconciliation execution status and summary.

## Retrieve Reconciliation Items

`GET /api/v1/admin/payments/reconciliation/{reconciliation_id}/items`

Purpose:

Retrieve individual reconciliation results.

## Reconciliation Responsibilities

- Identify unresolved payment states.
- Compare internal payment information with provider information.
- Identify amount or currency mismatches.
- Identify unresolved refunds.
- Identify late successful payments.
- Identify duplicate successful captures.
- Apply only valid, idempotent corrective actions.
- Record audit information.

The reconciliation schedule is a business requirement; its execution mechanism must be defined in the background processing and infrastructure design.

# 13. Payment Status Definitions

| Status | Meaning |
|---|---|
| INITIATED | Internal payment initiation started |
| PENDING | Payment is awaiting final resolution |
| AUTHORIZED | Provider indicates authorization |
| CAPTURED | Payment successfully captured |
| FAILED | Payment failed |
| CANCELLED | Payment cancelled |
| EXPIRED | Payment window expired |
| UNKNOWN | Outcome cannot currently be confirmed |

Payment status must remain separate from order status.

# 14. Refund Status Definitions

| Status | Meaning |
|---|---|
| PENDING | Refund request is pending |
| PROCESSING | Refund is being processed |
| SUCCEEDED | Refund successfully processed |
| FAILED | Refund failed |
| UNKNOWN | Refund outcome cannot be confirmed |
| CANCELLED | Refund cancelled |

# 15. Important Payment Business Rules

The following rules are mandatory for the API design.

1. Maximum three payment attempts per internal order.
2. Payment completion window is 15 minutes from internal order creation.
3. Late successful payment after expiry must trigger automatic full refund; the order must not be reactivated.
4. Only one captured payment can be applied to an order.
5. Additional successful captures must be automatically refunded.
6. Customer-requested refunds require authorized administrator approval.
7. Partial refunds require a meaningful reason and authorized approval.
8. Refund estimate is two business days after successful refund initiation, not a guaranteed bank credit date.
9. Version 1 supports credit cards and debit cards only.
10. Backend determines the authoritative amount and INR currency.
11. Webhook signatures must be verified and events deduplicated.
12. Closing Checkout does not automatically mean payment failed.
13. Payment and order statuses must remain separate.
14. Card numbers, CVV, PIN and OTP must never be stored.
15. Reconciliation must run every 15 minutes for the specified unresolved states.
16. Relevant success, failure and refund notifications must avoid duplicates.
17. Provider outages and uncertain outcomes must be handled using UNKNOWN and reconciliation.
18. Payment, refund, webhook and reconciliation actions must be auditable.
19. Critical payment operations must be idempotent.
20. Payment access must enforce role and ownership permissions.

# 16. Payment Error Codes

| Error Code | Meaning |
|---|---|
| PAYMENT_ORDER_INVALID | Order is invalid |
| PAYMENT_ORDER_EXPIRED | Payment window expired |
| PAYMENT_ATTEMPT_LIMIT | Maximum payment attempts reached |
| PAYMENT_AMOUNT_MISMATCH | Amount mismatch |
| PAYMENT_CURRENCY_MISMATCH | Currency mismatch |
| PAYMENT_SIGNATURE_INVALID | Invalid provider signature |
| PAYMENT_CAPTURE_NOT_CONFIRMED | Capture not confirmed |
| PAYMENT_ALREADY_CAPTURED | Payment already captured |
| PAYMENT_PROVIDER_UNAVAILABLE | Provider unavailable |
| PAYMENT_STATUS_UNKNOWN | Outcome cannot be confirmed |
| REFUND_NOT_ELIGIBLE | Refund not permitted |
| REFUND_LIMIT_EXCEEDED | Refund amount exceeds eligible amount |
| PAYMENT_PERMISSION_DENIED | Insufficient permissions |

# 17. Payment Security

1. Razorpay secret keys must remain on the backend.
2. Only Test Mode keys are used for the initial demonstration.
3. Webhook signatures must be verified.
4. Payment requests must use server-calculated amounts.
5. Do not store card numbers, CVV, PIN or OTP.
6. Avoid logging secrets and sensitive provider payload fields.
7. Use idempotency for payment and refund operations.
8. Enforce customer ownership and administrator permissions.
9. Validate provider references and amounts.
10. Maintain audit records for payment state changes.

# 18. API Testing Requirements

- Successful payment initiation.
- Invalid order.
- Payment attempt limit.
- Expired payment window.
- Invalid amount.
- Invalid currency.
- Successful signature verification.
- Invalid signature.
- Payment authorization without capture.
- Captured payment verification.
- Duplicate webhook.
- Invalid webhook.
- Out-of-order webhook.
- Provider timeout.
- Unknown payment outcome.
- Late successful payment and automatic refund.
- Duplicate successful capture and automatic refund.
- Authorized customer refund.
- Unauthorized refund attempt.
- Partial refund.
- Refund amount limit.
- Refund status retrieval.
- Reconciliation of unresolved payment.
- Reconciliation of unresolved refund.
- Concurrent payment and refund requests.

# 19. External Integration

Razorpay integration must follow the provider's official documentation for:

- Standard Checkout.
- Test Mode.
- Order creation.
- Signature verification.
- Payment retrieval.
- Automatic capture configuration.
- Webhook signature verification.
- Refund processing.

Official references:

- https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/
- https://razorpay.com/docs/payments/payment-gateway/test-card-details/
- https://razorpay.com/docs/webhooks/
- https://razorpay.com/docs/api/payments/

# 20. Conclusion

This document defines the Payment Service API contracts for Razorpay Test Mode integration, payment initiation, verification, status retrieval, webhook processing, refunds and reconciliation.

All payment operations must follow the finalized EPIC-09 business rules.

**Document Status:** Draft for Review  
**Approval:** Pending