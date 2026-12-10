


EPIC-09: Payment Management
Document ID: EC-AGILE-EPIC-09
Version: 1.2
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: E-Commerce Backend API – Online Shopping Management System
Payment Provider: Razorpay
Payment Integration: Razorpay Standard Checkout
Payment Environment: Test Mode
Currency: INR
Payment Methods: Credit Card and Debit Card
Capture Mode: Automatic Capture

Architecture Allocation and Boundaries
Owning component: Payment Service.

Payment Service owns payment attempts, provider references, payment state, refunds and payment audit records. Integrate with Razorpay Standard Checkout in Test Mode only for the initial demo. Use dummy/test card details in the provider sandbox; never store real card numbers, CVV, PIN or OTP. Order state remains owned by Order Service.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
1.1 Business Objective
Process customer payments securely and reliably, integrate Razorpay as the payment provider, maintain accurate financial transaction records, handle payment failures and refunds, and ensure payment consistency between the application and the payment provider.

1.2 Primary Actors
Customer
System
Payment Provider (Razorpay)
Administrator
1.3 Epic Scope
Initiate payments for valid orders.
Integrate Razorpay Test Mode.
Support Credit Card and Debit Card payments.
Implement automatic payment capture.
Process verified successful payments.
Handle payment failures and retries.
Enforce a maximum of three payment attempts per order.
Enforce a 15-minute pending-payment window.
Retrieve payment status.
Store provider transaction references.
View customer payment history.
Initiate eligible full and conditional partial refunds.
Retrieve refund status.
Implement payment and refund idempotency.
Verify Razorpay webhook signatures.
Process duplicate and out-of-order webhook events safely.
Reconcile local payment records against Razorpay records.
Maintain payment audit trails.
Protect payment data through role-based and ownership-based authorization.
Handle provider unavailability and uncertain payment outcomes.
Notify customers about payment and refund events.
1.4 Common Business Rules
Only valid and eligible orders can be submitted for payment.
The backend is the single source of truth for the payable amount.
Payment amount and currency must match the internal order.
INR is the only supported currency in Version 1.
The frontend must never be trusted as the authority for payment success.
Razorpay Standard Checkout will handle sensitive card information.
Raw card numbers, CVV, card PINs, OTPs and banking credentials must never be stored in PostgreSQL.
Provider transaction references must be stored for reconciliation.
Every payment attempt must be traceable.
Payment and order statuses must be maintained separately.
Refund statuses must also be maintained independently.
Payment and refund operations must be idempotent.
Webhook signatures must be verified before processing events.
Duplicate webhook events must not cause duplicate financial operations.
Provider network failures must not automatically be treated as confirmed payment failures.
Refund amounts must not exceed the remaining refundable amount.
Full refunds are supported.
Partial refunds require a meaningful reason and authorized administrator approval.
Late successful payments after order expiry must be refunded automatically.
Additional successful captures for an already-paid order must be refunded automatically.
A maximum of three payment attempts is allowed per internal order.
The payment completion window is 15 minutes from internal order creation.
Uncertain payment states must be reconciled before unsafe retries or inventory release.
Customer-requested refunds require authorized administrator approval.
Automatic refunds for late and duplicate captures do not require manual approval.
The customer-facing refund estimate is two business days after successful refund initiation.
Razorpay Test Mode will be used for the initial local demonstration.
Payment-provider credentials must be stored securely.
Financial records must not be silently deleted or overwritten.
Payment reconciliation must identify mismatches between local and provider records.
Scheduled reconciliation must run every 15 minutes for unresolved payment records.
Payment operations must maintain an audit trail.
Customer payment access must be restricted to the customer's own records.
Authorized administrator permissions must control manual refund and reconciliation operations.
External provider calls must not occur while holding long-running database transactions.
2. Detailed User Stories
US-PAY-001: Initiate Payment for an Order
User Story:

As a customer, I want to initiate payment for my order so that I can complete checkout.

Business Purpose:

Customers must be able to initiate payment for a valid order using an enabled payment method. The backend must verify order ownership, order eligibility, payable amount, currency and payment-attempt eligibility before creating a traceable payment attempt and initiating a Razorpay Order.

Definition of Ready (DoR)
Order creation functionality must be available.
Order payment eligibility rules must be defined.
Supported payment methods must be identified.
Razorpay integration requirements must be documented.
Order amount and currency must be available from trusted backend records.
Payment and payment-attempt lifecycle statuses must be defined.
Maximum payment-attempt policy must be established.
Payment expiry policy must be established.
Idempotency requirements must be documented.
Payment failure and timeout behavior must be documented.
Automatic capture configuration must be confirmed for the Razorpay Test Mode account.
Definition of Done (DoD)
An eligible order can initiate payment.
Backend validates order ownership and payment eligibility.
Payment amount and currency are obtained from trusted order records.
A payment attempt is persisted before provider communication.
The Razorpay Order is created securely.
Provider references are stored where available.
Maximum three payment attempts per order are enforced.
The 15-minute payment window is enforced.
Duplicate initiation requests are handled safely.
Payment initiation does not automatically confirm an order.
Unit and integration tests pass.
Acceptance Criteria
Only an authenticated customer or approved system workflow can initiate payment.
The associated order must exist.
The customer must own the order unless an authorized administrative workflow is used.
The order must be eligible for payment.
The order must have a valid outstanding payable amount.
The backend must calculate or retrieve the authoritative payable amount.
The payment amount must match the order's outstanding amount.
The currency must match the order currency.
Only INR is supported in Version 1.
Only Credit Card and Debit Card payment methods are supported.
The backend must create an internal payment record and payment-attempt record.
The initial payment status must be INITIATED or another approved initial state.
The backend must create the corresponding Razorpay Order.
The system must store the Razorpay Order ID.
The application must use Automatic Capture configuration.
The system must allow a maximum of three payment attempts per internal order.
A fourth payment attempt must be rejected.
The payment completion window must be 15 minutes from internal order creation.
Payment initiation must be rejected if the order has expired.
The payment attempt must be associated with the correct internal order.
The system must not mark the order as paid merely because payment initiation succeeded.
Provider initiation responses must be validated before being stored as trusted payment information.
Repeated requests with the same idempotency key must not create duplicate payment operations.
Reusing the same idempotency key with different request data must be rejected.
Provider timeouts or uncertain responses must be handled without assuming payment failure or success.
If a provider request may have succeeded but the response is unavailable, the payment must be reconciled before another attempt is allowed.
Provider calls must not occur while holding long-running database transactions.
Required Field Names
Request fields:

order_id
payment_method
idempotency_key
Response fields:

payment_id
order_id
payment_reference
razorpay_order_id
payment_status
amount
currency
provider_name
payment_initiation_data
attempt_number
maximum_attempts
payment_expires_at
created_at
Database fields – payments:

id
order_id
customer_id
payment_reference
provider_name
razorpay_order_id
provider_payment_id
payment_method
amount
currency
payment_status
idempotency_key
created_at
updated_at
Database fields – payment_attempts:

id
payment_id
order_id
attempt_number
provider_payment_id
attempt_status
started_at
completed_at
Suggested API:

POST /api/v1/payments/initiate
Suggested service methods:

initiate_payment()
validate_order_payment_eligibility()
calculate_outstanding_amount()
create_payment_attempt()
validate_payment_attempt_limit()
validate_payment_expiry()
Dependencies:

EPIC-01: Authentication and Authorization
EPIC-05: Inventory Management
EPIC-08: Order Management
EPIC-13: Pricing, Tax and Shipping
EPIC-16: Application Architecture and Database Foundation
US-PAY-002: Integrate Payment Provider Sandbox
User Story:

As the system, I want to integrate a payment sandbox so that payment workflows can be tested.

Business Purpose:

The application must integrate Razorpay Test Mode to test payment initiation, successful payments, failures, automatic capture, webhooks and refunds without processing real customer payments.

Definition of Ready (DoR)
Razorpay provider selection must be completed.
Razorpay Test Mode account and credentials must be available.
Razorpay API documentation must be reviewed.
Standard Checkout requirements must be identified.
Automatic capture requirements must be documented.
Payment and refund operations must be identified.
Authentication and signature-verification requirements must be understood.
Provider timeout and error behavior must be documented.
Environment-specific configuration requirements must be established.
Definition of Done (DoD)
Application can communicate with Razorpay Test Mode.
Credentials are configured securely.
Payment initiation works in Test Mode.
Credit Card and Debit Card scenarios can be tested.
Automatic capture behavior is verified.
Provider responses are parsed and validated.
Webhook configuration is available.
Refund operations can be tested.
Network and provider errors are handled safely.
Automated integration tests or controlled sandbox tests are completed.
Acceptance Criteria
The system must connect to the configured Razorpay Test Mode environment.
Sandbox credentials must be stored outside source code.
The application must support separate Test Mode and production configuration.
Razorpay requests must follow the provider's documented API contract.
Razorpay Order creation must be performed by the backend.
The frontend must use Razorpay Standard Checkout.
Credit Card and Debit Card payment scenarios must be supported.
UPI, Net Banking, Wallets and EMI are excluded from Version 1.
Automatic Capture must be configured and verified in Test Mode.
Actual capture behavior must be checked against Razorpay account and API configuration.
Provider responses must be validated.
Provider errors must be mapped into controlled application errors.
Network timeouts must be handled safely.
The system must support testing successful payment scenarios.
The system must support testing failed payment scenarios.
Refund operations must be testable in Test Mode.
Sandbox payment operations must not be represented as real financial settlements.
Provider integration logs must not contain secrets or sensitive payment credentials.
Razorpay API keys and webhook secrets must never be committed to GitHub.
Production payment processing is excluded from the initial local demonstration.
Required Field Names
Configuration fields:

PAYMENT_PROVIDER
PAYMENT_PROVIDER_BASE_URL
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
RAZORPAY_WEBHOOK_SECRET
PAYMENT_TIMEOUT_SECONDS
PAYMENT_ENVIRONMENT
PAYMENT_CAPTURE_MODE
Internal provider request fields:

merchant_reference
amount
currency
customer_reference
receipt
Internal provider response fields:

razorpay_order_id
provider_payment_id
provider_status
provider_message
payment_url
created_at
Suggested architecture components:

PaymentProviderInterface
RazorpayPaymentProvider
PaymentProviderFactory
PaymentService
Suggested configuration:

Environment variables or a secure secret-management mechanism.
Dependencies:

US-PAY-001
US-PAY-003
US-PAY-004
US-PAY-008
US-PAY-011
EPIC-16
EPIC-18
US-PAY-003: Process Verified Successful Payments
User Story:

As the system, I want to process verified successful payments so that orders can be confirmed.

Business Purpose:

The system must update payment and order states only after trustworthy confirmation that Razorpay has successfully captured the payment.

Definition of Ready (DoR)
Payment initiation must be available.
Razorpay signature-verification requirements must be defined.
Provider transaction reference fields must be available.
Automatic capture behavior must be defined.
Order confirmation rules must be agreed.
Inventory reservation consumption behavior must be defined.
Duplicate event handling must be designed.
Payment state transitions must be documented.
Late successful payment behavior must be documented.
Duplicate successful capture handling must be documented.
Definition of Done (DoD)
Provider payment success is verified.
Payment status is updated safely to CAPTURED.
Payment amount and currency are validated.
The associated order is updated according to the approved confirmation policy.
Inventory reservation is processed through EPIC-05.
Duplicate success events do not cause repeated processing.
Additional captured payments are identified and refunded.
Late successful payments after order expiry are handled through the automatic refund process.
Payment and order updates are consistent.
Tests cover valid, invalid, duplicate and late success events.
Acceptance Criteria
Payment success must be confirmed through a trusted provider response or verified webhook.
Frontend redirects or browser parameters must not be sufficient proof of payment.
The Razorpay Payment ID must be validated.
The provider-reported amount must match the expected payment amount.
The provider-reported currency must match the expected order currency.
The payment must belong to the correct internal order and merchant account.
Only a valid successful capture can move the payment into CAPTURED.
The order must be updated according to the approved payment-confirmation rule.
The order must not be confirmed more than once.
Inventory reservation must be consumed or finalized through EPIC-05.
The system must record the verified provider result.
Duplicate success events must not confirm or process the same payment twice.
If local processing fails after provider capture, the event must be safely retryable or recoverable through reconciliation.
Payment confirmation must not depend solely on the customer returning to the application.
Payment and order statuses must remain independent.
Only one captured payment may be applied to an internal order.
Additional successful captures for the same order must not trigger another order confirmation or fulfilment.
Additional successful captures must be refunded automatically to the original payment method.
The application must record each additional capture and its refund separately.
If a payment is captured after the order has expired, the order must not be reactivated automatically.
A late captured payment must be fully refunded automatically.
Refund initiation must be idempotent.
Uncertain captures must be reconciled before applying payment or refund operations.
Every payment confirmation and additional-capture refund must be auditable.
Customer notification must be triggered for successful payment and applicable refund events.
Required Field Names
Internal event fields:

payment_id
order_id
provider_payment_id
razorpay_order_id
provider_status
amount
currency
provider_event_id
captured_at
Database fields – payments:

payment_status
provider_payment_id
razorpay_order_id
provider_transaction_id
paid_at
updated_at
Suggested service methods:

verify_payment_success()
process_successful_payment()
confirm_order_after_payment()
finalize_inventory_reservation()
detect_duplicate_capture()
initiate_duplicate_payment_refund()
handle_late_payment_capture()
Dependencies:

US-PAY-001
US-PAY-002
US-PAY-006
US-PAY-010
US-PAY-011
US-PAY-012
EPIC-05
EPIC-08
EPIC-14
EPIC-15
US-PAY-004: Handle Payment Failures
User Story:

As the system, I want to handle payment failures so that unsuccessful purchases are managed safely.

Business Purpose:

The system must manage unsuccessful payment attempts without incorrectly confirming orders, losing financial records or leaving inventory reservations in an inconsistent state.

Definition of Ready (DoR)
Payment statuses must be defined.
Provider failure responses must be understood.
Timeout and uncertain-result scenarios must be documented.
Maximum three-attempt policy must be established.
15-minute payment window must be established.
Inventory reservation expiry rules must be available.
Order pending and cancellation behavior must be defined.
Checkout cancellation behavior must be documented.
Provider unavailability behavior must be documented.
Definition of Done (DoD)
Failed payments are recorded.
Order payment state is updated appropriately.
Inventory reservation is retained or released according to policy.
Retry behavior is supported within the allowed limits.
Uncertain provider outcomes are not incorrectly marked as failed.
Duplicate failure events are handled safely.
Payment expiry is handled safely.
Provider unavailability is handled safely.
Customers receive appropriate payment feedback.
Tests cover provider failures, timeouts, checkout cancellation and retries.
Acceptance Criteria
Provider-confirmed payment failures must be recorded.
The payment status must be updated to the appropriate failure state.
A failed payment must not confirm the order.
The system must distinguish confirmed failure from uncertain provider outcomes.
A provider timeout must not automatically be interpreted as payment failure.
The order must remain PENDING_PAYMENT while its payment window is active and retries remain available.
The maximum number of payment attempts must be three per internal order.
The fourth payment attempt must be rejected.
The payment completion window must be 15 minutes from internal order creation.
After three unsuccessful attempts, no further payment initiation is allowed.
If the 15-minute payment window expires without a successful payment, the order becomes eligible for expiry/cancellation.
Before releasing inventory, the backend must reconcile any PENDING, AUTHORIZED or UNKNOWN payment.
Inventory reservation must be retained or released according to EPIC-05.
Closing Razorpay Checkout must not automatically mark payment as FAILED.
The backend must establish the actual provider payment status before marking an attempt CANCELLED.
A cancelled checkout may be retried if the order is still eligible.
If Razorpay is unavailable before an attempt is created, the request must not count as a failed payment attempt.
If a request may have reached Razorpay but the response times out, payment status must be treated as UNKNOWN.
The system must reconcile an UNKNOWN payment before allowing a potentially duplicate retry.
Repeated failure events must not create duplicate financial operations.
Failure reason and provider reference must be recorded where available.
Customers must receive an appropriate payment result without sensitive provider details.
Failed payment attempts must remain available for audit and reconciliation.
The expiry and cancellation process must be idempotent.
Required Field Names
Internal event fields:

payment_id
order_id
provider_payment_id
provider_status
failure_code
failure_message
provider_event_id
Database fields:

payment_status
failure_code
failure_message
failed_at
updated_at
Suggested payment statuses:

INITIATED
PENDING
AUTHORIZED
CAPTURED
FAILED
CANCELLED
EXPIRED
UNKNOWN
Suggested service methods:

process_payment_failure()
handle_payment_timeout()
validate_payment_retry_eligibility()
validate_payment_expiry()
release_or_retain_inventory_reservation()
reconcile_unknown_payment()
Dependencies:

US-PAY-001
US-PAY-003
US-PAY-010
US-PAY-011
US-PAY-012
EPIC-05
EPIC-08
EPIC-15
US-PAY-005: Retrieve Payment Status
User Story:

As a customer, I want to retrieve payment status so that I can understand the result of a transaction.

Business Purpose:

Customers must be able to see the status of their payment attempts without accessing sensitive provider or internal financial information.

Definition of Ready (DoR)
Payment records must be available.
Payment ownership rules must be defined.
Payment status values must be established.
Customer-facing status information must be agreed.
Sensitive information disclosure rules must be documented.
Payment and order status separation must be defined.
Definition of Done (DoD)
Customers can retrieve payment status for their own payments.
Payment ownership is enforced.
Only approved payment information is returned.
Payment status reflects verified backend records.
Payment-attempt details are available where appropriate.
Tests cover valid and unauthorized requests.
Acceptance Criteria
An authenticated customer can retrieve the status of their payment.
The requested payment must exist.
The payment must belong to the authenticated customer.
The response must include payment status.
The response must include payment amount and currency.
The response must include the related order reference.
The response may include a customer-safe transaction reference.
Raw provider credentials, card information and sensitive internal data must not be exposed.
Payment status must reflect the backend's verified record.
An unknown or unauthorized payment reference must not expose another customer's payment information.
Payment status and order status must be represented separately.
Payment attempt history must be available where appropriate.
The response must distinguish INITIATED, PENDING, AUTHORIZED, CAPTURED, FAILED, CANCELLED, EXPIRED and UNKNOWN.
A payment with UNKNOWN status must not be presented as successfully completed.
Refund status must not be represented as payment status.
Sensitive card details must not be returned.
Masked card network and last four digits may be returned only if provided by Razorpay and required.
Required Field Names
Path fields:

payment_id
Response fields:

payment_id
order_id
order_number
payment_status
amount
currency
payment_method
payment_reference
attempt_number
created_at
paid_at
Suggested API:

GET /api/v1/payments/{payment_id}/status
Suggested service methods:

get_payment_status()
validate_payment_ownership()
get_payment_attempt_history()
Dependencies:

US-PAY-001
US-PAY-003
US-PAY-004
US-PAY-006
EPIC-01
EPIC-08
US-PAY-006: Store Provider Transaction References
User Story:

As the system, I want to store provider transaction references so that payments can be reconciled.

Business Purpose:

The application must preserve identifiers returned by Razorpay so that transactions can be traced, refunds can be processed, duplicate captures can be identified and reconciliation can be performed.

Definition of Ready (DoR)
Razorpay reference fields must be identified.
Provider-specific uniqueness requirements must be documented.
Payment attempt relationships must be defined.
Provider event identifiers must be understood.
Refund reference requirements must be available.
Reconciliation requirements must be available.
Sensitive provider data retention rules must be defined.
Definition of Done (DoD)
Razorpay transaction references are persisted.
Appropriate uniqueness constraints are applied.
Provider references are associated with the correct payment attempt.
Duplicate reference handling is implemented.
Historical references remain available for audit.
Payment and refund references are searchable by authorized workflows.
Tests cover duplicate and missing provider references.
Acceptance Criteria
The system must store Razorpay Order IDs returned during provider order creation.
The system must store Razorpay Payment IDs returned during payment processing.
Razorpay transaction identifiers must be associated with the relevant internal payment and attempt.
Provider identifiers must be unique within the appropriate provider or merchant-account scope.
The database must enforce applicable uniqueness constraints.
The system must store provider event identifiers where available.
The system must store Razorpay Refund IDs where applicable.
Missing provider references must be handled according to the provider's documented lifecycle.
Duplicate provider references must not create duplicate payment records.
Provider references must remain available for refund and reconciliation operations.
The system must not store unnecessary sensitive payment credentials.
Authorized reconciliation workflows must be able to search provider references.
Payment and refund references must be maintained for audit history.
The application must preserve references for additional captured payments and their refunds.
Required Field Names
Database fields – payments:

id
order_id
customer_id
provider_name
razorpay_order_id
provider_payment_id
provider_transaction_id
merchant_reference
payment_reference
amount
currency
created_at
Database fields – payment_provider_events:

id
provider_name
provider_event_id
provider_transaction_id
event_type
received_at
Database fields – refunds:

id
payment_id
provider_refund_id
refund_amount
refund_status
Suggested constraints:

Unique Razorpay Order reference within the applicable account scope.
Unique provider payment reference within provider/account scope.
Unique provider event reference within provider scope.
Unique provider refund reference within provider/account scope, where applicable.
Suggested service methods:

store_provider_references()
validate_provider_reference_uniqueness()
store_provider_refund_reference()
Dependencies:

US-PAY-001
US-PAY-002
US-PAY-003
US-PAY-008
US-PAY-011
US-PAY-012
US-PAY-007: View Customer Payment History
User Story:

As a customer, I want to view payment history so that I can review transactions.

Business Purpose:

Customers must be able to retrieve their payment attempts and completed transactions, including relevant order references, payment statuses and refund information where appropriate.

Definition of Ready (DoR)
Payment records must be persisted.
Customer ownership rules must be defined.
Payment history response structure must be documented.
Pagination and filtering requirements must be established.
Sensitive financial information disclosure rules must be agreed.
Payment and refund status presentation must be defined.
Definition of Done (DoD)
Customers can retrieve their payment history.
Ownership is validated.
Payment attempts and relevant statuses are returned.
Pagination is supported.
Sensitive provider data is excluded.
Refund information is displayed only for related customer payments.
Tests cover empty, multiple and unauthorized histories.
Acceptance Criteria
Only authenticated customers can retrieve payment history.
The system must retrieve records using the authenticated customer's identity.
Only the customer's payment records must be returned.
Each record must include payment reference.
Each record must include related order reference.
Each record must include payment status.
Each record must include amount and currency.
The response must include payment creation and completion timestamps where available.
The history must support pagination.
The system may support filtering by payment status and date range.
Sensitive provider credentials and card information must not be returned.
Payment attempts must be traceable.
Refund information may be displayed for payments belonging to the authenticated customer.
Refund status must be displayed independently from payment status.
Customers must not access another customer's payment or refund records.
Sensitive card information must not be exposed in payment history.
Masked card details may be displayed only when returned by Razorpay and required.
Required Field Names
Query fields:

page
page_size
payment_status
start_date
end_date
Response fields:

payments
payment_id
payment_reference
order_id
order_number
payment_status
amount
currency
payment_method
created_at
paid_at
attempts
refunds
Suggested API:

GET /api/v1/payments
Suggested service methods:

get_customer_payment_history()
filter_payment_history()
paginate_payment_history()
get_customer_payment_refunds()
Dependencies:

US-PAY-001
US-PAY-005
US-PAY-009
EPIC-01
EPIC-08
US-PAY-008: Initiate Eligible Refunds
User Story:

As an authorized user, I want to initiate refunds so that eligible payment amounts can be returned.

Business Purpose:

Authorized administrators or approved automated workflows must be able to initiate refunds for eligible captured payments, including approved order cancellations, returns, late successful payments and duplicate successful captures.

The application must support full refunds and conditionally approved partial refunds.

Definition of Ready (DoR)
Payment transaction history must be available.
Refund eligibility rules must be documented.
Remaining refundable amount calculation must be defined.
Return approval dependency must be available.
Staff refund permissions must be defined.
Automatic refund scenarios must be documented.
Partial refund approval requirements must be documented.
Provider refund API requirements must be reviewed.
Refund idempotency and retry rules must be documented.
Refund status lifecycle must be defined.
Definition of Done (DoD)
Only authorized actors or approved automated workflows can initiate refunds.
Refund eligibility is validated.
Refund amount is validated against the remaining refundable amount.
Full refunds are supported.
Partial refunds require a meaningful reason and authorized administrator approval.
Automatic refunds are supported for late and duplicate successful captures.
Refund attempt is persisted.
Provider refund operation is processed safely.
Provider references and results are stored.
Duplicate refund requests are prevented.
Refund status is updated only after provider confirmation.
Unit and integration tests pass.
Acceptance Criteria
Only authorized administrators or approved system workflows can initiate a refund.
The associated payment must exist.
The original payment must have been successfully captured.
The payment must be eligible for refund.
Refund amount must be greater than zero.
Refund amount must not exceed the remaining refundable amount.
Remaining refundable amount must account for previous successful refunds.
The total of successful and processing refunds must be checked to prevent over-refunding.
Refund reason must be recorded.
The system must create a traceable refund record.
The provider refund request must use the correct original Razorpay Payment ID.
Provider calls must not occur while holding a long-running database transaction.
Repeated requests must not create duplicate refunds.
Provider refund results must be verified before marking the refund successful.
Failed refund attempts must remain traceable.
Refund operations must be retryable according to provider and application policies.
The system must retain complete financial history.
Inventory restoration must be handled separately through the approved return and inspection workflow.
Full refunds must be supported for eligible captured payments.
Partial refunds must not be allowed by default.
A partial refund must require a meaningful reason and relevant supporting details.
An authorized administrator must review and approve a customer-requested partial refund.
Partial refund records must include requested amount, approved amount, reason and approving administrator.
The combined value of all successful refunds must never exceed the original captured amount.
Customer-requested refunds must follow the approval workflow.
Automatic refunds for late successful payments after order expiry must not require manual approval.
Automatic refunds for additional successful captures must not require manual approval.
A late successful payment must be refunded in full.
An additional successful capture for an order already paid must be refunded in full.
Automatic refunds must also be idempotent and auditable.
The application must store the Razorpay Refund ID where available.
Refund status must remain PROCESSING until success is confirmed by Razorpay.
A refund request accepted by Razorpay must not automatically be treated as a successful refund.
The customer-facing refund estimate must be two business days after successful refund initiation.
The application must clearly communicate that the two-business-day timeline is an estimate and actual credit timing depends on the bank/card issuer.
Failed or uncertain refunds must be reconciled and flagged for administrator attention.
Customer notifications must be triggered for relevant refund status changes.
Required Field Names
Request fields:

payment_id
refund_amount
refund_reason
return_id (optional)
idempotency_key
refund_type
supporting_details (where applicable)
Response fields:

refund_id
payment_id
order_id
refund_amount
refund_status
provider_refund_id
refund_type
created_at
estimated_refund_completion_date
Database fields – refunds:

id
payment_id
order_id
return_id
refund_amount
refund_reason
refund_type
refund_status
provider_refund_id
idempotency_key
requested_by
approved_by
approval_status
created_by
created_at
updated_at
Suggested refund statuses:

PENDING
PROCESSING
SUCCEEDED
FAILED
UNKNOWN
CANCELLED
Suggested API:

POST /api/v1/admin/payments/{payment_id}/refunds
Suggested service methods:

validate_refund_eligibility()
calculate_remaining_refundable_amount()
validate_partial_refund_approval()
initiate_provider_refund()
process_refund_result()
handle_automatic_late_payment_refund()
handle_duplicate_capture_refund()
Dependencies:

US-PAY-006
US-PAY-010
US-PAY-011
US-PAY-012
EPIC-01
EPIC-08
EPIC-14
EPIC-15
US-PAY-009: View Refund Status
User Story:

As a customer, I want to view refund status so that I know when money is returned.

Business Purpose:

Customers must be able to track the progress of refunds associated with their payments and understand whether a refund is pending, processing, successful or failed.

Definition of Ready (DoR)
Refund records must be available.
Customer refund ownership rules must be defined.
Refund status lifecycle must be documented.
Provider refund reference fields must be available.
Customer-facing refund response structure must be agreed.
Refund notification requirements must be documented.
Two-business-day estimated timeline must be defined.
Definition of Done (DoD)
Customers can retrieve refund information for their own payments.
Refund ownership is enforced.
Refund statuses and relevant timestamps are returned.
Sensitive provider data is excluded.
The estimated refund timeline is communicated.
Tests cover multiple refund states and unauthorized access.
Acceptance Criteria
An authenticated customer can retrieve their refund status.
The refund must exist.
The refund must be associated with a payment belonging to the authenticated customer.
The response must include refund reference.
The response must include refund amount and currency.
The response must include refund status.
The response must include creation and completion timestamps where available.
The system must distinguish pending, processing, successful, failed and unknown refunds.
Provider-specific sensitive data must not be exposed.
The system must not display an unverified refund as completed.
Refund status must be independent of payment and order status.
The customer must see an estimated refund timeline of two business days after successful refund initiation.
The displayed timeline must be described as an estimate, not a guaranteed bank credit date.
The system must display a customer-friendly message when the refund remains in processing.
The customer must receive a notification when the refund succeeds or fails.
The system must not send duplicate refund notifications for duplicate provider events.
The customer must not access refund records belonging to another customer.
Sensitive payment information must not be returned.
Required Field Names
Path fields:

refund_id
Response fields:

refund_id
payment_id
order_id
refund_amount
currency
refund_status
created_at
completed_at
estimated_refund_completion_date
customer_message
Suggested API:

GET /api/v1/refunds/{refund_id}
Suggested service methods:

get_refund_status()
validate_refund_ownership()
get_refund_timeline()
Dependencies:

US-PAY-008
US-PAY-007
EPIC-01
EPIC-08
EPIC-15
US-PAY-010: Implement Payment Idempotency
User Story:

As the system, I want payment operations to be idempotent so that duplicate requests do not cause duplicate charges or refunds.

Business Purpose:

Customers may submit the same payment request more than once because of network problems, page refreshes, retries or delayed responses. The system must prevent duplicate financial operations.

Definition of Ready (DoR)
Payment operations requiring idempotency must be identified.
Idempotency-key generation and scope must be defined.
Key storage and uniqueness rules must be documented.
Razorpay provider idempotency capabilities must be reviewed.
Duplicate request response behavior must be established.
Concurrent request scenarios must be designed.
Webhook-event deduplication must be defined.
Refund idempotency requirements must be defined.
Definition of Done (DoD)
Idempotency keys are validated and persisted.
Duplicate requests return a safe existing result.
Concurrent duplicate requests do not create duplicate payment operations.
Refund initiation uses idempotency.
Provider idempotency support is used where available.
Key conflicts and payload mismatches are handled.
Webhook events are deduplicated.
Tests cover sequential and concurrent duplicate requests.
Acceptance Criteria
Payment initiation must support idempotency.
Refund initiation must support idempotency.
Each supported financial operation must have a stable idempotency key.
The same key and same request payload must not create a second financial operation.
Repeated requests must return the original operation result or an appropriate in-progress response.
Reusing the same key with a different payload must be rejected.
Idempotency keys must be scoped appropriately to the customer, operation or merchant context.
Concurrent duplicate requests must not create duplicate charges or refunds.
Provider idempotency mechanisms must be used where supported.
Local idempotency records and financial operations must be persisted consistently.
Idempotency records must be retained for an approved period.
Tests must simulate duplicate requests and concurrent processing.
Payment initiation must not exceed the maximum three attempts per order.
Duplicate initiation requests with the same idempotency key must not consume additional payment attempts.
Duplicate webhook events must not create duplicate payment or refund updates.
Out-of-order webhook events must not incorrectly revert a more advanced payment status.
Duplicate successful payment captures must be detected.
Only one successful capture may be applied to an internal order.
Additional successful captures must be refunded without duplicate refund operations.
Automatic late-payment refunds must be idempotent.
Reconciliation jobs must be idempotent.
Payment expiry operations must be idempotent.
Duplicate notification processing must not send repeated customer notifications for the same business event.
Required Field Names
Request fields:

idempotency_key
Internal fields:

operation_type
request_hash
operation_status
response_reference
Database fields – payment_idempotency_records:

id
idempotency_key
operation_type
customer_id
request_hash
operation_status
payment_id
refund_id
response_reference
created_at
expires_at
Suggested service methods:

validate_idempotency_key()
get_existing_idempotent_result()
process_idempotent_payment_operation()
process_idempotent_refund_operation()
deduplicate_provider_event()
Dependencies:

US-PAY-001
US-PAY-003
US-PAY-004
US-PAY-008
US-PAY-011
EPIC-16
EPIC-17
US-PAY-011: Verify Payment Webhook Signatures
User Story:

As the system, I want to verify webhook signatures so that false payment events are rejected.

Business Purpose:

Razorpay sends asynchronous events to notify the application about payment success, failure, refunds and other transaction changes. The system must verify the authenticity of these events before processing them.

Definition of Ready (DoR)
Razorpay webhook documentation must be reviewed.
Webhook signature algorithm must be identified.
Webhook secret configuration must be available.
Required request headers must be documented.
Raw request-body handling requirements must be understood.
Duplicate webhook event behavior must be defined.
Provider event types must be mapped to internal payment events.
Out-of-order event processing requirements must be documented.
Webhook retry and failure handling must be designed.
Definition of Done (DoD)
Webhook signatures are verified according to Razorpay documentation.
Invalid signatures are rejected.
Webhook events are validated before processing.
Duplicate events are handled idempotently.
Out-of-order events are handled safely.
Event processing failures can be retried safely.
Webhook records are auditable.
Payment and refund events are processed correctly.
Tests cover valid, invalid, duplicate and replayed webhook events.
Acceptance Criteria
The webhook endpoint must accept requests from Razorpay.
The system must verify the signature using the provider's documented method.
Signature verification must use the correct webhook secret and required request data.
Raw request-body bytes must be preserved where required by the provider's signing algorithm.
Invalid signatures must be rejected.
Missing required signature headers must be rejected.
The system must validate event structure and required fields after signature verification.
The provider event identifier must be checked for duplicate processing.
Duplicate events must not create duplicate payment or refund updates.
The system must validate that the event relates to a known payment or refund where required.
Events with mismatched amount, currency or transaction references must not be trusted.
Valid events must be processed using controlled internal services.
Webhook processing must be retryable if internal processing fails.
The system must log appropriate event metadata without exposing secrets.
Replay protection must follow the provider's documented event-identification and verification mechanisms where supported.
Webhook events must be processed idempotently.
Out-of-order events must not cause payment status regression.
A payment.authorized event must not be treated as proof of successful capture.
The application must use verified captured payment status before confirming an order.
A payment.captured event must be validated against the correct order, amount and currency.
Duplicate captured events must not confirm an order more than once.
Additional captured payments for the same order must trigger the approved duplicate-capture refund workflow.
Late captured payments after order expiry must trigger the approved automatic full-refund workflow.
Refund-related webhook events must update refund status only after validation.
A refund must not be marked SUCCEEDED merely because its request was accepted.
Webhook receipt and processing outcomes must be recorded for audit purposes.
Webhook secrets must be stored outside source code.
Webhook endpoint access must be controlled according to the provider's authentication and signature-verification requirements.
Required Field Names
Incoming webhook data:

provider_event_id
event_type
provider_payment_id
provider_transaction_id
provider_refund_id
event_timestamp
signature_header
Database fields – payment_provider_events:

id
provider_name
provider_event_id
event_type
event_status
signature_verified
received_at
processed_at
processing_error
Suggested API:

POST /api/v1/webhooks/payments/{provider_name}
Suggested service methods:

verify_webhook_signature()
validate_webhook_event()
check_duplicate_webhook_event()
process_verified_webhook_event()
handle_out_of_order_event()
process_captured_payment_event()
process_refund_webhook_event()
Dependencies:

US-PAY-002
US-PAY-003
US-PAY-004
US-PAY-006
US-PAY-008
US-PAY-010
EPIC-16
EPIC-15
US-PAY-012: Payment Reconciliation
User Story:

As an administrator, I want payment reconciliation so that local records can be compared with provider records.

Business Purpose:

The system must help administrators identify differences between the application's payment and refund records and Razorpay transaction records.

Examples include:

Razorpay reports successful payment while local status remains pending.
Local payment record exists but provider transaction reference is missing.
Provider and local amounts differ.
A refund is successful at Razorpay but still processing locally.
A payment event was missed because of a webhook or network failure.
A duplicate successful capture has occurred.
A late payment was captured after internal order expiry.
An automatic refund has not completed or has an uncertain status.
Definition of Ready (DoR)
Provider transaction references must be stored.
Payment history must be available.
Reconciliation data source must be identified.
Razorpay transaction lookup or report-export capabilities must be reviewed.
Comparison fields must be defined.
Mismatch categories and investigation workflow must be documented.
Administrator permissions must be available.
Reconciliation schedule must be established.
Automatic refund and duplicate-capture reconciliation rules must be documented.
Reconciliation idempotency requirements must be defined.
Definition of Done (DoD)
Authorized administrators can view reconciliation results.
Automated reconciliation runs every 15 minutes for unresolved payments.
Local and provider records can be compared.
Mismatches are identified.
Reconciliation results are persisted or traceable.
No financial record is automatically changed without a verified correction rule.
Duplicate captures and late payments are identified.
Unresolved refund transactions are identified.
Reconciliation reports can be filtered.
Tests cover matching and mismatching transactions.
Acceptance Criteria
Only authorized administrators can access reconciliation functionality and reports.
The system must retrieve or import provider transaction information through an approved Razorpay mechanism.
The system must compare provider records against local payment records.
The comparison must include provider reference, transaction status, amount and currency.
Refund records must be included where provider data supports refund reconciliation.
Matching transactions must be identifiable.
Mismatched transactions must be identifiable.
Missing local records and missing provider records must be reported.
The system must identify payment status mismatches.
The system must identify amount or currency mismatches.
Reconciliation results must include relevant transaction references.
Administrators must be able to investigate mismatches.
Automated corrections must only occur through explicitly approved and verified rules.
Reconciliation must not silently overwrite financial records.
Reconciliation execution time and result status must be recorded.
A scheduled reconciliation job must run every 15 minutes for unresolved PENDING, AUTHORIZED and UNKNOWN payments.
Reconciliation must also identify unresolved refunds.
Reconciliation must be triggered when payment verification or webhook processing identifies an uncertain transaction.
The system must identify payments captured by Razorpay but not updated locally.
The system must identify payments with unknown or conflicting status.
The system must identify duplicate successful captures associated with the same internal order.
Additional successful captures must be flagged for the automatic refund workflow.
Successful captures received after internal order expiry must be flagged for the late-payment refund workflow.
The system must identify refunds that remain unresolved.
The system must compare the original captured amount against total successful refunds.
The system must identify any refund total that exceeds the captured amount.
Reconciliation operations must be idempotent.
Repeated reconciliation runs must not create duplicate refunds or order confirmations.
Internal payment status must only be updated after verifying authoritative provider status.
Unresolved discrepancies must be flagged for administrator attention.
Reconciliation history must be retained for audit purposes.
Reconciliation execution failures must be logged and safely retried.
Required Field Names
Request/query fields:

provider_name
start_date
end_date
reconciliation_status
payment_status
page
page_size
Response fields:

reconciliation_id
provider_name
reconciliation_status
total_records
matched_records
mismatched_records
missing_local_records
missing_provider_records
duplicate_captures
unresolved_refunds
started_at
completed_at
Database fields – payment_reconciliations:

id
provider_name
reconciliation_status
start_date
end_date
total_records
matched_records
mismatched_records
started_at
completed_at
created_by
Database fields – payment_reconciliation_items:

id
reconciliation_id
payment_id
provider_transaction_id
local_status
provider_status
local_amount
provider_amount
local_currency
provider_currency
match_status
mismatch_reason
created_at
Suggested APIs:

POST /api/v1/admin/payments/reconciliation
GET /api/v1/admin/payments/reconciliation/{reconciliation_id}
GET /api/v1/admin/payments/reconciliation/{reconciliation_id}/items
Suggested service methods:

run_payment_reconciliation()
retrieve_provider_transactions()
compare_payment_records()
identify_payment_mismatches()
identify_duplicate_captures()
reconcile_unknown_payments()
reconcile_refund_records()
Dependencies:

US-PAY-003
US-PAY-004
US-PAY-006
US-PAY-007
US-PAY-008
US-PAY-009
US-PAY-011
EPIC-12
EPIC-15
EPIC-17
3. Payment Lifecycle
Payment lifecycle must be separate from order fulfillment status.

3.1 Payment Statuses
Status	Meaning
INITIATED	Payment attempt created
PENDING	Awaiting provider result
AUTHORIZED	Payment authorized; capture confirmation pending
CAPTURED	Provider-confirmed successful capture
FAILED	Provider-confirmed payment failure
CANCELLED	Payment attempt cancelled
EXPIRED	Payment attempt expired
UNKNOWN	Outcome cannot currently be confirmed
Important rules:

AUTHORIZED does not mean that payment has been captured.
Only verified CAPTURED status can trigger normal order confirmation.
UNKNOWN must be reconciled before unsafe retries or inventory release.
A payment attempt can fail while the internal order remains pending.
Payment statuses must not be used as substitutes for order statuses.
Status transitions must be validated to prevent regression caused by delayed or out-of-order events.
3.2 Refund Statuses
Status	Meaning
PENDING	Refund request recorded
PROCESSING	Refund initiated with provider
SUCCEEDED	Provider-confirmed refund
FAILED	Provider-confirmed refund failure
UNKNOWN	Refund result cannot currently be established
CANCELLED	Refund cancelled where supported
A refund request is not the same as a successful refund. The application must wait for verified provider confirmation.

3.3 Order Status Relationship
Payment and order lifecycles must remain independent.

Example:

Payment FAILED → Order may remain PENDING_PAYMENT.
Payment CAPTURED and verified → Order may become CONFIRMED.
Payment UNKNOWN → Order confirmation must wait for reconciliation.
Order expired → Late successful capture must trigger the refund process.
Refund SUCCEEDED → Does not automatically mean the order status must be changed to REFUNDED without following the order lifecycle rules.
Final order-status transitions must remain aligned with EPIC-08.

4. Proposed Payment and Refund Workflows
4.1 Payment Processing Workflow
Customer submits payment initiation.
Backend validates order ownership and payment eligibility.
Backend validates stock reservation and outstanding amount.
Backend calculates the final payable amount, including applicable discounts, GST and shipping.
Backend validates the 15-minute payment window and three-attempt limit.
Backend creates an internal payment record and attempt.
Backend commits its database transaction.
Backend creates the Razorpay Order.
Backend stores the Razorpay Order ID.
Frontend launches Razorpay Standard Checkout.
Customer completes or closes checkout.
Backend verifies the payment response and signature as applicable.
Backend retrieves or verifies authoritative payment status.
Backend validates amount, currency, order reference and provider payment reference.
Backend processes the result idempotently.
If captured and valid, the backend applies payment to the order.
Order confirmation and inventory finalization are coordinated with EPIC-05 and EPIC-08.
Webhook events are verified and processed independently.
Uncertain transactions are reconciled.
Customer notification is triggered.
4.2 Payment Failure and Retry Workflow
Record the failed or cancelled payment attempt.
Keep the order pending while its 15-minute payment window is active.
Allow another attempt if fewer than three attempts have been made.
Do not count an initiation request as a failed payment attempt if no provider payment attempt was created.
If the provider request times out after it may have reached Razorpay, mark the payment UNKNOWN.
Reconcile before permitting an unsafe retry.
After three unsuccessful attempts, reject further attempts.
At 15-minute expiry, reconcile uncertain payments before cancelling the order or releasing reserved inventory.
4.3 Refund Processing Workflow
Identify the refund reason and refund source.
Validate original payment capture.
Validate refund eligibility.
Calculate remaining refundable amount.
Determine whether the refund is full or partial.
Require meaningful reason and administrator approval for partial refunds.
Create an internal refund record.
Generate or validate an idempotency key.
Initiate the refund through Razorpay.
Store the Razorpay Refund ID.
Set status to PROCESSING.
Verify final status through webhooks or provider status checks.
Mark SUCCEEDED only after provider confirmation.
Notify the customer.
Reconcile unresolved refund transactions.
5. Proposed Database Design
Final schema, relationships, constraints, indexes and migrations must be confirmed during database design.

5.1 payments
Field	Suggested Type	Purpose
id	UUID	Primary key
order_id	UUID	Related order
customer_id	UUID	Customer
payment_reference	VARCHAR	Internal reference
provider_name	VARCHAR	Payment provider
razorpay_order_id	VARCHAR	Razorpay Order ID
provider_payment_id	VARCHAR	Razorpay Payment ID
provider_transaction_id	VARCHAR	Provider transaction reference
payment_method	VARCHAR	Payment method
amount	NUMERIC(12,2)	Payment amount
currency	VARCHAR(3)	Currency
payment_status	VARCHAR	Payment status
idempotency_key	VARCHAR	Request deduplication
failure_code	VARCHAR	Failure code
failure_message	TEXT	Safe failure details
paid_at	TIMESTAMPTZ	Capture timestamp
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update
5.2 payment_attempts
Field	Suggested Type	Purpose
id	UUID	Primary key
payment_id	UUID	Parent payment
order_id	UUID	Related order
attempt_number	INTEGER	Attempt sequence
provider_payment_id	VARCHAR	Provider attempt reference
attempt_status	VARCHAR	Attempt status
failure_code	VARCHAR	Failure code
started_at	TIMESTAMPTZ	Start timestamp
completed_at	TIMESTAMPTZ	Completion timestamp
5.3 refunds
Field	Suggested Type	Purpose
id	UUID	Primary key
payment_id	UUID	Original payment
order_id	UUID	Related order
return_id	UUID	Related return, if applicable
refund_amount	NUMERIC(12,2)	Refund amount
refund_reason	TEXT	Reason
refund_type	VARCHAR	Full or partial
refund_status	VARCHAR	Refund lifecycle
provider_refund_id	VARCHAR	Provider refund reference
idempotency_key	VARCHAR	Duplicate prevention
requested_by	UUID	Requesting actor
approved_by	UUID	Approving administrator
approval_status	VARCHAR	Approval result
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
5.4 payment_provider_events
Field	Suggested Type	Purpose
id	UUID	Primary key
provider_name	VARCHAR	Provider
provider_event_id	VARCHAR	Provider event reference
event_type	VARCHAR	Event type
event_status	VARCHAR	Processing state
signature_verified	BOOLEAN	Signature verification
received_at	TIMESTAMPTZ	Receipt timestamp
processed_at	TIMESTAMPTZ	Processing timestamp
processing_error	TEXT	Safe error information
5.5 payment_idempotency_records
Field	Suggested Type	Purpose
id	UUID	Primary key
idempotency_key	VARCHAR	Request key
operation_type	VARCHAR	Payment or refund
customer_id	UUID	Requesting customer
request_hash	VARCHAR	Payload fingerprint
operation_status	VARCHAR	Processing state
payment_id	UUID	Associated payment
refund_id	UUID	Associated refund
response_reference	VARCHAR	Operation reference
created_at	TIMESTAMPTZ	Creation timestamp
expires_at	TIMESTAMPTZ	Retention boundary
5.6 payment_reconciliations
Field	Suggested Type	Purpose
id	UUID	Primary key
provider_name	VARCHAR	Provider
reconciliation_status	VARCHAR	Run status
start_date	DATE	Period start
end_date	DATE	Period end
total_records	INTEGER	Total compared
matched_records	INTEGER	Matched records
mismatched_records	INTEGER	Mismatched records
started_at	TIMESTAMPTZ	Run start
completed_at	TIMESTAMPTZ	Run completion
created_by	UUID	Administrator or system
5.7 payment_reconciliation_items
Field	Suggested Type	Purpose
id	UUID	Primary key
reconciliation_id	UUID	Parent run
payment_id	UUID	Local payment
provider_transaction_id	VARCHAR	Provider transaction
local_status	VARCHAR	Local status
provider_status	VARCHAR	Provider status
local_amount	NUMERIC(12,2)	Local amount
provider_amount	NUMERIC(12,2)	Provider amount
local_currency	VARCHAR(3)	Local currency
provider_currency	VARCHAR(3)	Provider currency
match_status	VARCHAR	Comparison result
mismatch_reason	TEXT	Difference explanation
created_at	TIMESTAMPTZ	Creation timestamp
5.8 payment_audit_logs
Field	Suggested Type	Purpose
id	UUID	Primary key
payment_id	UUID	Related payment, nullable where appropriate
refund_id	UUID	Related refund, nullable where appropriate
actor_type	VARCHAR	Customer, administrator or system
actor_id	UUID	Actor reference
action	VARCHAR	Payment/refund action
previous_status	VARCHAR	Previous status
new_status	VARCHAR	New status
reference_id	VARCHAR	Provider/internal reference
metadata	JSONB	Safe additional information
created_at	TIMESTAMPTZ	Event timestamp
Audit records must not contain card credentials, CVV, OTPs, API secrets or unnecessary sensitive information.

6. Suggested API Summary
Method	Endpoint	Purpose
POST	/api/v1/payments/initiate	Initiate payment
GET	/api/v1/payments/{payment_id}/status	Retrieve payment status
GET	/api/v1/payments	Customer payment history
POST	/api/v1/admin/payments/{payment_id}/refunds	Initiate authorized refund
GET	/api/v1/refunds/{refund_id}	Retrieve refund status
POST	/api/v1/webhooks/payments/{provider_name}	Receive provider webhook
POST	/api/v1/admin/payments/reconciliation	Run reconciliation
GET	/api/v1/admin/payments/reconciliation/{reconciliation_id}	View reconciliation result
GET	/api/v1/admin/payments/reconciliation/{reconciliation_id}/items	View mismatch details
Final endpoint names must be reviewed against the existing API design and approved user stories.

7. Payment Security and Authorization
Never store raw card numbers, CVV, card PINs or OTPs.
Razorpay Checkout handles sensitive card information.
Verify payment signatures on the backend.
Verify Razorpay webhook signatures.
Store API credentials and webhook secrets outside source code.
Never commit payment credentials to GitHub.
Protect payment and refund endpoints using authentication and authorization.
Validate order ownership before returning payment details.
Validate payment amount and currency.
Implement idempotency for payment and refund operations.
Prevent duplicate webhook processing.
Avoid logging secrets and sensitive payment information.
Maintain payment audit logs.
Customers can view only their own payment history.
Customers can view only refunds associated with their own payments.
Customers cannot access administrative refund APIs.
Authorized administrators can view payment records according to their assigned permissions.
Only authorized administrators can approve customer-requested refunds.
System-level payment processing and webhook operations must use controlled backend permissions.
Unauthorized access attempts must be rejected and logged.
Mask sensitive payment information in API responses wherever appropriate.
Store masked card network and last four digits only if returned by Razorpay and required.
8. Payment Notifications
The payment module must coordinate with EPIC-15: Notification Management.

Required notifications:

Successful payment.
Failed payment.
Successful refund.
Failed refund.
Relevant refund-processing updates.
Duplicate charge and refund information where applicable.
Requirements:

Display immediate payment results in the application.
Use customer-friendly messages.
Do not expose provider secrets or internal errors.
Prevent duplicate notifications caused by duplicate webhook events.
Use an email testing service during the initial local demonstration.
Do not send real customer emails during local testing unless explicitly configured and approved.
9. Cross-Story Dependencies
User Story	Dependencies	Reason
US-PAY-001	EPIC-01, EPIC-05, EPIC-08, EPIC-13, EPIC-16	Authenticated order payment, amount and inventory eligibility
US-PAY-002	US-PAY-001, EPIC-16, EPIC-18	Razorpay integration and environment configuration
US-PAY-003	US-PAY-001, US-PAY-002, US-PAY-006, US-PAY-010, US-PAY-011	Verified capture and order confirmation
US-PAY-004	US-PAY-001, US-PAY-003, US-PAY-010, US-PAY-011, EPIC-05, EPIC-08	Failure, retry, expiry and inventory handling
US-PAY-005	US-PAY-001, US-PAY-003, US-PAY-006, EPIC-01	Customer payment status
US-PAY-006	US-PAY-001, US-PAY-002, US-PAY-003, US-PAY-011	Provider reference storage
US-PAY-007	US-PAY-001, US-PAY-005, US-PAY-009, EPIC-01	Customer payment history
US-PAY-008	US-PAY-006, US-PAY-010, US-PAY-011, EPIC-08, EPIC-14	Refund eligibility and provider operation
US-PAY-009	US-PAY-008, US-PAY-007, EPIC-01, EPIC-15	Customer refund status and notifications
US-PAY-010	US-PAY-001, US-PAY-003, US-PAY-008, US-PAY-011, EPIC-16, EPIC-17	Duplicate financial operation protection
US-PAY-011	US-PAY-002, US-PAY-003, US-PAY-004, US-PAY-006, US-PAY-008, US-PAY-010, EPIC-16	Authentic webhook processing
US-PAY-012	US-PAY-003, US-PAY-004, US-PAY-006, US-PAY-007, US-PAY-008, US-PAY-009, US-PAY-011, EPIC-12, EPIC-17	Financial record comparison
10. Common Definition of Ready
Before implementation:

User-story intent is clear.
Acceptance criteria are reviewed.
Payment and refund state transitions are defined.
Razorpay integration contract is understood.
Required request, response and database fields are documented.
Amount and currency validation rules are agreed.
Maximum three-attempt policy is specified.
Fifteen-minute payment expiry policy is specified.
Automatic capture configuration is understood.
Idempotency and duplicate-event behavior are specified.
Refund approval and partial-refund policies are specified.
Security and secret-management requirements are defined.
Order and inventory dependencies are identified.
Failure, retry and timeout scenarios are documented.
Webhook and reconciliation requirements are identified.
Payment notification requirements are identified.
Test cases are prepared.
11. Common Definition of Done
A story is complete only when:

Implementation follows the approved microservices architecture and service ownership boundaries.
Payment business logic is implemented in the service layer.
Pydantic schemas validate API input and output.
SQLAlchemy transactions are implemented correctly.
PostgreSQL constraints and Alembic migrations are included where required.
Provider communication uses a dedicated integration layer.
Secrets are not committed to Git.
Sensitive payment data is not stored unnecessarily.
Payment and refund operations are idempotent where required.
Webhook verification is implemented where applicable.
Payment and order statuses remain independent.
Payment expiry and retry limits are enforced.
Refund approval rules are enforced.
Payment audit logs are maintained.
Unit and integration tests pass.
Failure, timeout and duplicate-event scenarios are tested.
Reconciliation scenarios are tested.
API documentation is updated.
No unresolved critical defects remain.
Code review is completed.
Git changes are committed and pushed.
Acceptance criteria are verified.
12. Payment Business Rule Traceability Matrix
Business Rule ID	Business Rule	Related User Stories
PBR-01	Razorpay provider selection	US-PAY-001, US-PAY-002
PBR-02	Maximum 3 payment attempts	US-PAY-001, US-PAY-004, US-PAY-010
PBR-03	15-minute payment expiry	US-PAY-001, US-PAY-004
PBR-04	Late payment success and automatic refund	US-PAY-003, US-PAY-008, US-PAY-011, US-PAY-012
PBR-05	Duplicate successful payment and automatic refund	US-PAY-003, US-PAY-008, US-PAY-010, US-PAY-012
PBR-06	Refund approval policy	US-PAY-008
PBR-07	Conditional partial refunds	US-PAY-008
PBR-08	Two-business-day refund estimate	US-PAY-008, US-PAY-009
PBR-09	Credit Card and Debit Card only	US-PAY-001, US-PAY-002
PBR-10	Backend payment amount validation	US-PAY-001, US-PAY-002, US-PAY-003
PBR-11	Webhook signature verification and processing	US-PAY-011
PBR-12	Checkout cancellation handling	US-PAY-004
PBR-13	Separate payment and order statuses	US-PAY-003, US-PAY-004, US-PAY-005
PBR-14	Payment data storage and security	US-PAY-002, US-PAY-005, US-PAY-006, US-PAY-007
PBR-15	Automated reconciliation every 15 minutes	US-PAY-012
PBR-16	Payment and refund notifications	US-PAY-003, US-PAY-004, US-PAY-008, US-PAY-009
PBR-17	Razorpay service unavailability	US-PAY-001, US-PAY-002, US-PAY-004
PBR-18	Payment audit trail	US-PAY-003, US-PAY-006, US-PAY-008, US-PAY-011, US-PAY-012
PBR-19	Payment and refund idempotency	US-PAY-001, US-PAY-003, US-PAY-008, US-PAY-010, US-PAY-011
PBR-20	Payment data access authorization	US-PAY-005, US-PAY-007, US-PAY-008, US-PAY-009, US-PAY-012
13. Version 1 Payment Scope
13.1 Included Features
Feature	Version 1
Razorpay Integration	Included
Razorpay Test Mode	Included
Standard Checkout	Included
Credit Card	Included
Debit Card	Included
Automatic Capture	Included
Payment Verification	Included
Maximum 3 Payment Attempts	Included
15-Minute Payment Window	Included
Full Refund	Included
Conditional Partial Refund	Included
Refund Approval Workflow	Included
Payment Webhooks	Included
Webhook Signature Verification	Included
Duplicate Event Protection	Included
Automated Reconciliation	Included
Payment Audit Trail	Included
Idempotency	Included
Payment Notifications	Included
Role-Based Payment Access	Included
Local Payment Demonstration	Included
13.2 Excluded Features
Feature	Version 1
UPI Payments	Excluded
Net Banking	Excluded
Wallet Payments	Excluded
EMI Payments	Excluded
Multiple Payment Providers	Excluded
Live Payment Processing	Excluded
Production Payment Credentials	Excluded
Production Deployment	Excluded
These features can be evaluated for future releases after lead approval.

14. Testing Requirements
14.1 Functional Testing
Successful Credit Card payment.
Successful Debit Card payment.
Failed payment.
Cancelled checkout.
Payment retry.
Three unsuccessful attempts.
Fourth attempt rejection.
Payment-window expiry.
Successful payment after expiry.
Duplicate successful payment.
Full refund.
Approved partial refund.
Rejected partial refund.
Refund failure.
Payment amount mismatch.
Currency mismatch.
Two-business-day estimate display.
14.2 Integration Testing
Razorpay Order creation.
Payment signature verification.
Payment status retrieval.
Automatic capture behavior.
Webhook signature verification.
Duplicate webhook delivery.
Out-of-order webhook events.
Payment reconciliation.
Refund initiation and status tracking.
Late successful payment refund.
Duplicate capture refund.
14.3 Security Testing
Invalid payment signature.
Invalid webhook signature.
Unauthorized payment access.
Unauthorized refund access.
Customer accessing another customer's payment.
Duplicate payment initiation.
Duplicate refund initiation.
Invalid idempotency-key reuse.
Sensitive information exposure.
Unauthorized partial-refund approval.
Unauthorized reconciliation access.
14.4 Reliability Testing
Razorpay timeout.
Razorpay temporary unavailability.
Webhook processing failure.
Duplicate provider events.
Payment status UNKNOWN.
Reconciliation after missed webhook.
Concurrent payment initiation requests.
Concurrent refund initiation requests.
Payment expiry and reconciliation race conditions.
15. Review and Approval Status
EPIC-09: Payment Management

Total user stories: 12
Existing user story IDs retained: 12
Updated user stories: 12
Payment business rules incorporated: 20
Payment traceability matrix: Added
Payment workflows: Updated
Payment statuses: Updated
Refund statuses: Updated
Database design considerations: Updated
API design considerations: Updated
Testing requirements: Updated
Implementation status: Not started
Baseline and Change Control
The 12 payment user stories and their acceptance criteria are part of the approved, locked baseline. The payment integration remains Razorpay Standard Checkout in Test Mode for the initial local demo. Any change to story scope or acceptance criteria requires explicit change control. Provider account configuration and any remaining operational policy values must be confirmed before the affected integration is enabled.

End of Document

Document ID: EC-AGILE-EPIC-09
Project: E-Commerce Backend API – Online Shopping Management System
Version: 1.2




