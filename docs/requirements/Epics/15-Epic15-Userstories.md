# EPIC-15: Notification Management

**Document ID:** EC-NOTIF-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Keep customers and operational staff informed about important events.

**Primary Actors:** Customer, System, Staff.

**Epic Description:**

The Notification Management module sends relevant notifications to customers and operational staff when important business events occur.

Notifications include registration confirmation, password recovery instructions, order confirmation, payment status updates, shipping updates, cancellation notifications and refund notifications.

The system must generate notifications from verified business events, process them asynchronously, record delivery attempts and support controlled retries when delivery fails.

## 2. Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-NOTIF-001 | Notifications must be generated from relevant business events. |
| BR-NOTIF-002 | Notifications must use authoritative backend event data. |
| BR-NOTIF-003 | Password recovery notifications must use secure, time-limited recovery links or tokens. |
| BR-NOTIF-004 | Passwords, access tokens and sensitive credentials must never be included in notifications. |
| BR-NOTIF-005 | Order confirmation notifications must be triggered only for the approved order state. |
| BR-NOTIF-006 | Payment notifications must be triggered from verified payment state changes. |
| BR-NOTIF-007 | Unverified frontend payment responses must not trigger successful-payment notifications. |
| BR-NOTIF-008 | Shipping notifications must be generated from valid shipment or tracking events. |
| BR-NOTIF-009 | Cancellation and refund notifications must reflect actual backend state changes. |
| BR-NOTIF-010 | Notification delivery must not fail the underlying business transaction. |
| BR-NOTIF-011 | Notification processing must support retries for eligible transient failures. |
| BR-NOTIF-012 | Duplicate event processing must not create unintended duplicate notifications. |
| BR-NOTIF-013 | Notification delivery attempts must be recorded. |
| BR-NOTIF-014 | Permanent delivery failures must be identifiable. |
| BR-NOTIF-015 | Notification records must follow access-control and privacy requirements. |
| BR-NOTIF-016 | Authorized staff can inspect notification failures. |
| BR-NOTIF-017 | Notification templates must use validated event data. |
| BR-NOTIF-018 | Notification status must distinguish queued, processing, sent and failed states. |

## 3. Detailed User Stories

### US-NOTIF-001: Registration Confirmation

**User Story:**

As a customer, I want registration confirmation so that I know my account was created.

**Definition of Ready (DoR):**
- Customer registration workflow is available.
- Registration event and its triggering condition are defined.
- Customer email address is available.
- Notification channel is selected.
- Registration confirmation template is approved.
- Duplicate event handling is documented.

**Definition of Done (DoD):**
- Registration event generates a notification.
- Notification is queued for asynchronous processing.
- Customer receives the configured registration notification when delivery succeeds.
- Notification attempts and outcomes are recorded.
- Duplicate event processing is handled safely.
- Tests cover successful registration and delivery failures.

**Acceptance Criteria:**
1. Successful customer registration generates the configured notification event.
2. Notification is addressed to the registered customer's verified or eligible contact address according to the approved registration policy.
3. Notification uses the approved registration template.
4. Notification includes appropriate account confirmation information.
5. Notification must not expose passwords or sensitive credentials.
6. Notification generation must not fail registration if the email provider is unavailable.
7. Delivery status must be recorded.
8. Duplicate registration events must not generate unintended duplicate notifications.
9. Invalid contact addresses must be handled safely.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer identifier |
| event_type | Enum | CUSTOMER_REGISTERED |
| recipient | String | Customer email address |
| channel | Enum | EMAIL |
| template_code | String | Registration template |
| subject | String | Notification subject |
| notification_status | Enum | QUEUED, PROCESSING, SENT, FAILED |
| event_reference_id | UUID | Registration event reference |
| created_at | DateTime | Notification creation timestamp |
| sent_at | DateTime | Successful delivery timestamp |

**Suggested API / Event:**
- Internal event: `customer.registered`
- Registration API: `POST /api/v1/auth/register`

**Dependencies:** EPIC-01, EPIC-02.

---

### US-NOTIF-002: Password Recovery Instructions

**User Story:**

As a customer, I want password recovery instructions so that I can reset my password.

**Definition of Ready (DoR):**
- Password recovery workflow is defined.
- Secure token generation is available.
- Token expiration and single-use rules are documented.
- Password recovery template is approved.
- Customer identity and recovery destination validation are established.

**Definition of Done (DoD):**
- Password recovery requests generate secure notifications.
- Recovery links or instructions use time-limited tokens.
- Sensitive credentials are not exposed.
- Notification processing is asynchronous.
- Recovery events and delivery outcomes are recorded.
- Tests cover valid, expired and reused recovery tokens.

**Acceptance Criteria:**
1. Customer can request password recovery.
2. System generates a secure recovery notification according to the recovery workflow.
3. Recovery link or token must be time-limited.
4. Recovery token must be single-use.
5. Recovery token must be invalidated after successful password reset.
6. Notification must not contain the customer's current or new password.
7. Response behavior must not reveal whether an email address has an account.
8. Recovery notification generation must not fail the request because of a temporary email-provider outage.
9. Notification attempts must be recorded.
10. Repeated recovery requests must follow the configured rate-limit policy.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer reference, when known |
| recipient | String | Recovery email address |
| event_type | Enum | PASSWORD_RECOVERY_REQUESTED |
| channel | Enum | EMAIL |
| template_code | String | Password recovery template |
| recovery_token_reference | UUID | Reference to secure recovery token record |
| token_expires_at | DateTime | Token expiry |
| notification_status | Enum | Delivery status |
| created_at | DateTime | Notification creation timestamp |
| sent_at | DateTime | Delivery timestamp |

**Suggested API / Event:**
- `POST /api/v1/auth/forgot-password`
- Internal event: `password.recovery.requested`

**Dependencies:** EPIC-01.

---

### US-NOTIF-003: Order Confirmation

**User Story:**

As a customer, I want order confirmation so that I know my order was accepted.

**Definition of Ready (DoR):**
- Order lifecycle states are defined.
- Order confirmation trigger is approved.
- Order details and customer contact information are available.
- Order confirmation template is approved.
- Duplicate order-event handling is documented.

**Definition of Done (DoD):**
- Appropriate order state change generates a notification event.
- Notification contains accurate order details.
- Notification is processed asynchronously.
- Delivery attempts are recorded.
- Duplicate events do not generate unintended duplicate confirmations.
- Tests cover relevant order state transitions.

**Acceptance Criteria:**
1. Order confirmation notification is generated only for the approved order state.
2. Notification references the correct order.
3. Notification includes order number.
4. Notification includes relevant order summary and total amount.
5. Notification uses historical order pricing rather than current catalog prices.
6. Notification must not be sent for an order that has not reached the approved confirmation state.
7. Notification generation must not block order processing.
8. Notification status and delivery attempts must be recorded.
9. Duplicate order events must not create duplicate confirmations.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer identifier |
| order_id | UUID | Order identifier |
| order_number | String | Human-readable order number |
| order_status | Enum | Triggering order status |
| order_total | Decimal | Historical order amount |
| currency | String | Order currency |
| recipient | String | Customer email address |
| event_type | Enum | ORDER_CONFIRMED |
| template_code | String | Order confirmation template |
| notification_status | Enum | Delivery status |
| created_at | DateTime | Notification creation timestamp |

**Suggested Internal Event:**
- `order.confirmed`

**Suggested APIs:**
- `GET /api/v1/orders/{order_id}`
- Internal event generated by EPIC-08 order service.

**Dependencies:** EPIC-01, EPIC-08, EPIC-13.

---

### US-NOTIF-004: Payment Status Notifications

**User Story:**

As a customer, I want payment status notifications so that I know the result of my transaction.

**Definition of Ready (DoR):**
- Payment statuses are defined.
- Verified payment event sources are identified.
- Payment success and failure notification templates are approved.
- Payment attempt references are available.
- Duplicate payment event handling is documented.

**Definition of Done (DoD):**
- Verified payment state changes generate appropriate notification events.
- Payment status notifications contain accurate transaction information.
- Unverified frontend responses cannot trigger payment-success notifications.
- Delivery attempts are recorded.
- Tests cover success, failure, unknown and duplicate events.

**Acceptance Criteria:**
1. Verified successful payment can generate a payment-success notification.
2. Verified failed payment can generate a payment-failure notification according to policy.
3. Unknown or pending payment status must not be represented as successful.
4. Notification must reference the correct order and payment.
5. Payment amount and currency must match authoritative payment records.
6. Provider-sensitive information must not be exposed.
7. Notification generation must not block payment processing.
8. Duplicate provider events must not create duplicate notifications.
9. Delivery status must be recorded.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer identifier |
| order_id | UUID | Order identifier |
| payment_id | UUID | Payment identifier |
| payment_status | Enum | Verified payment state |
| payment_amount | Decimal | Payment amount |
| currency | String | Currency |
| provider_transaction_id | String | Safe transaction reference, if needed |
| event_type | Enum | PAYMENT_SUCCEEDED or PAYMENT_FAILED |
| recipient | String | Customer email address |
| template_code | String | Payment notification template |
| notification_status | Enum | Delivery status |
| created_at | DateTime | Notification creation timestamp |

**Suggested Internal Events:**
- `payment.succeeded`
- `payment.failed`

**Dependencies:** EPIC-08, EPIC-09.

---

### US-NOTIF-005: Shipping Updates

**User Story:**

As a customer, I want shipping updates so that I can track delivery progress.

**Definition of Ready (DoR):**
- Shipment and tracking events are defined.
- Order shipment lifecycle is documented.
- Courier and tracking references are available where applicable.
- Shipping notification templates are approved.
- Event deduplication rules are established.

**Definition of Done (DoD):**
- Relevant shipment events generate notification events.
- Notifications contain accurate tracking information.
- Repeated shipment events are handled safely.
- Delivery attempts are recorded.
- Tests cover shipment status changes and duplicate events.

**Acceptance Criteria:**
1. Shipment dispatch generates a notification according to policy.
2. Relevant tracking events can generate notifications.
3. Notification references the correct order.
4. Notification contains tracking information when available.
5. Shipment status must be derived from authoritative shipment records.
6. Duplicate tracking events must not create unintended duplicate notifications.
7. Notification generation must not block shipment updates.
8. Delivery outcomes must be recorded.
9. Customers can receive delivery-progress notifications for their own orders only.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer identifier |
| order_id | UUID | Order identifier |
| shipment_id | UUID | Shipment identifier |
| order_number | String | Order reference |
| tracking_number | String | Shipment tracking number |
| courier_name | String | Courier name |
| shipment_status | Enum | Shipment status |
| event_type | Enum | SHIPMENT_DISPATCHED or SHIPMENT_UPDATED |
| recipient | String | Customer email |
| template_code | String | Shipping notification template |
| notification_status | Enum | Delivery status |
| created_at | DateTime | Notification creation timestamp |

**Suggested Internal Events:**
- `shipment.dispatched`
- `shipment.status_updated`
- `shipment.delivered`

**Dependencies:** EPIC-08, EPIC-15.

---

### US-NOTIF-006: Cancellation and Refund Notifications

**User Story:**

As a customer, I want cancellation and refund notifications so that I know the outcome.

**Definition of Ready (DoR):**
- Order cancellation states are defined.
- Refund lifecycle states are defined.
- Cancellation and refund notification triggers are documented.
- Relevant order and payment references are available.
- Notification templates are approved.

**Definition of Done (DoD):**
- Relevant cancellation events generate notifications.
- Relevant refund state changes generate notifications.
- Notification content reflects authoritative order and refund records.
- Duplicate events are handled safely.
- Delivery attempts are recorded.
- Tests cover cancellation and refund status transitions.

**Acceptance Criteria:**
1. Approved order cancellation events can generate cancellation notifications.
2. Refund initiation can generate a notification if the approved policy requires it.
3. Verified successful refund can generate a refund-completion notification.
4. Failed refund can generate an appropriate notification according to policy.
5. Pending or unknown refunds must not be represented as successful.
6. Notification must reference the correct order and refund.
7. Notification amount must match authoritative refund records.
8. Notification generation must not block cancellation or refund processing.
9. Duplicate events must not create unintended duplicate notifications.
10. Delivery status must be recorded.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| customer_id | UUID | Customer identifier |
| order_id | UUID | Order identifier |
| return_request_id | UUID | Return reference, if applicable |
| refund_id | UUID | Refund reference, if applicable |
| order_status | Enum | Current order status |
| refund_status | Enum | Current refund status |
| refund_amount | Decimal | Refund amount |
| currency | String | Currency |
| event_type | Enum | ORDER_CANCELLED, REFUND_INITIATED, REFUND_SUCCEEDED, REFUND_FAILED |
| recipient | String | Customer email |
| template_code | String | Notification template |
| notification_status | Enum | Delivery status |
| created_at | DateTime | Notification creation timestamp |

**Suggested Internal Events:**
- `order.cancelled`
- `refund.initiated`
- `refund.succeeded`
- `refund.failed`

**Dependencies:** EPIC-08, EPIC-09, EPIC-14.

---

### US-NOTIF-007: Record Notification Failures

**User Story:**

As an administrator, I want notification failures recorded so that delivery issues can be investigated.

**Definition of Ready (DoR):**
- Notification statuses are defined.
- Delivery provider integration is identified.
- Retryable and permanent failure categories are documented.
- Retry limits and backoff strategy are agreed.
- Administrative access permissions are established.
- Notification retention requirements are documented.

**Definition of Done (DoD):**
- Notification delivery failures are recorded.
- Failure reasons and provider responses are stored safely.
- Eligible failures follow retry rules.
- Permanent failures can be identified.
- Authorized staff can inspect failed notifications.
- Tests cover retry behavior, permanent failure and duplicate processing.

**Acceptance Criteria:**
1. System records notification delivery attempts.
2. Failed delivery attempts include a failure category.
3. Provider error details are stored without sensitive credentials.
4. Transient failures can be retried.
5. Permanent failures are not retried indefinitely.
6. Retry attempts follow the configured retry limit.
7. Retry scheduling follows the approved backoff policy.
8. Notification status reflects the latest processing outcome.
9. Authorized administrators can retrieve failed notification records.
10. Repeated worker execution must not create duplicate deliveries where the provider supports idempotency.
11. Notification failure must not reverse the underlying business operation.
12. Failure and retry history must be retained for investigation.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| notification_id | UUID | Notification identifier |
| attempt_id | UUID | Delivery attempt identifier |
| provider_name | String | Notification provider |
| provider_message_id | String | Provider message reference |
| attempt_number | Integer | Attempt count |
| notification_status | Enum | Current notification status |
| failure_category | Enum | TRANSIENT or PERMANENT |
| failure_code | String | Provider/system error code |
| failure_message | Text | Sanitized failure details |
| next_retry_at | DateTime | Scheduled retry timestamp |
| last_attempt_at | DateTime | Last attempt timestamp |
| sent_at | DateTime | Successful delivery timestamp |
| created_at | DateTime | Record creation timestamp |

**Suggested APIs:**
- `GET /api/v1/admin/notifications`
- `GET /api/v1/admin/notifications/{notification_id}`
- `GET /api/v1/admin/notifications/failed`
- `POST /api/v1/admin/notifications/{notification_id}/retry`

**Dependencies:** EPIC-01, EPIC-12, EPIC-16, EPIC-17.

## 4. Proposed Notification Types

| Notification Code | Triggering Event | Recipient |
|---|---|---|
| CUSTOMER_REGISTERED | Successful registration | Customer |
| PASSWORD_RECOVERY_REQUESTED | Password recovery requested | Customer |
| ORDER_CONFIRMED | Order reaches confirmed state | Customer |
| PAYMENT_SUCCEEDED | Verified successful payment | Customer |
| PAYMENT_FAILED | Verified failed payment | Customer |
| SHIPMENT_DISPATCHED | Shipment dispatched | Customer |
| SHIPMENT_STATUS_UPDATED | Shipment status updated | Customer |
| SHIPMENT_DELIVERED | Shipment delivered | Customer |
| ORDER_CANCELLED | Order cancellation confirmed | Customer |
| REFUND_INITIATED | Refund initiated | Customer |
| REFUND_SUCCEEDED | Refund confirmed successful | Customer |
| REFUND_FAILED | Refund confirmed failed | Customer |

Operational staff notifications can be added for events such as low stock, failed payments requiring investigation and failed notification deliveries. These are proposed extensions and are not separate user stories in the current EPIC-15 list.

## 5. Proposed Notification Status Lifecycle

| Status | Description |
|---|---|
| QUEUED | Notification waiting for processing |
| PROCESSING | Worker is processing the notification |
| SENT | Provider accepted the message for delivery |
| FAILED | Delivery attempt failed |
| RETRY_SCHEDULED | Retry is scheduled |
| PERMANENTLY_FAILED | No more automatic retries |
| CANCELLED | Notification cancelled where permitted |

**Important distinction:** `SENT` means the provider accepted the message, not necessarily that the recipient opened or read it. Delivery confirmation should be tracked separately if the selected provider supports it.

## 6. Proposed Database Design

### Table: notifications

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | Customer reference, nullable for staff notifications |
| recipient | VARCHAR(255) | Destination address |
| channel | VARCHAR(20) | EMAIL |
| event_type | VARCHAR(100) | Business event |
| template_code | VARCHAR(100) | Notification template |
| subject | VARCHAR(255) | Notification subject |
| payload | JSONB | Sanitized template data |
| reference_type | VARCHAR(50) | Order, payment, shipment, etc. |
| reference_id | UUID | Related entity |
| notification_status | VARCHAR(30) | Current status |
| idempotency_key | VARCHAR(255) | Duplicate prevention key |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |
| sent_at | TIMESTAMPTZ | Provider acceptance timestamp |

### Table: notification_delivery_attempts

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| notification_id | UUID | Notification reference |
| attempt_number | INTEGER | Attempt sequence |
| provider_name | VARCHAR(100) | Provider |
| provider_message_id | VARCHAR(255) | Provider message ID |
| attempt_status | VARCHAR(30) | SENT / FAILED |
| failure_category | VARCHAR(30) | TRANSIENT / PERMANENT |
| failure_code | VARCHAR(100) | Error code |
| failure_message | TEXT | Sanitized error message |
| attempted_at | TIMESTAMPTZ | Attempt timestamp |
| next_retry_at | TIMESTAMPTZ | Next retry timestamp |

### Optional Table: notification_templates

| Column | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| template_code | VARCHAR(100) | Unique template code |
| channel | VARCHAR(20) | EMAIL |
| subject_template | VARCHAR(255) | Subject template |
| body_template | TEXT | Message body |
| is_active | BOOLEAN | Template activation |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

**Recommended constraints and indexes:**
- Unique constraint on `template_code` where appropriate.
- Unique idempotency key for a notification event and recipient.
- Index on `notification_status`.
- Index on `event_type`.
- Index on `customer_id`.
- Index on `created_at`.
- Index on `next_retry_at` for scheduled retry retrieval.
- Index on `notification_id` in delivery attempts.
- Avoid storing raw passwords, access tokens or provider credentials in notification payloads.

## 7. Proposed Notification Architecture

### Event-driven workflow

1. A business operation succeeds or reaches a relevant state.
2. The business service creates a durable notification event.
3. The event is stored in the database as part of a reliable transaction.
4. A background worker retrieves queued notifications.
5. The worker loads the appropriate template.
6. The worker prepares and validates the message.
7. The worker sends the notification through the configured provider.
8. The provider response is recorded.
9. Successful provider acceptance updates the notification status.
10. Retryable failures are scheduled for another attempt.
11. Permanent failures are retained for administrative investigation.

### Recommended technical components

| Component | Responsibility |
|---|---|
| FastAPI | Business-event generation and notification APIs |
| Notification Service | Notification creation, template selection and processing |
| PostgreSQL | Durable notification and attempt records |
| Background Worker | Asynchronous delivery and retry |
| Email Provider | Actual email transmission |
| Django Admin | Administrative failure monitoring |
| Pytest | Notification unit and integration tests |

### Reliability recommendation

Use the **Transactional Outbox Pattern** for critical business notifications.

This helps prevent the following failure:

- An order is successfully committed to PostgreSQL.
- The application crashes before publishing the order-confirmation event.
- The customer never receives the expected notification.

The outbox record should be created in the same database transaction as the relevant business state change. A worker can then process the event reliably.

## 8. Retry Strategy – Proposed

| Failure Type | Suggested Behavior |
|---|---|
| Temporary network failure | Retry |
| Provider rate limit | Retry after provider-specified delay where available |
| Provider temporary server error | Retry |
| Invalid email address | Mark permanent failure |
| Invalid or inactive template | Mark failure and alert operations |
| Authentication/configuration failure | Stop repeated retries and alert operations |
| Unknown provider outcome | Check provider status or use provider idempotency before retrying |

Suggested initial retry policy:
- Maximum automatic attempts: 5.
- Exponential backoff with a configurable maximum delay.
- Persist every attempt.
- Do not retry permanent failures automatically.
- Allow authorized manual retry where appropriate.

These values are recommendations and require approval.

## 9. Cross-Epic Dependencies

| Related Epic | Dependency |
|---|---|
| EPIC-01 | Registration and password recovery |
| EPIC-02 | Customer contact information |
| EPIC-05 | Operational inventory events, if staff alerts are introduced |
| EPIC-08 | Order confirmation and cancellation |
| EPIC-09 | Verified payment events |
| EPIC-12 | Administrative notification monitoring |
| EPIC-14 | Return and refund events |
| EPIC-16 | Database, worker and application foundation |
| EPIC-17 | Automated tests and reliability validation |
| EPIC-18 | Worker deployment and production configuration |

## 10. Common Definition of Ready

Before any story enters development:
- Business objective and user story are understood.
- Acceptance criteria are reviewed and approved.
- Required fields and data types are agreed.
- Triggering business event is identified.
- Notification channel and template are defined.
- Dependencies are identified.
- Retry and failure behavior is documented.
- Security and privacy requirements are clear.
- Relevant test scenarios can be identified.

## 11. Common Definition of Done

A story is complete only when:
- Implementation follows the agreed architecture.
- Event generation is implemented.
- Notification processing is asynchronous where applicable.
- Pydantic schemas are implemented for relevant APIs.
- Data access is implemented using SQLAlchemy.
- PostgreSQL migrations and constraints are included.
- Duplicate event handling is implemented.
- Unit and integration tests pass.
- Delivery failure handling is implemented.
- Logging and monitoring are available.
- API documentation is updated.
- Code review is completed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 12. Review Status

**EPIC-15: Pending User Review**

All 7 user stories, notification event definitions, fields, database structures and architecture recommendations are detailed proposals.

The delivery channel, provider, retry policy, notification preferences and delivery-status definitions must be reviewed before implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.