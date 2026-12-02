# EPIC-09: Payment Management

**Document ID:** EC-AGILE-EPIC-09  
**Version:** 1.1  
**Status:** Updated Draft – Pending Review and Approval  
**Project:** E-Commerce Backend API – Online Shopping Management System  
**Payment Provider:** Razorpay  
**Payment Integration:** Razorpay Standard Checkout  
**Payment Environment:** Test Mode  
**Currency:** INR  
**Payment Methods:** Credit Card and Debit Card  
**Capture Mode:** Automatic Capture  

---

# 1. Epic Overview

## 1.1 Business Objective

Process customer payments securely and reliably, integrate Razorpay as the payment provider, maintain accurate financial transaction records, handle payment failures and refunds, and ensure payment consistency between the application and the payment provider.

## 1.2 Primary Actors

- Customer
- System
- Payment Provider (Razorpay)
- Administrator

## 1.3 Epic Scope

1. Initiate payments for valid orders.
2. Integrate Razorpay Test Mode.
3. Support Credit Card and Debit Card payments.
4. Implement automatic payment capture.
5. Process verified successful payments.
6. Handle payment failures and retries.
7. Enforce a maximum of three payment attempts per order.
8. Enforce a 15-minute pending-payment window.
9. Retrieve payment status.
10. Store provider transaction references.
11. View customer payment history.
12. Initiate eligible full and conditional partial refunds.
13. Retrieve refund status.
14. Implement payment and refund idempotency.
15. Verify Razorpay webhook signatures.
16. Process duplicate and out-of-order webhook events safely.
17. Reconcile local payment records against Razorpay records.
18. Maintain payment audit trails.
19. Protect payment data through role-based and ownership-based authorization.
20. Handle provider unavailability and uncertain payment outcomes.
21. Notify customers about payment and refund events.

## 1.4 Common Business Rules

1. Only valid and eligible orders can be submitted for payment.
2. The backend is the single source of truth for the payable amount.
3. Payment amount and currency must match the internal order.
4. INR is the only supported currency in Version 1.
5. The frontend must never be trusted as the authority for payment success.
6. Razorpay Standard Checkout will handle sensitive card information.
7. Raw card numbers, CVV, card PINs, OTPs and banking credentials must never be stored in PostgreSQL.
8. Provider transaction references must be stored for reconciliation.
9. Every payment attempt must be traceable.
10. Payment and order statuses must be maintained separately.
11. Refund statuses must also be maintained independently.
12. Payment and refund operations must be idempotent.
13. Webhook signatures must be verified before processing events.
14. Duplicate webhook events must not cause duplicate financial operations.
15. Provider network failures must not automatically be treated as confirmed payment failures.
16. Refund amounts must not exceed the remaining refundable amount.
17. Full refunds are supported.
18. Partial refunds require a meaningful reason and authorized administrator approval.
19. Late successful payments after order expiry must be refunded automatically.
20. Additional successful captures for an already-paid order must be refunded automatically.
21. A maximum of three payment attempts is allowed per internal order.
22. The payment completion window is 15 minutes from internal order creation.
23. Uncertain payment states must be reconciled before unsafe retries or inventory release.
24. Customer-requested refunds require authorized administrator approval.
25. Automatic refunds for late and duplicate captures do not require manual approval.
26. The customer-facing refund estimate is two business days after successful refund initiation.
27. Razorpay Test Mode will be used for the initial local demonstration.
28. Payment-provider credentials must be stored securely.
29. Financial records must not be silently deleted or overwritten.
30. Payment reconciliation must identify mismatches between local and provider records.
31. Scheduled reconciliation must run every 15 minutes for unresolved payment records.
32. Payment operations must maintain an audit trail.
33. Customer payment access must be restricted to the customer's own records.
34. Authorized administrator permissions must control manual refund and reconciliation operations.
35. External provider calls must not occur while holding long-running database transactions.

---

# 2. Detailed User Stories

# US-PAY-001: Initiate Payment for an Order

**User Story:**

As a customer, I want to initiate payment for my order so that I can complete checkout.

**Business Purpose:**

Customers must be able to initiate payment for a valid order using an enabled payment method. The backend must verify order ownership, order eligibility, payable amount, currency and payment-attempt eligibility before creating a traceable payment attempt and initiating a Razorpay Order.

## Definition of Ready (DoR)

- Order creation functionality must be available.
- Order payment eligibility rules must be defined.
- Supported payment methods must be identified.
- Razorpay integration requirements must be documented.
- Order amount and currency must be available from trusted backend records.
- Payment and payment-attempt lifecycle statuses must be defined.
- Maximum payment-attempt policy must be established.
- Payment expiry policy must be established.
- Idempotency requirements must be documented.
- Payment failure and timeout behavior must be documented.
- Automatic capture configuration must be confirmed for the Razorpay Test Mode account.

## Definition of Done (DoD)

- An eligible order can initiate payment.
- Backend validates order ownership and payment eligibility.
- Payment amount and currency are obtained from trusted order records.
- A payment attempt is persisted before provider communication.
- The Razorpay Order is created securely.
- Provider references are stored where available.
- Maximum three payment attempts per order are enforced.
- The 15-minute payment window is enforced.
- Duplicate initiation requests are handled safely.
- Payment initiation does not automatically confirm an order.
- Unit and integration tests pass.

## Acceptance Criteria

1. Only an authenticated customer or approved system workflow can initiate payment.
2. The associated order must exist.
3. The customer must own the order unless an authorized administrative workflow is used.
4. The order must be eligible for payment.
5. The order must have a valid outstanding payable amount.
6. The backend must calculate or retrieve the authoritative payable amount.
7. The payment amount must match the order's outstanding amount.
8. The currency must match the order currency.
9. Only INR is supported in Version 1.
10. Only Credit Card and Debit Card payment methods are supported.
11. The backend must create an internal payment record and payment-attempt record.
12. The initial payment status must be `INITIATED` or another approved initial state.
13. The backend must create the corresponding Razorpay Order.
14. The system must store the Razorpay Order ID.
15. The application must use Automatic Capture configuration.
16. The system must allow a maximum of three payment attempts per internal order.
17. A fourth payment attempt must be rejected.
18. The payment completion window must be 15 minutes from internal order creation.
19. Payment initiation must be rejected if the order has expired.
20. The payment attempt must be associated with the correct internal order.
21. The system must not mark the order as paid merely because payment initiation succeeded.
22. Provider initiation responses must be validated before being stored as trusted payment information.
23. Repeated requests with the same idempotency key must not create duplicate payment operations.
24. Reusing the same idempotency key with different request data must be rejected.
25. Provider timeouts or uncertain responses must be handled without assuming payment failure or success.
26. If a provider request may have succeeded but the response is unavailable, the payment must be reconciled before another attempt is allowed.
27. Provider calls must not occur while holding long-running database transactions.

## Required Field Names

**Request fields:**
- `order_id`
- `payment_method`
- `idempotency_key`

**Response fields:**
- `payment_id`
- `order_id`
- `payment_reference`
- `razorpay_order_id`
- `payment_status`
- `amount`
- `currency`
- `provider_name`
- `payment_initiation_data`
- `attempt_number`
- `maximum_attempts`
- `payment_expires_at`
- `created_at`

**Database fields – payments:**
- `id`
- `order_id`
- `customer_id`
- `payment_reference`
- `provider_name`
- `razorpay_order_id`
- `provider_payment_id`
- `payment_method`
- `amount`
- `currency`
- `payment_status`
- `idempotency_key`
- `created_at`
- `updated_at`

**Database fields – payment_attempts:**
- `id`
- `payment_id`
- `order_id`
- `attempt_number`
- `provider_payment_id`
- `attempt_status`
- `started_at`
- `completed_at`

**Suggested API:**
- `POST /api/v1/payments/initiate`

**Suggested service methods:**
- `initiate_payment()`
- `validate_order_payment_eligibility()`
- `calculate_outstanding_amount()`
- `create_payment_attempt()`
- `validate_payment_attempt_limit()`
- `validate_payment_expiry()`

**Dependencies:**
- EPIC-01: Authentication and Authorization
- EPIC-05: Inventory Management
- EPIC-08: Order Management
- EPIC-13: Pricing, Tax and Shipping
- EPIC-16: Application Architecture and Database Foundation

---

# US-PAY-002: Integrate Payment Provider Sandbox

**User Story:**

As the system, I want to integrate a payment sandbox so that payment workflows can be tested.

**Business Purpose:**

The application must integrate Razorpay Test Mode to test payment initiation, successful payments, failures, automatic capture, webhooks and refunds without processing real customer payments.

## Definition of Ready (DoR)

- Razorpay provider selection must be completed.
- Razorpay Test Mode account and credentials must be available.
- Razorpay API documentation must be reviewed.
- Standard Checkout requirements must be identified.
- Automatic capture requirements must be documented.
- Payment and refund operations must be identified.
- Authentication and signature-verification requirements must be understood.
- Provider timeout and error behavior must be documented.
- Environment-specific configuration requirements must be established.

## Definition of Done (DoD)

- Application can communicate with Razorpay Test Mode.
- Credentials are configured securely.
- Payment initiation works in Test Mode.
- Credit Card and Debit Card scenarios can be tested.
- Automatic capture behavior is verified.
- Provider responses are parsed and validated.
- Webhook configuration is available.
- Refund operations can be tested.
- Network and provider errors are handled safely.
- Automated integration tests or controlled sandbox tests are completed.

## Acceptance Criteria

1. The system must connect to the configured Razorpay Test Mode environment.
2. Sandbox credentials must be stored outside source code.
3. The application must support separate Test Mode and production configuration.
4. Razorpay requests must follow the provider's documented API contract.
5. Razorpay Order creation must be performed by the backend.
6. The frontend must use Razorpay Standard Checkout.
7. Credit Card and Debit Card payment scenarios must be supported.
8. UPI, Net Banking, Wallets and EMI are excluded from Version 1.
9. Automatic Capture must be configured and verified in Test Mode.
10. Actual capture behavior must be checked against Razorpay account and API configuration.
11. Provider responses must be validated.
12. Provider errors must be mapped into controlled application errors.
13. Network timeouts must be handled safely.
14. The system must support testing successful payment scenarios.
15. The system must support testing failed payment scenarios.
16. Refund operations must be testable in Test Mode.
17. Sandbox payment operations must not be represented as real financial settlements.
18. Provider integration logs must not contain secrets or sensitive payment credentials.
19. Razorpay API keys and webhook secrets must never be committed to GitHub.
20. Production payment processing is excluded from the initial local demonstration.

## Required Field Names

**Configuration fields:**
- `PAYMENT_PROVIDER`
- `PAYMENT_PROVIDER_BASE_URL`
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `RAZORPAY_WEBHOOK_SECRET`
- `PAYMENT_TIMEOUT_SECONDS`
- `PAYMENT_ENVIRONMENT`
- `PAYMENT_CAPTURE_MODE`

**Internal provider request fields:**
- `merchant_reference`
- `amount`
- `currency`
- `customer_reference`
- `receipt`

**Internal provider response fields:**
- `razorpay_order_id`
- `provider_payment_id`
- `provider_status`
- `provider_message`
- `payment_url`
- `created_at`

**Suggested architecture components:**
- `PaymentProviderInterface`
- `RazorpayPaymentProvider`
- `PaymentProviderFactory`
- `PaymentService`

**Suggested configuration:**
- Environment variables or a secure secret-management mechanism.

**Dependencies:**
- US-PAY-001
- US-PAY-003
- US-PAY-004
- US-PAY-008
- US-PAY-011
- EPIC-16
- EPIC-18

---

# US-PAY-003: Process Verified Successful Payments

**User Story:**

As the system, I want to process verified successful payments so that orders can be confirmed.

**Business Purpose:**

The system must update payment and order states only after trustworthy confirmation that Razorpay has successfully captured the payment.

## Definition of Ready (DoR)

- Payment initiation must be available.
- Razorpay signature-verification requirements must be defined.
- Provider transaction reference fields must be available.
- Automatic capture behavior must be defined.
- Order confirmation rules must be agreed.
- Inventory reservation consumption behavior must be defined.
- Duplicate event handling must be designed.
- Payment state transitions must be documented.
- Late successful payment behavior must be documented.
- Duplicate successful capture handling must be documented.

## Definition of Done (DoD)

- Provider payment success is verified.
- Payment status is updated safely to `CAPTURED`.
- Payment amount and currency are validated.
- The associated order is updated according to the approved confirmation policy.
- Inventory reservation is processed through EPIC-05.
- Duplicate success events do not cause repeated processing.
- Additional captured payments are identified and refunded.
- Late successful payments after order expiry are handled through the automatic refund process.
- Payment and order updates are consistent.
- Tests cover valid, invalid, duplicate and late success events.

## Acceptance Criteria

1. Payment success must be confirmed through a trusted provider response or verified webhook.
2. Frontend redirects or browser parameters must not be sufficient proof of payment.
3. The Razorpay Payment ID must be validated.
4. The provider-reported amount must match the expected payment amount.
5. The provider-reported currency must match the expected order currency.
6. The payment must belong to the correct internal order and merchant account.
7. Only a valid successful capture can move the payment into `CAPTURED`.
8. The order must be updated according to the approved payment-confirmation rule.
9. The order must not be confirmed more than once.
10. Inventory reservation must be consumed or finalized through EPIC-05.
11. The system must record the verified provider result.
12. Duplicate success events must not confirm or process the same payment twice.
13. If local processing fails after provider capture, the event must be safely retryable or recoverable through reconciliation.
14. Payment confirmation must not depend solely on the customer returning to the application.
15. Payment and order statuses must remain independent.
16. Only one captured payment may be applied to an internal order.
17. Additional successful captures for the same order must not trigger another order confirmation or fulfilment.
18. Additional successful captures must be refunded automatically to the original payment method.
19. The application must record each additional capture and its refund separately.
20. If a payment is captured after the order has expired, the order must not be reactivated automatically.
21. A late captured payment must be fully refunded automatically.
22. Refund initiation must be idempotent.
23. Uncertain captures must be reconciled before applying payment or refund operations.
24. Every payment confirmation and additional-capture refund must be auditable.
25. Customer notification must be triggered for successful payment and applicable refund events.

## Required Field Names

**Internal event fields:**
- `payment_id`
- `order_id`
- `provider_payment_id`
- `razorpay_order_id`
- `provider_status`
- `amount`
- `currency`
- `provider_event_id`
- `captured_at`

**Database fields – payments:**
- `payment_status`
- `provider_payment_id`
- `razorpay_order_id`
- `provider_transaction_id`
- `paid_at`
- `updated_at`

**Suggested service methods:**
- `verify_payment_success()`
- `process_successful_payment()`
- `confirm_order_after_payment()`
- `finalize_inventory_reservation()`
- `detect_duplicate_capture()`
- `initiate_duplicate_payment_refund()`
- `handle_late_payment_capture()`

**Dependencies:**
- US-PAY-001
- US-PAY-002
- US-PAY-006
- US-PAY-010
- US-PAY-011
- US-PAY-012
- EPIC-05
- EPIC-08
- EPIC-14
- EPIC-15

---

# US-PAY-004: Handle Payment Failures

**User Story:**

As the system, I want to handle payment failures so that unsuccessful purchases are managed safely.

**Business Purpose:**

The system must manage unsuccessful payment attempts without incorrectly confirming orders, losing financial records or leaving inventory reservations in an inconsistent state.

## Definition of Ready (DoR)

- Payment statuses must be defined.
- Provider failure responses must be understood.
- Timeout and uncertain-result scenarios must be documented.
- Maximum three-attempt policy must be established.
- 15-minute payment window must be established.
- Inventory reservation expiry rules must be available.
- Order pending and cancellation behavior must be defined.
- Checkout cancellation behavior must be documented.
- Provider unavailability behavior must be documented.

## Definition of Done (DoD)

- Failed payments are recorded.
- Order payment state is updated appropriately.
- Inventory reservation is retained or released according to policy.
- Retry behavior is supported within the allowed limits.
- Uncertain provider outcomes are not incorrectly marked as failed.
- Duplicate failure events are handled safely.
- Payment expiry is handled safely.
- Provider unavailability is handled safely.
- Customers receive appropriate payment feedback.
- Tests cover provider failures, timeouts, checkout cancellation and retries.

## Acceptance Criteria

1. Provider-confirmed payment failures must be recorded.
2. The payment status must be updated to the appropriate failure state.
3. A failed payment must not confirm the order.
4. The system must distinguish confirmed failure from uncertain provider outcomes.
5. A provider timeout must not automatically be interpreted as payment failure.
6. The order must remain `PENDING_PAYMENT` while its payment window is active and retries remain available.
7. The maximum number of payment attempts must be three per internal order.
8. The fourth payment attempt must be rejected.
9. The payment completion window must be 15 minutes from internal order creation.
10. After three unsuccessful attempts, no further payment initiation is allowed.
11. If the 15-minute payment window expires without a successful payment, the order becomes eligible for expiry/cancellation.
12. Before releasing inventory, the backend must reconcile any `PENDING`, `AUTHORIZED` or `UNKNOWN` payment.
13. Inventory reservation must be retained or released according to EPIC-05.
14. Closing Razorpay Checkout must not automatically mark payment as `FAILED`.
15. The backend must establish the actual provider payment status before marking an attempt `CANCELLED`.
16. A cancelled checkout may be retried if the order is still eligible.
17. If Razorpay is unavailable before an attempt is created, the request must not count as a failed payment attempt.
18. If a request may have reached Razorpay but the response times out, payment status must be treated as `UNKNOWN`.
19. The system must reconcile an `UNKNOWN` payment before allowing a potentially duplicate retry.
20. Repeated failure events must not create duplicate financial operations.
21. Failure reason and provider reference must be recorded where available.
22. Customers must receive an appropriate payment result without sensitive provider details.
23. Failed payment attempts must remain available for audit and reconciliation.
24. The expiry and cancellation process must be idempotent.

## Required Field Names

**Internal event fields:**
- `payment_id`
- `order_id`
- `provider_payment_id`
- `provider_status`
- `failure_code`
- `failure_message`
- `provider_event_id`

**Database fields:**
- `payment_status`
- `failure_code`
- `failure_message`
- `failed_at`
- `updated_at`

**Suggested payment statuses:**
- `INITIATED`
- `PENDING`
- `AUTHORIZED`
- `CAPTURED`
- `FAILED`
- `CANCELLED`
- `EXPIRED`
- `UNKNOWN`

**Suggested service methods:**
- `process_payment_failure()`
- `handle_payment_timeout()`
- `validate_payment_retry_eligibility()`
- `validate_payment_expiry()`
- `release_or_retain_inventory_reservation()`
- `reconcile_unknown_payment()`

**Dependencies:**
- US-PAY-001
- US-PAY-003
- US-PAY-010
- US-PAY-011
- US-PAY-012
- EPIC-05
- EPIC-08
- EPIC-15

---

# US-PAY-005: Retrieve Payment Status

**User Story:**

As a customer, I want to retrieve payment status so that I can understand the result of a transaction.

**Business Purpose:**

Customers must be able to see the status of their payment attempts without accessing sensitive provider or internal financial information.

## Definition of Ready (DoR)

- Payment records must be available.
- Payment ownership rules must be defined.
- Payment status values must be established.
- Customer-facing status information must be agreed.
- Sensitive information disclosure rules must be documented.
- Payment and order status separation must be defined.

## Definition of Done (DoD)

- Customers can retrieve payment status for their own payments.
- Payment ownership is enforced.
- Only approved payment information is returned.
- Payment status reflects verified backend records.
- Payment-attempt details are available where appropriate.
- Tests cover valid and unauthorized requests.

## Acceptance Criteria

1. An authenticated customer can retrieve the status of their payment.
2. The requested payment must exist.
3. The payment must belong to the authenticated customer.
4. The response must include payment status.
5. The response must include payment amount and currency.
6. The response must include the related order reference.
7. The response may include a customer-safe transaction reference.
8. Raw provider credentials, card information and sensitive internal data must not be exposed.
9. Payment status must reflect the backend's verified record.
10. An unknown or unauthorized payment reference must not expose another customer's payment information.
11. Payment status and order status must be represented separately.
12. Payment attempt history must be available where appropriate.
13. The response must distinguish `INITIATED`, `PENDING`, `AUTHORIZED`, `CAPTURED`, `FAILED`, `CANCELLED`, `EXPIRED` and `UNKNOWN`.
14. A payment with `UNKNOWN` status must not be presented as successfully completed.
15. Refund status must not be represented as payment status.
16. Sensitive card details must not be returned.
17. Masked card network and last four digits may be returned only if provided by Razorpay and required.

## Required Field Names

**Path fields:**
- `payment_id`

**Response fields:**
- `payment_id`
- `order_id`
- `order_number`
- `payment_status`
- `amount`
- `currency`
- `payment_method`
- `payment_reference`
- `attempt_number`
- `created_at`
- `paid_at`

**Suggested API:**
- `GET /api/v1/payments/{payment_id}/status`

**Suggested service methods:**
- `get_payment_status()`
- `validate_payment_ownership()`
- `get_payment_attempt_history()`

**Dependencies:**
- US-PAY-001
- US-PAY-003
- US-PAY-004
- US-PAY-006
- EPIC-01
- EPIC-08

---

# US-PAY-006: Store Provider Transaction References

**User Story:**

As the system, I want to store provider transaction references so that payments can be reconciled.

**Business Purpose:**

The application must preserve identifiers returned by Razorpay so that transactions can be traced, refunds can be processed, duplicate captures can be identified and reconciliation can be performed.

## Definition of Ready (DoR)

- Razorpay reference fields must be identified.
- Provider-specific uniqueness requirements must be documented.
- Payment attempt relationships must be defined.
- Provider event identifiers must be understood.
- Refund reference requirements must be available.
- Reconciliation requirements must be available.
- Sensitive provider data retention rules must be defined.

## Definition of Done (DoD)

- Razorpay transaction references are persisted.
- Appropriate uniqueness constraints are applied.
- Provider references are associated with the correct payment attempt.
- Duplicate reference handling is implemented.
- Historical references remain available for audit.
- Payment and refund references are searchable by authorized workflows.
- Tests cover duplicate and missing provider references.

## Acceptance Criteria

1. The system must store Razorpay Order IDs returned during provider order creation.
2. The system must store Razorpay Payment IDs returned during payment processing.
3. Razorpay transaction identifiers must be associated with the relevant internal payment and attempt.
4. Provider identifiers must be unique within the appropriate provider or merchant-account scope.
5. The database must enforce applicable uniqueness constraints.
6. The system must store provider event identifiers where available.
7. The system must store Razorpay Refund IDs where applicable.
8. Missing provider references must be handled according to the provider's documented lifecycle.
9. Duplicate provider references must not create duplicate payment records.
10. Provider references must remain available for refund and reconciliation operations.
11. The system must not store unnecessary sensitive payment credentials.
12. Authorized reconciliation workflows must be able to search provider references.
13. Payment and refund references must be maintained for audit history.
14. The application must preserve references for additional captured payments and their refunds.

## Required Field Names

**Database fields – payments:**
- `id`
- `order_id`
- `customer_id`
- `provider_name`
- `razorpay_order_id`
- `provider_payment_id`
- `provider_transaction_id`
- `merchant_reference`
- `payment_reference`
- `amount`
- `currency`
- `created_at`

**Database fields – payment_provider_events:**
- `id`
- `provider_name`
- `provider_event_id`
- `provider_transaction_id`
- `event_type`
- `received_at`

**Database fields – refunds:**
- `id`
- `payment_id`
- `provider_refund_id`
- `refund_amount`
- `refund_status`

**Suggested constraints:**
- Unique Razorpay Order reference within the applicable account scope.
- Unique provider payment reference within provider/account scope.
- Unique provider event reference within provider scope.
- Unique provider refund reference within provider/account scope, where applicable.

**Suggested service methods:**
- `store_provider_references()`
- `validate_provider_reference_uniqueness()`
- `store_provider_refund_reference()`

**Dependencies:**
- US-PAY-001
- US-PAY-002
- US-PAY-003
- US-PAY-008
- US-PAY-011
- US-PAY-012

---

# US-PAY-007: View Customer Payment History

**User Story:**

As a customer, I want to view payment history so that I can review transactions.

**Business Purpose:**

Customers must be able to retrieve their payment attempts and completed transactions, including relevant order references, payment statuses and refund information where appropriate.

## Definition of Ready (DoR)

- Payment records must be persisted.
- Customer ownership rules must be defined.
- Payment history response structure must be documented.
- Pagination and filtering requirements must be established.
- Sensitive financial information disclosure rules must be agreed.
- Payment and refund status presentation must be defined.

## Definition of Done (DoD)

- Customers can retrieve their payment history.
- Ownership is validated.
- Payment attempts and relevant statuses are returned.
- Pagination is supported.
- Sensitive provider data is excluded.
- Refund information is displayed only for related customer payments.
- Tests cover empty, multiple and unauthorized histories.

## Acceptance Criteria

1. Only authenticated customers can retrieve payment history.
2. The system must retrieve records using the authenticated customer's identity.
3. Only the customer's payment records must be returned.
4. Each record must include payment reference.
5. Each record must include related order reference.
6. Each record must include payment status.
7. Each record must include amount and currency.
8. The response must include payment creation and completion timestamps where available.
9. The history must support pagination.
10. The system may support filtering by payment status and date range.
11. Sensitive provider credentials and card information must not be returned.
12. Payment attempts must be traceable.
13. Refund information may be displayed for payments belonging to the authenticated customer.
14. Refund status must be displayed independently from payment status.
15. Customers must not access another customer's payment or refund records.
16. Sensitive card information must not be exposed in payment history.
17. Masked card details may be displayed only when returned by Razorpay and required.

## Required Field Names

**Query fields:**
- `page`
- `page_size`
- `payment_status`
- `start_date`
- `end_date`

**Response fields:**
- `payments`
- `payment_id`
- `payment_reference`
- `order_id`
- `order_number`
- `payment_status`
- `amount`
- `currency`
- `payment_method`
- `created_at`
- `paid_at`
- `attempts`
- `refunds`

**Suggested API:**
- `GET /api/v1/payments`

**Suggested service methods:**
- `get_customer_payment_history()`
- `filter_payment_history()`
- `paginate_payment_history()`
- `get_customer_payment_refunds()`

**Dependencies:**
- US-PAY-001
- US-PAY-005
- US-PAY-009
- EPIC-01
- EPIC-08

---

# US-PAY-008: Initiate Eligible Refunds

**User Story:**

As an authorized user, I want to initiate refunds so that eligible payment amounts can be returned.

**Business Purpose:**

Authorized administrators or approved automated workflows must be able to initiate refunds for eligible captured payments, including approved order cancellations, returns, late successful payments and duplicate successful captures.

The application must support full refunds and conditionally approved partial refunds.

## Definition of Ready (DoR)

- Payment transaction history must be available.
- Refund eligibility rules must be documented.
- Remaining refundable amount calculation must be defined.
- Return approval dependency must be available.
- Staff refund permissions must be defined.
- Automatic refund scenarios must be documented.
- Partial refund approval requirements must be documented.
- Provider refund API requirements must be reviewed.
- Refund idempotency and retry rules must be documented.
- Refund status lifecycle must be defined.

## Definition of Done (DoD)

- Only authorized actors or approved automated workflows can initiate refunds.
- Refund eligibility is validated.
- Refund amount is validated against the remaining refundable amount.
- Full refunds are supported.
- Partial refunds require a meaningful reason and authorized administrator approval.
- Automatic refunds are supported for late and duplicate successful captures.
- Refund attempt is persisted.
- Provider refund operation is processed safely.
- Provider references and results are stored.
- Duplicate refund requests are prevented.
- Refund status is updated only after provider confirmation.
- Unit and integration tests pass.

## Acceptance Criteria

1. Only authorized administrators or approved system workflows can initiate a refund.
2. The associated payment must exist.
3. The original payment must have been successfully captured.
4. The payment must be eligible for refund.
5. Refund amount must be greater than zero.
6. Refund amount must not exceed the remaining refundable amount.
7. Remaining refundable amount must account for previous successful refunds.
8. The total of successful and processing refunds must be checked to prevent over-refunding.
9. Refund reason must be recorded.
10. The system must create a traceable refund record.
11. The provider refund request must use the correct original Razorpay Payment ID.
12. Provider calls must not occur while holding a long-running database transaction.
13. Repeated requests must not create duplicate refunds.
14. Provider refund results must be verified before marking the refund successful.
15. Failed refund attempts must remain traceable.
16. Refund operations must be retryable according to provider and application policies.
17. The system must retain complete financial history.
18. Inventory restoration must be handled separately through the approved return and inspection workflow.
19. Full refunds must be supported for eligible captured payments.
20. Partial refunds must not be allowed by default.
21. A partial refund must require a meaningful reason and relevant supporting details.
22. An authorized administrator must review and approve a customer-requested partial refund.
23. Partial refund records must include requested amount, approved amount, reason and approving administrator.
24. The combined value of all successful refunds must never exceed the original captured amount.
25. Customer-requested refunds must follow the approval workflow.
26. Automatic refunds for late successful payments after order expiry must not require manual approval.
27. Automatic refunds for additional successful captures must not require manual approval.
28. A late successful payment must be refunded in full.
29. An additional successful capture for an order already paid must be refunded in full.
30. Automatic refunds must also be idempotent and auditable.
31. The application must store the Razorpay Refund ID where available.
32. Refund status must remain `PROCESSING` until success is confirmed by Razorpay.
33. A refund request accepted by Razorpay must not automatically be treated as a successful refund.
34. The customer-facing refund estimate must be two business days after successful refund initiation.
35. The application must clearly communicate that the two-business-day timeline is an estimate and actual credit timing depends on the bank/card issuer.
36. Failed or uncertain refunds must be reconciled and flagged for administrator attention.
37. Customer notifications must be triggered for relevant refund status changes.

## Required Field Names

**Request fields:**
- `payment_id`
- `refund_amount`
- `refund_reason`
- `return_id` (optional)
- `idempotency_key`
- `refund_type`
- `supporting_details` (where applicable)

**Response fields:**
- `refund_id`
- `payment_id`
- `order_id`
- `refund_amount`
- `refund_status`
- `provider_refund_id`
- `refund_type`
- `created_at`
- `estimated_refund_completion_date`

**Database fields – refunds:**
- `id`
- `payment_id`
- `order_id`
- `return_id`
- `refund_amount`
- `refund_reason`
- `refund_type`
- `refund_status`
- `provider_refund_id`
- `idempotency_key`
- `requested_by`
- `approved_by`
- `approval_status`
- `created_by`
- `created_at`
- `updated_at`

**Suggested refund statuses:**
- `PENDING`
- `PROCESSING`
- `SUCCEEDED`
- `FAILED`
- `UNKNOWN`
- `CANCELLED`

**Suggested API:**
- `POST /api/v1/admin/payments/{payment_id}/refunds`

**Suggested service methods:**
- `validate_refund_eligibility()`
- `calculate_remaining_refundable_amount()`
- `validate_partial_refund_approval()`
- `initiate_provider_refund()`
- `process_refund_result()`
- `handle_automatic_late_payment_refund()`
- `handle_duplicate_capture_refund()`

**Dependencies:**
- US-PAY-006
- US-PAY-010
- US-PAY-011
- US-PAY-012
- EPIC-01
- EPIC-08
- EPIC-14
- EPIC-15

---

# US-PAY-009: View Refund Status

**User Story:**

As a customer, I want to view refund status so that I know when money is returned.

**Business Purpose:**

Customers must be able to track the progress of refunds associated with their payments and understand whether a refund is pending, processing, successful or failed.

## Definition of Ready (DoR)

- Refund records must be available.
- Customer refund ownership rules must be defined.
- Refund status lifecycle must be documented.
- Provider refund reference fields must be available.
- Customer-facing refund response structure must be agreed.
- Refund notification requirements must be documented.
- Two-business-day estimated timeline must be defined.

## Definition of Done (DoD)

- Customers can retrieve refund information for their own payments.
- Refund ownership is enforced.
- Refund statuses and relevant timestamps are returned.
- Sensitive provider data is excluded.
- The estimated refund timeline is communicated.
- Tests cover multiple refund states and unauthorized access.

## Acceptance Criteria

1. An authenticated customer can retrieve their refund status.
2. The refund must exist.
3. The refund must be associated with a payment belonging to the authenticated customer.
4. The response must include refund reference.
5. The response must include refund amount and currency.
6. The response must include refund status.
7. The response must include creation and completion timestamps where available.
8. The system must distinguish pending, processing, successful, failed and unknown refunds.
9. Provider-specific sensitive data must not be exposed.
10. The system must not display an unverified refund as completed.
11. Refund status must be independent of payment and order status.
12. The customer must see an estimated refund timeline of two business days after successful refund initiation.
13. The displayed timeline must be described as an estimate, not a guaranteed bank credit date.
14. The system must display a customer-friendly message when the refund remains in processing.
15. The customer must receive a notification when the refund succeeds or fails.
16. The system must not send duplicate refund notifications for duplicate provider events.
17. The customer must not access refund records belonging to another customer.
18. Sensitive payment information must not be returned.

## Required Field Names

**Path fields:**
- `refund_id`

**Response fields:**
- `refund_id`
- `payment_id`
- `order_id`
- `refund_amount`
- `currency`
- `refund_status`
- `created_at`
- `completed_at`
- `estimated_refund_completion_date`
- `customer_message`

**Suggested API:**
- `GET /api/v1/refunds/{refund_id}`

**Suggested service methods:**
- `get_refund_status()`
- `validate_refund_ownership()`
- `get_refund_timeline()`

**Dependencies:**
- US-PAY-008
- US-PAY-007
- EPIC-01
- EPIC-08
- EPIC-15

---

# US-PAY-010: Implement Payment Idempotency

**User Story:**

As the system, I want payment operations to be idempotent so that duplicate requests do not cause duplicate charges or refunds.

**Business Purpose:**

Customers may submit the same payment request more than once because of network problems, page refreshes, retries or delayed responses. The system must prevent duplicate financial operations.

## Definition of Ready (DoR)

- Payment operations requiring idempotency must be identified.
- Idempotency-key generation and scope must be defined.
- Key storage and uniqueness rules must be documented.
- Razorpay provider idempotency capabilities must be reviewed.
- Duplicate request response behavior must be established.
- Concurrent request scenarios must be designed.
- Webhook-event deduplication must be defined.
- Refund idempotency requirements must be defined.

## Definition of Done (DoD)

- Idempotency keys are validated and persisted.
- Duplicate requests return a safe existing result.
- Concurrent duplicate requests do not create duplicate payment operations.
- Refund initiation uses idempotency.
- Provider idempotency support is used where available.
- Key conflicts and payload mismatches are handled.
- Webhook events are deduplicated.
- Tests cover sequential and concurrent duplicate requests.

## Acceptance Criteria

1. Payment initiation must support idempotency.
2. Refund initiation must support idempotency.
3. Each supported financial operation must have a stable idempotency key.
4. The same key and same request payload must not create a second financial operation.
5. Repeated requests must return the original operation result or an appropriate in-progress response.
6. Reusing the same key with a different payload must be rejected.
7. Idempotency keys must be scoped appropriately to the customer, operation or merchant context.
8. Concurrent duplicate requests must not create duplicate charges or refunds.
9. Provider idempotency mechanisms must be used where supported.
10. Local idempotency records and financial operations must be persisted consistently.
11. Idempotency records must be retained for an approved period.
12. Tests must simulate duplicate requests and concurrent processing.
13. Payment initiation must not exceed the maximum three attempts per order.
14. Duplicate initiation requests with the same idempotency key must not consume additional payment attempts.
15. Duplicate webhook events must not create duplicate payment or refund updates.
16. Out-of-order webhook events must not incorrectly revert a more advanced payment status.
17. Duplicate successful payment captures must be detected.
18. Only one successful capture may be applied to an internal order.
19. Additional successful captures must be refunded without duplicate refund operations.
20. Automatic late-payment refunds must be idempotent.
21. Reconciliation jobs must be idempotent.
22. Payment expiry operations must be idempotent.
23. Duplicate notification processing must not send repeated customer notifications for the same business event.

## Required Field Names

**Request fields:**
- `idempotency_key`

**Internal fields:**
- `operation_type`
- `request_hash`
- `operation_status`
- `response_reference`

**Database fields – payment_idempotency_records:**
- `id`
- `idempotency_key`
- `operation_type`
- `customer_id`
- `request_hash`
- `operation_status`
- `payment_id`
- `refund_id`
- `response_reference`
- `created_at`
- `expires_at`

**Suggested service methods:**
- `validate_idempotency_key()`
- `get_existing_idempotent_result()`
- `process_idempotent_payment_operation()`
- `process_idempotent_refund_operation()`
- `deduplicate_provider_event()`

**Dependencies:**
- US-PAY-001
- US-PAY-003
- US-PAY-004
- US-PAY-008
- US-PAY-011
- EPIC-16
- EPIC-17

---

# US-PAY-011: Verify Payment Webhook Signatures

**User Story:**

As the system, I want to verify webhook signatures so that false payment events are rejected.

**Business Purpose:**

Razorpay sends asynchronous events to notify the application about payment success, failure, refunds and other transaction changes. The system must verify the authenticity of these events before processing them.

## Definition of Ready (DoR)

- Razorpay webhook documentation must be reviewed.
- Webhook signature algorithm must be identified.
- Webhook secret configuration must be available.
- Required request headers must be documented.
- Raw request-body handling requirements must be understood.
- Duplicate webhook event behavior must be defined.
- Provider event types must be mapped to internal payment events.
- Out-of-order event processing requirements must be documented.
- Webhook retry and failure handling must be designed.

## Definition of Done (DoD)

- Webhook signatures are verified according to Razorpay documentation.
- Invalid signatures are rejected.
- Webhook events are validated before processing.
- Duplicate events are handled idempotently.
- Out-of-order events are handled safely.
- Event processing failures can be retried safely.
- Webhook records are auditable.
- Payment and refund events are processed correctly.
- Tests cover valid, invalid, duplicate and replayed webhook events.

## Acceptance Criteria

1. The webhook endpoint must accept requests from Razorpay.
2. The system must verify the signature using the provider's documented method.
3. Signature verification must use the correct webhook secret and required request data.
4. Raw request-body bytes must be preserved where required by the provider's signing algorithm.
5. Invalid signatures must be rejected.
6. Missing required signature headers must be rejected.
7. The system must validate event structure and required fields after signature verification.
8. The provider event identifier must be checked for duplicate processing.
9. Duplicate events must not create duplicate payment or refund updates.
10. The system must validate that the event relates to a known payment or refund where required.
11. Events with mismatched amount, currency or transaction references must not be trusted.
12. Valid events must be processed using controlled internal services.
13. Webhook processing must be retryable if internal processing fails.
14. The system must log appropriate event metadata without exposing secrets.
15. Replay protection must follow the provider's documented event-identification and verification mechanisms where supported.
16. Webhook events must be processed idempotently.
17. Out-of-order events must not cause payment status regression.
18. A `payment.authorized` event must not be treated as proof of successful capture.
19. The application must use verified captured payment status before confirming an order.
20. A `payment.captured` event must be validated against the correct order, amount and currency.
21. Duplicate captured events must not confirm an order more than once.
22. Additional captured payments for the same order must trigger the approved duplicate-capture refund workflow.
23. Late captured payments after order expiry must trigger the approved automatic full-refund workflow.
24. Refund-related webhook events must update refund status only after validation.
25. A refund must not be marked `SUCCEEDED` merely because its request was accepted.
26. Webhook receipt and processing outcomes must be recorded for audit purposes.
27. Webhook secrets must be stored outside source code.
28. Webhook endpoint access must be controlled according to the provider's authentication and signature-verification requirements.

## Required Field Names

**Incoming webhook data:**
- `provider_event_id`
- `event_type`
- `provider_payment_id`
- `provider_transaction_id`
- `provider_refund_id`
- `event_timestamp`
- `signature_header`

**Database fields – payment_provider_events:**
- `id`
- `provider_name`
- `provider_event_id`
- `event_type`
- `event_status`
- `signature_verified`
- `received_at`
- `processed_at`
- `processing_error`

**Suggested API:**
- `POST /api/v1/webhooks/payments/{provider_name}`

**Suggested service methods:**
- `verify_webhook_signature()`
- `validate_webhook_event()`
- `check_duplicate_webhook_event()`
- `process_verified_webhook_event()`
- `handle_out_of_order_event()`
- `process_captured_payment_event()`
- `process_refund_webhook_event()`

**Dependencies:**
- US-PAY-002
- US-PAY-003
- US-PAY-004
- US-PAY-006
- US-PAY-008
- US-PAY-010
- EPIC-16
- EPIC-15

---

# US-PAY-012: Payment Reconciliation

**User Story:**

As an administrator, I want payment reconciliation so that local records can be compared with provider records.

**Business Purpose:**

The system must help administrators identify differences between the application's payment and refund records and Razorpay transaction records.

Examples include:

- Razorpay reports successful payment while local status remains pending.
- Local payment record exists but provider transaction reference is missing.
- Provider and local amounts differ.
- A refund is successful at Razorpay but still processing locally.
- A payment event was missed because of a webhook or network failure.
- A duplicate successful capture has occurred.
- A late payment was captured after internal order expiry.
- An automatic refund has not completed or has an uncertain status.

## Definition of Ready (DoR)

- Provider transaction references must be stored.
- Payment history must be available.
- Reconciliation data source must be identified.
- Razorpay transaction lookup or report-export capabilities must be reviewed.
- Comparison fields must be defined.
- Mismatch categories and investigation workflow must be documented.
- Administrator permissions must be available.
- Reconciliation schedule must be established.
- Automatic refund and duplicate-capture reconciliation rules must be documented.
- Reconciliation idempotency requirements must be defined.

## Definition of Done (DoD)

- Authorized administrators can view reconciliation results.
- Automated reconciliation runs every 15 minutes for unresolved payments.
- Local and provider records can be compared.
- Mismatches are identified.
- Reconciliation results are persisted or traceable.
- No financial record is automatically changed without a verified correction rule.
- Duplicate captures and late payments are identified.
- Unresolved refund transactions are identified.
- Reconciliation reports can be filtered.
- Tests cover matching and mismatching transactions.

## Acceptance Criteria

1. Only authorized administrators can access reconciliation functionality and reports.
2. The system must retrieve or import provider transaction information through an approved Razorpay mechanism.
3. The system must compare provider records against local payment records.
4. The comparison must include provider reference, transaction status, amount and currency.
5. Refund records must be included where provider data supports refund reconciliation.
6. Matching transactions must be identifiable.
7. Mismatched transactions must be identifiable.
8. Missing local records and missing provider records must be reported.
9. The system must identify payment status mismatches.
10. The system must identify amount or currency mismatches.
11. Reconciliation results must include relevant transaction references.
12. Administrators must be able to investigate mismatches.
13. Automated corrections must only occur through explicitly approved and verified rules.
14. Reconciliation must not silently overwrite financial records.
15. Reconciliation execution time and result status must be recorded.
16. A scheduled reconciliation job must run every 15 minutes for unresolved `PENDING`, `AUTHORIZED` and `UNKNOWN` payments.
17. Reconciliation must also identify unresolved refunds.
18. Reconciliation must be triggered when payment verification or webhook processing identifies an uncertain transaction.
19. The system must identify payments captured by Razorpay but not updated locally.
20. The system must identify payments with unknown or conflicting status.
21. The system must identify duplicate successful captures associated with the same internal order.
22. Additional successful captures must be flagged for the automatic refund workflow.
23. Successful captures received after internal order expiry must be flagged for the late-payment refund workflow.
24. The system must identify refunds that remain unresolved.
25. The system must compare the original captured amount against total successful refunds.
26. The system must identify any refund total that exceeds the captured amount.
27. Reconciliation operations must be idempotent.
28. Repeated reconciliation runs must not create duplicate refunds or order confirmations.
29. Internal payment status must only be updated after verifying authoritative provider status.
30. Unresolved discrepancies must be flagged for administrator attention.
31. Reconciliation history must be retained for audit purposes.
32. Reconciliation execution failures must be logged and safely retried.

## Required Field Names

**Request/query fields:**
- `provider_name`
- `start_date`
- `end_date`
- `reconciliation_status`
- `payment_status`
- `page`
- `page_size`

**Response fields:**
- `reconciliation_id`
- `provider_name`
- `reconciliation_status`
- `total_records`
- `matched_records`
- `mismatched_records`
- `missing_local_records`
- `missing_provider_records`
- `duplicate_captures`
- `unresolved_refunds`
- `started_at`
- `completed_at`

**Database fields – payment_reconciliations:**
- `id`
- `provider_name`
- `reconciliation_status`
- `start_date`
- `end_date`
- `total_records`
- `matched_records`
- `mismatched_records`
- `started_at`
- `completed_at`
- `created_by`

**Database fields – payment_reconciliation_items:**
- `id`
- `reconciliation_id`
- `payment_id`
- `provider_transaction_id`
- `local_status`
- `provider_status`
- `local_amount`
- `provider_amount`
- `local_currency`
- `provider_currency`
- `match_status`
- `mismatch_reason`
- `created_at`

**Suggested APIs:**
- `POST /api/v1/admin/payments/reconciliation`
- `GET /api/v1/admin/payments/reconciliation/{reconciliation_id}`
- `GET /api/v1/admin/payments/reconciliation/{reconciliation_id}/items`

**Suggested service methods:**
- `run_payment_reconciliation()`
- `retrieve_provider_transactions()`
- `compare_payment_records()`
- `identify_payment_mismatches()`
- `identify_duplicate_captures()`
- `reconcile_unknown_payments()`
- `reconcile_refund_records()`

**Dependencies:**
- US-PAY-003
- US-PAY-004
- US-PAY-006
- US-PAY-007
- US-PAY-008
- US-PAY-009
- US-PAY-011
- EPIC-12
- EPIC-15
- EPIC-17

---

# 3. Payment Lifecycle

Payment lifecycle must be separate from order fulfillment status.

## 3.1 Payment Statuses

| Status | Meaning |
|---|---|
| `INITIATED` | Payment attempt created |
| `PENDING` | Awaiting provider result |
| `AUTHORIZED` | Payment authorized; capture confirmation pending |
| `CAPTURED` | Provider-confirmed successful capture |
| `FAILED` | Provider-confirmed payment failure |
| `CANCELLED` | Payment attempt cancelled |
| `EXPIRED` | Payment attempt expired |
| `UNKNOWN` | Outcome cannot currently be confirmed |

**Important rules:**

1. `AUTHORIZED` does not mean that payment has been captured.
2. Only verified `CAPTURED` status can trigger normal order confirmation.
3. `UNKNOWN` must be reconciled before unsafe retries or inventory release.
4. A payment attempt can fail while the internal order remains pending.
5. Payment statuses must not be used as substitutes for order statuses.
6. Status transitions must be validated to prevent regression caused by delayed or out-of-order events.

## 3.2 Refund Statuses

| Status | Meaning |
|---|---|
| `PENDING` | Refund request recorded |
| `PROCESSING` | Refund initiated with provider |
| `SUCCEEDED` | Provider-confirmed refund |
| `FAILED` | Provider-confirmed refund failure |
| `UNKNOWN` | Refund result cannot currently be established |
| `CANCELLED` | Refund cancelled where supported |

A refund request is not the same as a successful refund. The application must wait for verified provider confirmation.

## 3.3 Order Status Relationship

Payment and order lifecycles must remain independent.

Example:

- Payment `FAILED` → Order may remain `PENDING_PAYMENT`.
- Payment `CAPTURED` and verified → Order may become `CONFIRMED`.
- Payment `UNKNOWN` → Order confirmation must wait for reconciliation.
- Order expired → Late successful capture must trigger the refund process.
- Refund `SUCCEEDED` → Does not automatically mean the order status must be changed to `REFUNDED` without following the order lifecycle rules.

Final order-status transitions must remain aligned with EPIC-08.

---

# 4. Proposed Payment and Refund Workflows

## 4.1 Payment Processing Workflow

1. Customer submits payment initiation.
2. Backend validates order ownership and payment eligibility.
3. Backend validates stock reservation and outstanding amount.
4. Backend calculates the final payable amount, including applicable discounts, GST and shipping.
5. Backend validates the 15-minute payment window and three-attempt limit.
6. Backend creates an internal payment record and attempt.
7. Backend commits its database transaction.
8. Backend creates the Razorpay Order.
9. Backend stores the Razorpay Order ID.
10. Frontend launches Razorpay Standard Checkout.
11. Customer completes or closes checkout.
12. Backend verifies the payment response and signature as applicable.
13. Backend retrieves or verifies authoritative payment status.
14. Backend validates amount, currency, order reference and provider payment reference.
15. Backend processes the result idempotently.
16. If captured and valid, the backend applies payment to the order.
17. Order confirmation and inventory finalization are coordinated with EPIC-05 and EPIC-08.
18. Webhook events are verified and processed independently.
19. Uncertain transactions are reconciled.
20. Customer notification is triggered.

## 4.2 Payment Failure and Retry Workflow

1. Record the failed or cancelled payment attempt.
2. Keep the order pending while its 15-minute payment window is active.
3. Allow another attempt if fewer than three attempts have been made.
4. Do not count an initiation request as a failed payment attempt if no provider payment attempt was created.
5. If the provider request times out after it may have reached Razorpay, mark the payment `UNKNOWN`.
6. Reconcile before permitting an unsafe retry.
7. After three unsuccessful attempts, reject further attempts.
8. At 15-minute expiry, reconcile uncertain payments before cancelling the order or releasing reserved inventory.

## 4.3 Refund Processing Workflow

1. Identify the refund reason and refund source.
2. Validate original payment capture.
3. Validate refund eligibility.
4. Calculate remaining refundable amount.
5. Determine whether the refund is full or partial.
6. Require meaningful reason and administrator approval for partial refunds.
7. Create an internal refund record.
8. Generate or validate an idempotency key.
9. Initiate the refund through Razorpay.
10. Store the Razorpay Refund ID.
11. Set status to `PROCESSING`.
12. Verify final status through webhooks or provider status checks.
13. Mark `SUCCEEDED` only after provider confirmation.
14. Notify the customer.
15. Reconcile unresolved refund transactions.

---

# 5. Proposed Database Design

Final schema, relationships, constraints, indexes and migrations must be confirmed during database design.

## 5.1 payments

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| order_id | UUID | Related order |
| customer_id | UUID | Customer |
| payment_reference | VARCHAR | Internal reference |
| provider_name | VARCHAR | Payment provider |
| razorpay_order_id | VARCHAR | Razorpay Order ID |
| provider_payment_id | VARCHAR | Razorpay Payment ID |
| provider_transaction_id | VARCHAR | Provider transaction reference |
| payment_method | VARCHAR | Payment method |
| amount | NUMERIC(12,2) | Payment amount |
| currency | VARCHAR(3) | Currency |
| payment_status | VARCHAR | Payment status |
| idempotency_key | VARCHAR | Request deduplication |
| failure_code | VARCHAR | Failure code |
| failure_message | TEXT | Safe failure details |
| paid_at | TIMESTAMPTZ | Capture timestamp |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update |

## 5.2 payment_attempts

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Parent payment |
| order_id | UUID | Related order |
| attempt_number | INTEGER | Attempt sequence |
| provider_payment_id | VARCHAR | Provider attempt reference |
| attempt_status | VARCHAR | Attempt status |
| failure_code | VARCHAR | Failure code |
| started_at | TIMESTAMPTZ | Start timestamp |
| completed_at | TIMESTAMPTZ | Completion timestamp |

## 5.3 refunds

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Original payment |
| order_id | UUID | Related order |
| return_id | UUID | Related return, if applicable |
| refund_amount | NUMERIC(12,2) | Refund amount |
| refund_reason | TEXT | Reason |
| refund_type | VARCHAR | Full or partial |
| refund_status | VARCHAR | Refund lifecycle |
| provider_refund_id | VARCHAR | Provider refund reference |
| idempotency_key | VARCHAR | Duplicate prevention |
| requested_by | UUID | Requesting actor |
| approved_by | UUID | Approving administrator |
| approval_status | VARCHAR | Approval result |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

## 5.4 payment_provider_events

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| provider_name | VARCHAR | Provider |
| provider_event_id | VARCHAR | Provider event reference |
| event_type | VARCHAR | Event type |
| event_status | VARCHAR | Processing state |
| signature_verified | BOOLEAN | Signature verification |
| received_at | TIMESTAMPTZ | Receipt timestamp |
| processed_at | TIMESTAMPTZ | Processing timestamp |
| processing_error | TEXT | Safe error information |

## 5.5 payment_idempotency_records

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| idempotency_key | VARCHAR | Request key |
| operation_type | VARCHAR | Payment or refund |
| customer_id | UUID | Requesting customer |
| request_hash | VARCHAR | Payload fingerprint |
| operation_status | VARCHAR | Processing state |
| payment_id | UUID | Associated payment |
| refund_id | UUID | Associated refund |
| response_reference | VARCHAR | Operation reference |
| created_at | TIMESTAMPTZ | Creation timestamp |
| expires_at | TIMESTAMPTZ | Retention boundary |

## 5.6 payment_reconciliations

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| provider_name | VARCHAR | Provider |
| reconciliation_status | VARCHAR | Run status |
| start_date | DATE | Period start |
| end_date | DATE | Period end |
| total_records | INTEGER | Total compared |
| matched_records | INTEGER | Matched records |
| mismatched_records | INTEGER | Mismatched records |
| started_at | TIMESTAMPTZ | Run start |
| completed_at | TIMESTAMPTZ | Run completion |
| created_by | UUID | Administrator or system |

## 5.7 payment_reconciliation_items

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| reconciliation_id | UUID | Parent run |
| payment_id | UUID | Local payment |
| provider_transaction_id | VARCHAR | Provider transaction |
| local_status | VARCHAR | Local status |
| provider_status | VARCHAR | Provider status |
| local_amount | NUMERIC(12,2) | Local amount |
| provider_amount | NUMERIC(12,2) | Provider amount |
| local_currency | VARCHAR(3) | Local currency |
| provider_currency | VARCHAR(3) | Provider currency |
| match_status | VARCHAR | Comparison result |
| mismatch_reason | TEXT | Difference explanation |
| created_at | TIMESTAMPTZ | Creation timestamp |

## 5.8 payment_audit_logs

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| payment_id | UUID | Related payment, nullable where appropriate |
| refund_id | UUID | Related refund, nullable where appropriate |
| actor_type | VARCHAR | Customer, administrator or system |
| actor_id | UUID | Actor reference |
| action | VARCHAR | Payment/refund action |
| previous_status | VARCHAR | Previous status |
| new_status | VARCHAR | New status |
| reference_id | VARCHAR | Provider/internal reference |
| metadata | JSONB | Safe additional information |
| created_at | TIMESTAMPTZ | Event timestamp |

Audit records must not contain card credentials, CVV, OTPs, API secrets or unnecessary sensitive information.

---

# 6. Suggested API Summary

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/payments/initiate` | Initiate payment |
| GET | `/api/v1/payments/{payment_id}/status` | Retrieve payment status |
| GET | `/api/v1/payments` | Customer payment history |
| POST | `/api/v1/admin/payments/{payment_id}/refunds` | Initiate authorized refund |
| GET | `/api/v1/refunds/{refund_id}` | Retrieve refund status |
| POST | `/api/v1/webhooks/payments/{provider_name}` | Receive provider webhook |
| POST | `/api/v1/admin/payments/reconciliation` | Run reconciliation |
| GET | `/api/v1/admin/payments/reconciliation/{reconciliation_id}` | View reconciliation result |
| GET | `/api/v1/admin/payments/reconciliation/{reconciliation_id}/items` | View mismatch details |

Final endpoint names must be reviewed against the existing API design and approved user stories.

---

# 7. Payment Security and Authorization

1. Never store raw card numbers, CVV, card PINs or OTPs.
2. Razorpay Checkout handles sensitive card information.
3. Verify payment signatures on the backend.
4. Verify Razorpay webhook signatures.
5. Store API credentials and webhook secrets outside source code.
6. Never commit payment credentials to GitHub.
7. Protect payment and refund endpoints using authentication and authorization.
8. Validate order ownership before returning payment details.
9. Validate payment amount and currency.
10. Implement idempotency for payment and refund operations.
11. Prevent duplicate webhook processing.
12. Avoid logging secrets and sensitive payment information.
13. Maintain payment audit logs.
14. Customers can view only their own payment history.
15. Customers can view only refunds associated with their own payments.
16. Customers cannot access administrative refund APIs.
17. Authorized administrators can view payment records according to their assigned permissions.
18. Only authorized administrators can approve customer-requested refunds.
19. System-level payment processing and webhook operations must use controlled backend permissions.
20. Unauthorized access attempts must be rejected and logged.
21. Mask sensitive payment information in API responses wherever appropriate.
22. Store masked card network and last four digits only if returned by Razorpay and required.

---

# 8. Payment Notifications

The payment module must coordinate with EPIC-15: Notification Management.

Required notifications:

1. Successful payment.
2. Failed payment.
3. Successful refund.
4. Failed refund.
5. Relevant refund-processing updates.
6. Duplicate charge and refund information where applicable.

Requirements:

- Display immediate payment results in the application.
- Use customer-friendly messages.
- Do not expose provider secrets or internal errors.
- Prevent duplicate notifications caused by duplicate webhook events.
- Use an email testing service during the initial local demonstration.
- Do not send real customer emails during local testing unless explicitly configured and approved.

---

# 9. Cross-Story Dependencies

| User Story | Dependencies | Reason |
|---|---|---|
| US-PAY-001 | EPIC-01, EPIC-05, EPIC-08, EPIC-13, EPIC-16 | Authenticated order payment, amount and inventory eligibility |
| US-PAY-002 | US-PAY-001, EPIC-16, EPIC-18 | Razorpay integration and environment configuration |
| US-PAY-003 | US-PAY-001, US-PAY-002, US-PAY-006, US-PAY-010, US-PAY-011 | Verified capture and order confirmation |
| US-PAY-004 | US-PAY-001, US-PAY-003, US-PAY-010, US-PAY-011, EPIC-05, EPIC-08 | Failure, retry, expiry and inventory handling |
| US-PAY-005 | US-PAY-001, US-PAY-003, US-PAY-006, EPIC-01 | Customer payment status |
| US-PAY-006 | US-PAY-001, US-PAY-002, US-PAY-003, US-PAY-011 | Provider reference storage |
| US-PAY-007 | US-PAY-001, US-PAY-005, US-PAY-009, EPIC-01 | Customer payment history |
| US-PAY-008 | US-PAY-006, US-PAY-010, US-PAY-011, EPIC-08, EPIC-14 | Refund eligibility and provider operation |
| US-PAY-009 | US-PAY-008, US-PAY-007, EPIC-01, EPIC-15 | Customer refund status and notifications |
| US-PAY-010 | US-PAY-001, US-PAY-003, US-PAY-008, US-PAY-011, EPIC-16, EPIC-17 | Duplicate financial operation protection |
| US-PAY-011 | US-PAY-002, US-PAY-003, US-PAY-004, US-PAY-006, US-PAY-008, US-PAY-010, EPIC-16 | Authentic webhook processing |
| US-PAY-012 | US-PAY-003, US-PAY-004, US-PAY-006, US-PAY-007, US-PAY-008, US-PAY-009, US-PAY-011, EPIC-12, EPIC-17 | Financial record comparison |

---

# 10. Common Definition of Ready

Before implementation:

1. User-story intent is clear.
2. Acceptance criteria are reviewed.
3. Payment and refund state transitions are defined.
4. Razorpay integration contract is understood.
5. Required request, response and database fields are documented.
6. Amount and currency validation rules are agreed.
7. Maximum three-attempt policy is specified.
8. Fifteen-minute payment expiry policy is specified.
9. Automatic capture configuration is understood.
10. Idempotency and duplicate-event behavior are specified.
11. Refund approval and partial-refund policies are specified.
12. Security and secret-management requirements are defined.
13. Order and inventory dependencies are identified.
14. Failure, retry and timeout scenarios are documented.
15. Webhook and reconciliation requirements are identified.
16. Payment notification requirements are identified.
17. Test cases are prepared.

# 11. Common Definition of Done

A story is complete only when:

1. Implementation follows the modular monolith architecture.
2. Payment business logic is implemented in the service layer.
3. Pydantic schemas validate API input and output.
4. SQLAlchemy transactions are implemented correctly.
5. PostgreSQL constraints and Alembic migrations are included where required.
6. Provider communication uses a dedicated integration layer.
7. Secrets are not committed to Git.
8. Sensitive payment data is not stored unnecessarily.
9. Payment and refund operations are idempotent where required.
10. Webhook verification is implemented where applicable.
11. Payment and order statuses remain independent.
12. Payment expiry and retry limits are enforced.
13. Refund approval rules are enforced.
14. Payment audit logs are maintained.
15. Unit and integration tests pass.
16. Failure, timeout and duplicate-event scenarios are tested.
17. Reconciliation scenarios are tested.
18. API documentation is updated.
19. No unresolved critical defects remain.
20. Code review is completed.
21. Git changes are committed and pushed.
22. Acceptance criteria are verified.

---

# 12. Payment Business Rule Traceability Matrix

| Business Rule ID | Business Rule | Related User Stories |
|---|---|---|
| PBR-01 | Razorpay provider selection | US-PAY-001, US-PAY-002 |
| PBR-02 | Maximum 3 payment attempts | US-PAY-001, US-PAY-004, US-PAY-010 |
| PBR-03 | 15-minute payment expiry | US-PAY-001, US-PAY-004 |
| PBR-04 | Late payment success and automatic refund | US-PAY-003, US-PAY-008, US-PAY-011, US-PAY-012 |
| PBR-05 | Duplicate successful payment and automatic refund | US-PAY-003, US-PAY-008, US-PAY-010, US-PAY-012 |
| PBR-06 | Refund approval policy | US-PAY-008 |
| PBR-07 | Conditional partial refunds | US-PAY-008 |
| PBR-08 | Two-business-day refund estimate | US-PAY-008, US-PAY-009 |
| PBR-09 | Credit Card and Debit Card only | US-PAY-001, US-PAY-002 |
| PBR-10 | Backend payment amount validation | US-PAY-001, US-PAY-002, US-PAY-003 |
| PBR-11 | Webhook signature verification and processing | US-PAY-011 |
| PBR-12 | Checkout cancellation handling | US-PAY-004 |
| PBR-13 | Separate payment and order statuses | US-PAY-003, US-PAY-004, US-PAY-005 |
| PBR-14 | Payment data storage and security | US-PAY-002, US-PAY-005, US-PAY-006, US-PAY-007 |
| PBR-15 | Automated reconciliation every 15 minutes | US-PAY-012 |
| PBR-16 | Payment and refund notifications | US-PAY-003, US-PAY-004, US-PAY-008, US-PAY-009 |
| PBR-17 | Razorpay service unavailability | US-PAY-001, US-PAY-002, US-PAY-004 |
| PBR-18 | Payment audit trail | US-PAY-003, US-PAY-006, US-PAY-008, US-PAY-011, US-PAY-012 |
| PBR-19 | Payment and refund idempotency | US-PAY-001, US-PAY-003, US-PAY-008, US-PAY-010, US-PAY-011 |
| PBR-20 | Payment data access authorization | US-PAY-005, US-PAY-007, US-PAY-008, US-PAY-009, US-PAY-012 |

---

# 13. Version 1 Payment Scope

## 13.1 Included Features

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

## 13.2 Excluded Features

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

# 14. Testing Requirements

## 14.1 Functional Testing

- Successful Credit Card payment.
- Successful Debit Card payment.
- Failed payment.
- Cancelled checkout.
- Payment retry.
- Three unsuccessful attempts.
- Fourth attempt rejection.
- Payment-window expiry.
- Successful payment after expiry.
- Duplicate successful payment.
- Full refund.
- Approved partial refund.
- Rejected partial refund.
- Refund failure.
- Payment amount mismatch.
- Currency mismatch.
- Two-business-day estimate display.

## 14.2 Integration Testing

- Razorpay Order creation.
- Payment signature verification.
- Payment status retrieval.
- Automatic capture behavior.
- Webhook signature verification.
- Duplicate webhook delivery.
- Out-of-order webhook events.
- Payment reconciliation.
- Refund initiation and status tracking.
- Late successful payment refund.
- Duplicate capture refund.

## 14.3 Security Testing

- Invalid payment signature.
- Invalid webhook signature.
- Unauthorized payment access.
- Unauthorized refund access.
- Customer accessing another customer's payment.
- Duplicate payment initiation.
- Duplicate refund initiation.
- Invalid idempotency-key reuse.
- Sensitive information exposure.
- Unauthorized partial-refund approval.
- Unauthorized reconciliation access.

## 14.4 Reliability Testing

- Razorpay timeout.
- Razorpay temporary unavailability.
- Webhook processing failure.
- Duplicate provider events.
- Payment status `UNKNOWN`.
- Reconciliation after missed webhook.
- Concurrent payment initiation requests.
- Concurrent refund initiation requests.
- Payment expiry and reconciliation race conditions.

---

# 15. Review and Approval Status

**EPIC-09: Payment Management**

- Total user stories: 12
- Existing user story IDs retained: 12
- Updated user stories: 12
- Payment business rules incorporated: 20
- Payment traceability matrix: Added
- Payment workflows: Updated
- Payment statuses: Updated
- Refund statuses: Updated
- Database design considerations: Updated
- API design considerations: Updated
- Testing requirements: Updated
- Implementation status: Not started

## Approval Checklist

- [ ] US-PAY-001 reviewed and approved.
- [ ] US-PAY-002 reviewed and approved.
- [ ] US-PAY-003 reviewed and approved.
- [ ] US-PAY-004 reviewed and approved.
- [ ] US-PAY-005 reviewed and approved.
- [ ] US-PAY-006 reviewed and approved.
- [ ] US-PAY-007 reviewed and approved.
- [ ] US-PAY-008 reviewed and approved.
- [ ] US-PAY-009 reviewed and approved.
- [ ] US-PAY-010 reviewed and approved.
- [ ] US-PAY-011 reviewed and approved.
- [ ] US-PAY-012 reviewed and approved.
- [ ] All 20 payment business rules mapped.
- [ ] Dependencies reviewed.
- [ ] Database design reviewed.
- [ ] API design reviewed.
- [ ] Testing requirements reviewed.
- [ ] Cross-Epic dependencies confirmed.
- [ ] Final approval completed.
- [ ] Document locked.

**Approval Rule:** This document must be reviewed against the approved SRS and related Epics before final approval. Any change to previously approved user-story scope must follow the project's formal change-control process.

---

**End of Document**

**Document ID:** EC-AGILE-EPIC-09  
**Project:** E-Commerce Backend API – Online Shopping Management System  
**Version:** 1.1