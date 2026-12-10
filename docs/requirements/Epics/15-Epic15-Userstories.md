




































































































EPIC-15: Notification Management
Document ID: EC-NOTIF-001
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision
Project: Single-Vendor E-Commerce Backend API

Architecture Allocation and Boundaries
Owning component: Notification Service.

Notification Service owns notification records, templates, delivery attempts and retry state. Business services remain authoritative for their own events. For reliable delivery, the originating service records an outbox event in its own database transaction; a worker forwards it to Notification Service, which persists and delivers it. No mandatory message broker is required for the initial local demo.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Keep customers and operational staff informed about important events.

Primary Actors: Customer, System, Staff.

Epic Description:

The Notification Management module sends relevant notifications to customers and operational staff when important business events occur.

Notifications include registration confirmation, password recovery instructions, order confirmation, payment status updates, shipping updates, cancellation notifications and refund notifications.

The system must generate notifications from verified business events, process them asynchronously, record delivery attempts and support controlled retries when delivery fails.

2. Business Rules
Rule ID	Business Rule
BR-NOTIF-001	Notifications must be generated from relevant business events.
BR-NOTIF-002	Notifications must use authoritative backend event data.
BR-NOTIF-003	Password recovery notifications must use secure, time-limited recovery links or tokens.
BR-NOTIF-004	Passwords, access tokens and sensitive credentials must never be included in notifications.
BR-NOTIF-005	Order confirmation notifications must be triggered only for the approved order state.
BR-NOTIF-006	Payment notifications must be triggered from verified payment state changes.
BR-NOTIF-007	Unverified frontend payment responses must not trigger successful-payment notifications.
BR-NOTIF-008	Shipping notifications must be generated from valid shipment or tracking events.
BR-NOTIF-009	Cancellation and refund notifications must reflect actual backend state changes.
BR-NOTIF-010	Notification delivery must not fail the underlying business transaction.
BR-NOTIF-011	Notification processing must support retries for eligible transient failures.
BR-NOTIF-012	Duplicate event processing must not create unintended duplicate notifications.
BR-NOTIF-013	Notification delivery attempts must be recorded.
BR-NOTIF-014	Permanent delivery failures must be identifiable.
BR-NOTIF-015	Notification records must follow access-control and privacy requirements.
BR-NOTIF-016	Authorized staff can inspect notification failures.
BR-NOTIF-017	Notification templates must use validated event data.
BR-NOTIF-018	Notification status must distinguish queued, processing, sent and failed states.
3. Detailed User Stories
US-NOTIF-001: Registration Confirmation
User Story:

As a customer, I want registration confirmation so that I know my account was created.

Definition of Ready (DoR):

Customer registration workflow is available.
Registration event and its triggering condition are defined.
Customer email address is available.
Notification channel is selected.
Registration confirmation template is approved.
Duplicate event handling is documented.
Definition of Done (DoD):

Registration event generates a notification.
Notification is queued for asynchronous processing.
Customer receives the configured registration notification when delivery succeeds.
Notification attempts and outcomes are recorded.
Duplicate event processing is handled safely.
Tests cover successful registration and delivery failures.
Acceptance Criteria:

Successful customer registration generates the configured notification event.
Notification is addressed to the registered customer's verified or eligible contact address according to the approved registration policy.
Notification uses the approved registration template.
Notification includes appropriate account confirmation information.
Notification must not expose passwords or sensitive credentials.
Notification generation must not fail registration if the email provider is unavailable.
Delivery status must be recorded.
Duplicate registration events must not generate unintended duplicate notifications.
Invalid contact addresses must be handled safely.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer identifier
event_type	Enum	CUSTOMER_REGISTERED
recipient	String	Customer email address
channel	Enum	EMAIL
template_code	String	Registration template
subject	String	Notification subject
notification_status	Enum	QUEUED, PROCESSING, SENT, FAILED
event_reference_id	UUID	Registration event reference
created_at	DateTime	Notification creation timestamp
sent_at	DateTime	Successful delivery timestamp
Suggested API / Event:

Internal event: customer.registered
Registration API: POST /api/v1/auth/register
Dependencies: EPIC-01, EPIC-02.

US-NOTIF-002: Password Recovery Instructions
User Story:

As a customer, I want password recovery instructions so that I can reset my password.

Definition of Ready (DoR):

Password recovery workflow is defined.
Secure token generation is available.
Token expiration and single-use rules are documented.
Password recovery template is approved.
Customer identity and recovery destination validation are established.
Definition of Done (DoD):

Password recovery requests generate secure notifications.
Recovery links or instructions use time-limited tokens.
Sensitive credentials are not exposed.
Notification processing is asynchronous.
Recovery events and delivery outcomes are recorded.
Tests cover valid, expired and reused recovery tokens.
Acceptance Criteria:

Customer can request password recovery.
System generates a secure recovery notification according to the recovery workflow.
Recovery link or token must be time-limited.
Recovery token must be single-use.
Recovery token must be invalidated after successful password reset.
Notification must not contain the customer's current or new password.
Response behavior must not reveal whether an email address has an account.
Recovery notification generation must not fail the request because of a temporary email-provider outage.
Notification attempts must be recorded.
Repeated recovery requests must follow the configured rate-limit policy.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer reference, when known
recipient	String	Recovery email address
event_type	Enum	PASSWORD_RECOVERY_REQUESTED
channel	Enum	EMAIL
template_code	String	Password recovery template
recovery_token_reference	UUID	Reference to secure recovery token record
token_expires_at	DateTime	Token expiry
notification_status	Enum	Delivery status
created_at	DateTime	Notification creation timestamp
sent_at	DateTime	Delivery timestamp
Suggested API / Event:

POST /api/v1/auth/forgot-password
Internal event: password.recovery.requested
Dependencies: EPIC-01.

US-NOTIF-003: Order Confirmation
User Story:

As a customer, I want order confirmation so that I know my order was accepted.

Definition of Ready (DoR):

Order lifecycle states are defined.
Order confirmation trigger is approved.
Order details and customer contact information are available.
Order confirmation template is approved.
Duplicate order-event handling is documented.
Definition of Done (DoD):

Appropriate order state change generates a notification event.
Notification contains accurate order details.
Notification is processed asynchronously.
Delivery attempts are recorded.
Duplicate events do not generate unintended duplicate confirmations.
Tests cover relevant order state transitions.
Acceptance Criteria:

Order confirmation notification is generated only for the approved order state.
Notification references the correct order.
Notification includes order number.
Notification includes relevant order summary and total amount.
Notification uses historical order pricing rather than current catalog prices.
Notification must not be sent for an order that has not reached the approved confirmation state.
Notification generation must not block order processing.
Notification status and delivery attempts must be recorded.
Duplicate order events must not create duplicate confirmations.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer identifier
order_id	UUID	Order identifier
order_number	String	Human-readable order number
order_status	Enum	Triggering order status
order_total	Decimal	Historical order amount
currency	String	Order currency
recipient	String	Customer email address
event_type	Enum	ORDER_CONFIRMED
template_code	String	Order confirmation template
notification_status	Enum	Delivery status
created_at	DateTime	Notification creation timestamp
Suggested Internal Event:

order.confirmed
Suggested APIs:

GET /api/v1/orders/{order_id}
Internal event generated by EPIC-08 order service.
Dependencies: EPIC-01, EPIC-08, EPIC-13.

US-NOTIF-004: Payment Status Notifications
User Story:

As a customer, I want payment status notifications so that I know the result of my transaction.

Definition of Ready (DoR):

Payment statuses are defined.
Verified payment event sources are identified.
Payment success and failure notification templates are approved.
Payment attempt references are available.
Duplicate payment event handling is documented.
Definition of Done (DoD):

Verified payment state changes generate appropriate notification events.
Payment status notifications contain accurate transaction information.
Unverified frontend responses cannot trigger payment-success notifications.
Delivery attempts are recorded.
Tests cover success, failure, unknown and duplicate events.
Acceptance Criteria:

Verified successful payment can generate a payment-success notification.
Verified failed payment can generate a payment-failure notification according to policy.
Unknown or pending payment status must not be represented as successful.
Notification must reference the correct order and payment.
Payment amount and currency must match authoritative payment records.
Provider-sensitive information must not be exposed.
Notification generation must not block payment processing.
Duplicate provider events must not create duplicate notifications.
Delivery status must be recorded.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer identifier
order_id	UUID	Order identifier
payment_id	UUID	Payment identifier
payment_status	Enum	Verified payment state
payment_amount	Decimal	Payment amount
currency	String	Currency
provider_transaction_id	String	Safe transaction reference, if needed
event_type	Enum	PAYMENT_SUCCEEDED or PAYMENT_FAILED
recipient	String	Customer email address
template_code	String	Payment notification template
notification_status	Enum	Delivery status
created_at	DateTime	Notification creation timestamp
Suggested Internal Events:

payment.succeeded
payment.failed
Dependencies: EPIC-08, EPIC-09.

US-NOTIF-005: Shipping Updates
User Story:

As a customer, I want shipping updates so that I can track delivery progress.

Definition of Ready (DoR):

Shipment and tracking events are defined.
Order shipment lifecycle is documented.
Courier and tracking references are available where applicable.
Shipping notification templates are approved.
Event deduplication rules are established.
Definition of Done (DoD):

Relevant shipment events generate notification events.
Notifications contain accurate tracking information.
Repeated shipment events are handled safely.
Delivery attempts are recorded.
Tests cover shipment status changes and duplicate events.
Acceptance Criteria:

Shipment dispatch generates a notification according to policy.
Relevant tracking events can generate notifications.
Notification references the correct order.
Notification contains tracking information when available.
Shipment status must be derived from authoritative shipment records.
Duplicate tracking events must not create unintended duplicate notifications.
Notification generation must not block shipment updates.
Delivery outcomes must be recorded.
Customers can receive delivery-progress notifications for their own orders only.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer identifier
order_id	UUID	Order identifier
shipment_id	UUID	Shipment identifier
order_number	String	Order reference
tracking_number	String	Shipment tracking number
courier_name	String	Courier name
shipment_status	Enum	Shipment status
event_type	Enum	SHIPMENT_DISPATCHED or SHIPMENT_UPDATED
recipient	String	Customer email
template_code	String	Shipping notification template
notification_status	Enum	Delivery status
created_at	DateTime	Notification creation timestamp
Suggested Internal Events:

shipment.dispatched
shipment.status_updated
shipment.delivered
Dependencies: EPIC-08, EPIC-15.

US-NOTIF-006: Cancellation and Refund Notifications
User Story:

As a customer, I want cancellation and refund notifications so that I know the outcome.

Definition of Ready (DoR):

Order cancellation states are defined.
Refund lifecycle states are defined.
Cancellation and refund notification triggers are documented.
Relevant order and payment references are available.
Notification templates are approved.
Definition of Done (DoD):

Relevant cancellation events generate notifications.
Relevant refund state changes generate notifications.
Notification content reflects authoritative order and refund records.
Duplicate events are handled safely.
Delivery attempts are recorded.
Tests cover cancellation and refund status transitions.
Acceptance Criteria:

Approved order cancellation events can generate cancellation notifications.
Refund initiation can generate a notification if the approved policy requires it.
Verified successful refund can generate a refund-completion notification.
Failed refund can generate an appropriate notification according to policy.
Pending or unknown refunds must not be represented as successful.
Notification must reference the correct order and refund.
Notification amount must match authoritative refund records.
Notification generation must not block cancellation or refund processing.
Duplicate events must not create unintended duplicate notifications.
Delivery status must be recorded.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
customer_id	UUID	Customer identifier
order_id	UUID	Order identifier
return_request_id	UUID	Return reference, if applicable
refund_id	UUID	Refund reference, if applicable
order_status	Enum	Current order status
refund_status	Enum	Current refund status
refund_amount	Decimal	Refund amount
currency	String	Currency
event_type	Enum	ORDER_CANCELLED, REFUND_INITIATED, REFUND_SUCCEEDED, REFUND_FAILED
recipient	String	Customer email
template_code	String	Notification template
notification_status	Enum	Delivery status
created_at	DateTime	Notification creation timestamp
Suggested Internal Events:

order.cancelled
refund.initiated
refund.succeeded
refund.failed
Dependencies: EPIC-08, EPIC-09, EPIC-14.

US-NOTIF-007: Record Notification Failures
User Story:

As an administrator, I want notification failures recorded so that delivery issues can be investigated.

Definition of Ready (DoR):

Notification statuses are defined.
Delivery provider integration is identified.
Retryable and permanent failure categories are documented.
Retry limits and backoff strategy are agreed.
Administrative access permissions are established.
Notification retention requirements are documented.
Definition of Done (DoD):

Notification delivery failures are recorded.
Failure reasons and provider responses are stored safely.
Eligible failures follow retry rules.
Permanent failures can be identified.
Authorized staff can inspect failed notifications.
Tests cover retry behavior, permanent failure and duplicate processing.
Acceptance Criteria:

System records notification delivery attempts.
Failed delivery attempts include a failure category.
Provider error details are stored without sensitive credentials.
Transient failures can be retried.
Permanent failures are not retried indefinitely.
Retry attempts follow the configured retry limit.
Retry scheduling follows the approved backoff policy.
Notification status reflects the latest processing outcome.
Authorized administrators can retrieve failed notification records.
Repeated worker execution must not create duplicate deliveries where the provider supports idempotency.
Notification failure must not reverse the underlying business operation.
Failure and retry history must be retained for investigation.
Required Fields:

Field	Type	Purpose
notification_id	UUID	Notification identifier
attempt_id	UUID	Delivery attempt identifier
provider_name	String	Notification provider
provider_message_id	String	Provider message reference
attempt_number	Integer	Attempt count
notification_status	Enum	Current notification status
failure_category	Enum	TRANSIENT or PERMANENT
failure_code	String	Provider/system error code
failure_message	Text	Sanitized failure details
next_retry_at	DateTime	Scheduled retry timestamp
last_attempt_at	DateTime	Last attempt timestamp
sent_at	DateTime	Successful delivery timestamp
created_at	DateTime	Record creation timestamp
Suggested APIs:

GET /api/v1/admin/notifications
GET /api/v1/admin/notifications/{notification_id}
GET /api/v1/admin/notifications/failed
POST /api/v1/admin/notifications/{notification_id}/retry
Dependencies: EPIC-01, EPIC-12, EPIC-16, EPIC-17.

4. Proposed Notification Types
Notification Code	Triggering Event	Recipient
CUSTOMER_REGISTERED	Successful registration	Customer
PASSWORD_RECOVERY_REQUESTED	Password recovery requested	Customer
ORDER_CONFIRMED	Order reaches confirmed state	Customer
PAYMENT_SUCCEEDED	Verified successful payment	Customer
PAYMENT_FAILED	Verified failed payment	Customer
SHIPMENT_DISPATCHED	Shipment dispatched	Customer
SHIPMENT_STATUS_UPDATED	Shipment status updated	Customer
SHIPMENT_DELIVERED	Shipment delivered	Customer
ORDER_CANCELLED	Order cancellation confirmed	Customer
REFUND_INITIATED	Refund initiated	Customer
REFUND_SUCCEEDED	Refund confirmed successful	Customer
REFUND_FAILED	Refund confirmed failed	Customer
Operational staff notifications can be added for events such as low stock, failed payments requiring investigation and failed notification deliveries. These are proposed extensions and are not separate user stories in the current EPIC-15 list.

5. Proposed Notification Status Lifecycle
Status	Description
QUEUED	Notification waiting for processing
PROCESSING	Worker is processing the notification
SENT	Provider accepted the message for delivery
FAILED	Delivery attempt failed
RETRY_SCHEDULED	Retry is scheduled
PERMANENTLY_FAILED	No more automatic retries
CANCELLED	Notification cancelled where permitted
Important distinction: SENT means the provider accepted the message, not necessarily that the recipient opened or read it. Delivery confirmation should be tracked separately if the selected provider supports it.

6. Proposed Database Design
Table: notifications
Column	Suggested Type	Purpose
id	UUID	Primary key
customer_id	UUID	Customer reference, nullable for staff notifications
recipient	VARCHAR(255)	Destination address
channel	VARCHAR(20)	EMAIL
event_type	VARCHAR(100)	Business event
template_code	VARCHAR(100)	Notification template
subject	VARCHAR(255)	Notification subject
payload	JSONB	Sanitized template data
reference_type	VARCHAR(50)	Order, payment, shipment, etc.
reference_id	UUID	Related entity
notification_status	VARCHAR(30)	Current status
idempotency_key	VARCHAR(255)	Duplicate prevention key
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
sent_at	TIMESTAMPTZ	Provider acceptance timestamp
Table: notification_delivery_attempts
Column	Suggested Type	Purpose
id	UUID	Primary key
notification_id	UUID	Notification reference
attempt_number	INTEGER	Attempt sequence
provider_name	VARCHAR(100)	Provider
provider_message_id	VARCHAR(255)	Provider message ID
attempt_status	VARCHAR(30)	SENT / FAILED
failure_category	VARCHAR(30)	TRANSIENT / PERMANENT
failure_code	VARCHAR(100)	Error code
failure_message	TEXT	Sanitized error message
attempted_at	TIMESTAMPTZ	Attempt timestamp
next_retry_at	TIMESTAMPTZ	Next retry timestamp
Optional Table: notification_templates
Column	Suggested Type	Purpose
id	UUID	Primary key
template_code	VARCHAR(100)	Unique template code
channel	VARCHAR(20)	EMAIL
subject_template	VARCHAR(255)	Subject template
body_template	TEXT	Message body
is_active	BOOLEAN	Template activation
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
Recommended constraints and indexes:

Unique constraint on template_code where appropriate.
Unique idempotency key for a notification event and recipient.
Index on notification_status.
Index on event_type.
Index on customer_id.
Index on created_at.
Index on next_retry_at for scheduled retry retrieval.
Index on notification_id in delivery attempts.
Avoid storing raw passwords, access tokens or provider credentials in notification payloads.
7. Proposed Notification Architecture
Event-driven workflow
A business operation succeeds or reaches a relevant state.
The originating business service writes an outbox event in the same local database transaction as its business-state change.
A polling/forwarding worker reads the outbox and sends the event to Notification Service through an authenticated, idempotent API call.
Notification Service persists the event/notification in its own database.
A Notification Service worker retrieves queued notifications.
The worker loads the appropriate template.
The worker prepares and validates the message.
The worker sends the notification through the configured provider.
The provider response is recorded.
Successful provider acceptance updates the notification status.
Retryable failures are scheduled for another attempt.
Permanent failures are retained for administrative investigation.
Recommended technical components
Component	Responsibility
FastAPI	Business-event generation and notification APIs
Notification Service	Notification creation, template selection and processing
PostgreSQL	Durable notification and attempt records
Background Worker	Asynchronous delivery and retry
Email Provider	Actual email transmission
Django Admin	Administrative failure monitoring
Pytest	Notification unit and integration tests
Reliability recommendation
Use a service-local Transactional Outbox Pattern for critical business notifications. Do not attempt to write the source business record and Notification Service database in one transaction.

This helps prevent the following failure:

An order is successfully committed to PostgreSQL.
The application crashes before publishing the order-confirmation event.
The customer never receives the expected notification.
The outbox record must be created in the originating service's own database transaction as the relevant business state change. A worker forwards that event to Notification Service; Notification Service then persists its own notification record. This avoids an invalid cross-service database transaction.

8. Retry Strategy – Proposed
Failure Type	Suggested Behavior
Temporary network failure	Retry
Provider rate limit	Retry after provider-specified delay where available
Provider temporary server error	Retry
Invalid email address	Mark permanent failure
Invalid or inactive template	Mark failure and alert operations
Authentication/configuration failure	Stop repeated retries and alert operations
Unknown provider outcome	Check provider status or use provider idempotency before retrying
Suggested initial retry policy:

Maximum automatic attempts: 5.
Exponential backoff with a configurable maximum delay.
Persist every attempt.
Do not retry permanent failures automatically.
Allow authorized manual retry where appropriate.
These values are recommendations and require approval.

9. Cross-Epic Dependencies
Related Epic	Dependency
EPIC-01	Registration and password recovery
EPIC-02	Customer contact information
EPIC-05	Operational inventory events, if staff alerts are introduced
EPIC-08	Order confirmation and cancellation
EPIC-09	Verified payment events
EPIC-12	Administrative notification monitoring
EPIC-14	Return and refund events
EPIC-16	Database, worker and application foundation
EPIC-17	Automated tests and reliability validation
EPIC-18	Worker deployment and production configuration
10. Common Definition of Ready
Before any story enters development:

Business objective and user story are understood.
Acceptance criteria are reviewed and approved.
Required fields and data types are agreed.
Triggering business event is identified.
Notification channel and template are defined.
Dependencies are identified.
Retry and failure behavior is documented.
Security and privacy requirements are clear.
Relevant test scenarios can be identified.
11. Common Definition of Done
A story is complete only when:

Implementation follows the approved microservices architecture and service ownership boundaries.
Event generation is implemented.
Notification processing is asynchronous where applicable.
Pydantic schemas are implemented for relevant APIs.
Data access is implemented using SQLAlchemy.
PostgreSQL migrations and constraints are included.
Duplicate event handling is implemented.
Unit and integration tests pass.
Delivery failure handling is implemented.
Logging and monitoring are available.
API documentation is updated.
Code review is completed.
No critical or high-severity defects remain.
Git changes are committed and pushed.
Acceptance criteria are demonstrated.
12. Review Status
EPIC-15: Approved User Story Baseline – Microservices Aligned

The 7 user stories are part of the approved baseline. Notification provider/channel, retry thresholds and customer preferences remain configuration decisions; implement reliable persisted processing without requiring a message broker for the initial demo.

No story points, sprint assignments or implementation tasks are finalized in this document.




