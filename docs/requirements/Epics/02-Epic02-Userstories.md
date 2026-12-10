

Pasted markdown(20261210-122209).md
Document
review and change according to project
diagrams ivvu

Pasted markdown(20261210-123150).md
Document
deniki naku diagrams istava

Pasted markdown(20261210-123858).md
Document
deniki diagrams istava

Pasted markdown(20261210-124424).md
Document
edhi review chey according to project rayandi
deniki db schema diagram istava
table relationships diagrams kavali
okay lets start
move to next
explain auth db er diagram and user db er diagrams in summary points
next catelog db
explain er diagram of catelog db
next
next
next
next
next
next
next
next
next
next
okay next api architecture notes i need for our project
ok
yes
start
no i dont want in this way first explain me api rules for our project later each service how many api's required and its purpose with diagrams i need lets start with api rules
yes start with authentication service
next
next
next
next
next
next
next
next
next
next
next
next

01-project-charter.md
Document

02-project-objectives.md
Document

03-project-scope.md
Document

04-stakeholder-Register.md
Document

05-Assumptions-Constraints.md
Document

06-Technology-stack.md
Document

07-Milestone-plan.md
Document

08-rist-register.md
Document

09-project-execution-plan.md
Document

10-project-tracker.md
Document

11-project-payment-rules.md
Document
review all these and modify according to our project and provide only one document

01-Requirement_Analysis.md
Document

02-Functional-requirements.md
Document

03-Non-Functional_requirements.md
Document

04-Usecases.md
Document
review these and modify according to our project and provide me 4 different md file for copy paste

















01-Requirement_Analysis_Revised.md
Document

02-Functional-requirements_Revised.md
Document

03-Non-Functional_requirements_Revised.md
Document

04-Usecases_Revised.md
Document

01-Epic01-Userstories.md
Document

02-Epic02-Userstories.md
Document

03-Epic03-Userstories.md
Document

04-Epic04-Userstories.md
Document

05-Epic05-Userstories.md
Document

06-Epic06-Userstories.md
Document

07-Epic07-Userstories.md
Document

08-Epic08-Userstories.md
Document

09-Epic09-Userstories.md
Document

10-Epic10-Userstories.md
Document

11-Epic11-Userstories.md
Document

12-Epic12-Userstories.md
Document

13-Epic13-Userstories.md
Document

14-Epic14-Userstories.md
Document

15-Epic15-Userstories.md
Document

16-Epic16-Userstories.md
Document

17-Epic17-Userstories.md
Document

18-Epic18-Userstories.md
Document
read all and change accordingly then give me required files only

Worked for 6m 40s

































































01-Epic01-Userstories_Revised.md
Document

02-Epic02-Userstories_Revised.md
Document

03-Epic03-Userstories_Revised.md
Document
15 more
EPIC-02: User and Address Management
Epic ID: EPIC-02
Epic Priority: P0 – Critical
Epic Name: User and Address Management
Business Objective: Allow customers to manage profiles and delivery addresses while preserving historical order information.
Primary Actors: Customer, Admin.
Total User Stories: 10
Related Epic: EPIC-01 – Authentication and Authorization

Technology Context: Python, FastAPI, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, Psycopg 3, Django Admin.

Architecture Allocation and Boundaries
Owning component: User Service.

User Service owns customer profiles and delivery addresses. Authentication credentials, sessions, tokens, roles and permissions remain owned by Authentication Service. Order Service obtains address/profile data through authenticated APIs and stores required historical snapshots.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

US-USER-001 – View Customer Profile
User Story
As a customer, I want to view my profile so that I can verify my account information.

Definition of Ready (DoR)
Customer profile information requirements are documented.
The authenticated customer identification mechanism is understood.
Profile fields that can be displayed are identified.
Sensitive fields that must never be exposed are identified.
Authentication dependency from EPIC-01 is available.
Profile retrieval API behavior is defined.
User table structure and database relationships are understood.
Customer ownership and access restrictions are documented.
Expected response structure and error responses are agreed.
Definition of Done (DoD)
Customer profile retrieval API is implemented.
Authentication is enforced.
The authenticated user's ID is obtained from the verified authentication context.
Profile information is retrieved from PostgreSQL.
Only permitted profile fields are returned.
Password hashes, tokens and other sensitive information are excluded.
Appropriate responses are implemented for missing or unavailable profiles.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can retrieve their own profile.
The system identifies the customer using the authenticated user context.
A customer cannot retrieve another customer's profile by modifying a user ID in the request.
Only permitted profile information is returned.
Password hashes and authentication credentials are never included in the response.
If the profile does not exist, an appropriate response is returned.
Unauthenticated requests are rejected with HTTP 401.
The API returns HTTP 200 when profile retrieval is successful.
Profile retrieval does not modify customer information.
Required Field Names
Field Name	Purpose	Type / Source
id	Unique customer identifier	Database-generated
first_name	Customer first name	Database
last_name	Customer last name	Database
email	Customer email address	Database
phone_number	Customer contact number	Database
account_status	Current customer account status	Database
email_verified	Email verification status, if supported	Database
phone_verified	Phone verification status, if supported	Database
created_at	Account creation timestamp	Database
updated_at	Last profile update timestamp	Database
Suggested API: GET /api/v1/users/me

Security consideration: The API should use the authenticated user's identity rather than trusting a customer-supplied user_id.

US-USER-002 – Update Customer Profile
User Story
As a customer, I want to update my profile so that my information remains current.

Definition of Ready (DoR)
Editable customer profile fields are identified.
Non-editable fields are identified.
Field-level validation rules are documented.
Email update and verification requirements are clarified.
Phone number validation requirements are defined.
Authentication and customer ownership rules are understood.
Profile update API request and response structures are defined.
Database update behavior is documented.
Audit requirements for profile changes are identified.
Definition of Done (DoD)
Customer profile update API is implemented.
Only permitted profile fields can be updated.
Pydantic validation is implemented.
Customer ownership is enforced.
Invalid field values are rejected.
Email changes follow the approved email verification policy.
Updated information is persisted successfully.
Sensitive fields cannot be modified through this API.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can update their permitted profile information.
A customer can update only their own profile.
The API accepts only the fields permitted by the profile update contract.
User ID, role, account status and password hash cannot be changed through the normal profile update API.
Invalid names and phone numbers are rejected according to configured validation rules.
An email address change must follow the configured email verification process.
If the submitted email is already associated with another account, the update is rejected.
Unchanged fields retain their existing values.
The updated_at timestamp changes after a successful update.
Invalid requests do not partially modify the profile.
A successful update returns the updated permitted profile information.
Required Field Names
Field Name	Purpose	Type / Source
first_name	Updated first name	Request
last_name	Updated last name	Request
phone_number	Updated contact number	Request
email	Updated email, if email changes are supported here	Conditional request
id	Customer identifier	Database
email_verified	Email verification status	Database
phone_verified	Phone verification status	Database
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/users/me

Important implementation rule: Use partial update behavior. The customer should not need to submit every profile field when updating one field.

US-USER-003 – Add Delivery Address
User Story
As a customer, I want to add delivery addresses so that I can receive orders at different locations.

Definition of Ready (DoR)
Address information requirements are documented.
Mandatory and optional address fields are identified.
Address validation rules are defined.
Customer-to-address relationship is understood.
Multiple-address support is confirmed.
Default address behavior is documented.
Address ownership rules are identified.
Address database table and relationship are designed.
Address creation API request and response structures are agreed.
Maximum number of saved addresses, if any, is defined.
Definition of Done (DoD)
Delivery address creation API is implemented.
Authenticated customer ownership is enforced.
Mandatory address fields are validated.
Address records are associated with the correct customer.
Default address behavior is handled according to the approved policy.
Address information is persisted successfully.
Invalid address data is rejected.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can add a delivery address.
The address is associated with the authenticated customer's account.
Mandatory address fields must be provided.
Invalid address information is rejected.
A customer can save multiple delivery addresses.
A customer cannot create an address under another customer's account.
If the customer marks the new address as default, the previous default address is handled according to the single-default-address rule.
If the customer has no existing address, the default-address policy is applied as configured.
Successfully created addresses are available for retrieval.
Address creation does not modify existing order address snapshots.
Required Field Names
Field Name	Purpose	Type / Source
address_type	Address category, such as HOME or WORK	Request
full_name	Recipient name	Request
phone_number	Recipient contact number	Request
address_line_1	Primary address line	Request
address_line_2	Additional address information	Optional request
landmark	Nearby landmark	Optional request
city	City	Request
state	State or region	Request
postal_code	PIN or postal code	Request
country_code	Country code	Request
is_default	Indicates default address	Request
id	Unique address identifier	Database-generated
user_id	Owner customer identifier	Database
created_at	Address creation timestamp	Database
updated_at	Last update timestamp	Database
Suggested API: POST /api/v1/users/me/addresses

Database relationship: One customer can have multiple saved addresses. Each address belongs to exactly one customer.

US-USER-004 – Update Delivery Address
User Story
As a customer, I want to update an address so that I can correct delivery information.

Definition of Ready (DoR)
Address update workflow is documented.
Editable address fields are identified.
Address ownership validation is defined.
Address identifier handling is agreed.
Field-level validation rules are documented.
Default address update behavior is understood.
Historical order snapshot protection is documented.
API request and response structures are finalized.
Database update behavior is identified.
Definition of Done (DoD)
Address update API is implemented.
Customer ownership validation is enforced.
Only permitted address fields can be updated.
Address validation is implemented.
Default address consistency is maintained.
Historical order snapshots remain unchanged.
Invalid updates are rejected without partial modifications.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can update their saved address.
Only addresses belonging to the authenticated customer can be updated.
A customer cannot update another customer's address by changing the address ID.
Mandatory fields are validated after the update.
Invalid address information is rejected.
Updating an address does not modify historical order delivery addresses.
If the address is the default address, its default status is preserved unless explicitly changed.
Updating the default status must maintain the single-default-address rule.
The updated_at timestamp changes after a successful update.
Invalid requests do not partially update address information.
Required Field Names
Field Name	Purpose	Type / Source
address_id	Address being updated	Path parameter
address_type	Address category	Optional request
full_name	Recipient name	Optional request
phone_number	Recipient contact number	Optional request
address_line_1	Primary address line	Optional request
address_line_2	Additional address information	Optional request
landmark	Nearby landmark	Optional request
city	City	Optional request
state	State or region	Optional request
postal_code	PIN or postal code	Optional request
country_code	Country code	Optional request
is_default	Default address flag	Optional request
user_id	Address owner	Database
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/users/me/addresses/{address_id}

Important business rule: A saved address and an order's delivery address snapshot are separate records. Updating the saved address must not update an already-created order.

US-USER-005 – Delete Delivery Address
User Story
As a customer, I want to delete an address so that I can remove outdated locations.

Definition of Ready (DoR)
Address deletion workflow is documented.
Address ownership validation is defined.
Physical deletion versus soft deletion policy is decided.
Default address deletion behavior is documented.
References to active orders are considered.
Historical order snapshot preservation is defined.
Address usage and database relationships are understood.
API response behavior for deleted or unavailable addresses is agreed.
Definition of Done (DoD)
Address deletion API is implemented.
Customer ownership validation is enforced.
The approved deletion strategy is implemented.
Addresses referenced by historical orders do not cause historical data loss.
Default address consistency is maintained.
Active-order address dependencies are handled according to business rules.
Appropriate responses are returned for missing or already deleted addresses.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can delete their saved address.
A customer can delete only addresses belonging to their account.
A customer cannot delete another customer's address.
Deleting a saved address must not delete or modify historical order address snapshots.
If the address is referenced by an active order, deletion behavior follows the approved active-order policy.
Deleting the default address must not leave inconsistent default-address information.
If the address does not exist, an appropriate response is returned.
Repeated deletion requests are handled safely.
Deleted addresses cannot be selected for future checkout.
Address deletion does not delete the customer account or historical orders.
Required Field Names
Field Name	Purpose	Type / Source
address_id	Address to delete	Path parameter
user_id	Address owner	Database
is_default	Indicates whether address is default	Database
deleted_at	Soft deletion timestamp, if soft deletion is selected	Database
is_deleted	Deletion status, if soft deletion is selected	Database
updated_at	Last update timestamp	Database
order_id	Related order identifier, for dependency checks	Related database record
Suggested API: DELETE /api/v1/users/me/addresses/{address_id}

Design recommendation: Prefer soft deletion or an equivalent archival strategy for saved addresses where historical or operational references require retention. Independently preserve immutable order address snapshots.

US-USER-006 – Set Default Delivery Address
User Story
As a customer, I want to set a default address so that checkout can use my preferred location.

Definition of Ready (DoR)
Default address behavior is documented.
Single-default-address-per-customer rule is defined.
Address ownership validation is identified.
Default address selection workflow is documented.
Existing default address update behavior is agreed.
Customer address database relationship is understood.
Concurrent update behavior is considered.
Checkout integration requirements are identified.
Definition of Done (DoD)
Default address API is implemented.
Customer ownership validation is enforced.
Only one address can be default per customer.
Previous default address is updated correctly.
Database constraints or transaction logic maintain consistency.
Deleted or unavailable addresses cannot become default.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can select one of their saved addresses as the default.
Only addresses belonging to that customer can be selected.
Setting a new default address removes the default status from the previous default address.
A customer cannot have more than one default address.
A deleted address cannot be selected as the default.
The default address is persisted successfully.
The update is handled transactionally so that inconsistent default states are avoided.
If the customer has no other address, the selected address becomes the default.
Default address information can be retrieved for checkout.
A failed operation does not leave multiple default addresses.
Required Field Names
Field Name	Purpose	Type / Source
address_id	Address to mark as default	Path parameter
user_id	Address owner	Database
is_default	Default address indicator	Database
previous_default_address_id	Previously selected default address	Internal
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/users/me/addresses/{address_id}/default

Database consideration: Use a transaction and, where appropriate, a partial unique index to ensure only one active default address per customer.

US-USER-007 – Validate Delivery Address Information
User Story
As a system, I want to validate delivery address information so that incomplete addresses are rejected.

Definition of Ready (DoR)
Mandatory address fields are identified.
Optional address fields are identified.
Postal code and PIN code validation rules are documented.
Country-specific validation requirements are considered.
Phone number validation requirements are defined.
Maximum field lengths are agreed.
Whitespace and invalid-character handling is documented.
Validation responsibilities between Pydantic and business services are understood.
Database constraints are identified where applicable.
Definition of Done (DoD)
Address request schemas include appropriate Pydantic validations.
Mandatory field validation is implemented.
Postal code validation is implemented according to supported country rules.
Phone number validation is implemented according to the agreed format.
Maximum field lengths are enforced.
Empty or whitespace-only mandatory values are rejected.
Appropriate validation errors are returned.
Database integrity rules are applied where appropriate.
Unit and integration tests cover valid and invalid address scenarios.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
Mandatory address fields must be provided.
Missing mandatory fields are rejected.
Empty or whitespace-only mandatory values are rejected.
Postal code or PIN code format is validated according to the selected country.
For Indian addresses, the configured PIN code validation must follow the approved Indian postal code format.
Phone number format is validated according to the agreed country-specific rules.
Field values exceeding configured maximum lengths are rejected.
Optional fields can be omitted.
Invalid address data does not get stored in PostgreSQL.
Validation failures return clear field-level error information.
Address validation is consistently applied during creation and update.
Required Field Names
Field Name	Purpose	Required
full_name	Recipient name	Yes
phone_number	Recipient contact number	Yes
address_line_1	Primary address	Yes
address_line_2	Additional address information	No
landmark	Nearby landmark	No
city	City	Yes
state	State or region	Yes
postal_code	Postal PIN code	Yes
country_code	Country identifier	Yes
address_type	HOME, WORK or other supported type	As configured
validation_errors	Field-level validation details	Error response
Implementation recommendation: Use Pydantic for request validation and business-level validation for rules involving saved addresses, ownership, default-address consistency and checkout eligibility.

US-USER-008 – Customer Account Deactivation
User Story
As a customer, I want to deactivate my account so that I can stop using the platform.

Definition of Ready (DoR)
Customer account deactivation workflow is documented.
Difference between deactivation and permanent deletion is clarified.
Account status transition rules are defined.
Effects on existing sessions are documented.
Restrictions on future purchases are defined.
Existing orders, payments, refunds and returns are considered.
Historical transaction retention requirements are documented.
Reactivation policy is clarified.
Customer confirmation and security requirements are identified.
API request and response structures are agreed.
Definition of Done (DoD)
Customer account deactivation API is implemented.
Authentication and account ownership are enforced.
Customer confirmation requirements are implemented if applicable.
Account status is updated successfully.
New purchases are restricted after deactivation.
Existing sessions are revoked or blocked according to the approved policy.
Historical orders and transaction records are preserved.
Existing returns, refunds and support obligations are handled according to business rules.
Deactivation timestamp and audit details are recorded.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authenticated customer can request deactivation of their own account.
A customer cannot deactivate another customer's account.
The system updates the account status to the approved deactivated state.
New purchases are restricted after deactivation.
Existing sessions are invalidated or denied access according to the configured policy.
Historical orders and payment records are not deleted.
Existing returns, refunds and other pending obligations remain available for authorized processing.
The deactivation timestamp is recorded.
The customer receives an appropriate confirmation response.
Reactivation, if supported, follows the approved reactivation workflow.
Repeated deactivation requests are handled safely.
Required Field Names
Field Name	Purpose	Type / Source
user_id	Customer account identifier	Database
account_status	ACTIVE, INACTIVE or other approved status	Database
deactivation_reason	Reason for deactivation, if collected	Optional request
deactivated_at	Account deactivation timestamp	Database
deactivated_by	Actor who initiated deactivation	Database/internal
confirmation	Customer confirmation, if required	Request
revoked_at	Session revocation timestamp	Related session database
updated_at	Last update timestamp	Database
Suggested API: POST /api/v1/users/me/deactivate

Important business rule: Account deactivation must not be treated as deleting historical orders, payments, refunds or audit records.

US-USER-009 – Administrator Views Customer Order History
User Story
As an administrator, I want to view customer order history so that I can assist with business operations.

Definition of Ready (DoR)
Administrator and staff access requirements are documented.
Required permissions for viewing customer order history are defined.
Customer-to-order database relationship is understood.
Order information permitted for administrative viewing is identified.
Pagination and filtering requirements are defined.
Sensitive customer information access restrictions are documented.
Order history API response structure is agreed.
Related EPIC-08 order management requirements are understood.
Audit logging requirements are identified.
Definition of Done (DoD)
Authorized customer order-history retrieval API is implemented.
Administrator or permitted staff authorization is enforced.
Customer and order relationship is correctly queried.
Pagination and filtering are implemented where required.
Only permitted order and customer information is returned.
Access attempts are handled and audited according to policy.
Unauthorized staff and customers cannot access restricted order history.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator can view a customer's order history.
Staff members can view customer order history only when granted the required permission.
Unauthorized users cannot access administrative order-history endpoints.
The API returns only orders associated with the requested customer.
Order history includes relevant information such as order number, order date, status and order total.
Order history supports pagination when the number of records is large.
Filtering by order status or date range can be supported according to the API contract.
Sensitive payment information is not exposed.
Customer order history remains available even if the customer account is deactivated.
Access to customer order history follows the platform's privacy and audit policies.
Required Field Names
Field Name	Purpose	Type / Source
customer_id	Customer whose history is requested	Path parameter
page	Requested page number	Query parameter
page_size	Number of records per page	Query parameter
status	Optional order status filter	Query parameter
start_date	Optional order date filter start	Query parameter
end_date	Optional order date filter end	Query parameter
order_id	Unique order identifier	Database
order_number	Customer-facing order reference	Database
order_date	Order creation timestamp	Database
order_status	Current order status	Database
total_amount	Order total	Database
currency	Currency code	Database
total_records	Total matching records	Response
total_pages	Total pages	Response
Suggested API: GET /api/v1/admin/customers/{customer_id}/orders

Security consideration: Do not return raw payment credentials, card numbers, CVV values or confidential payment-provider information.

US-USER-010 – Administrator Activates or Deactivates Customers
User Story
As an administrator, I want to activate or deactivate customers so that I can manage account status.

Definition of Ready (DoR)
Supported account statuses are documented.
Activation and deactivation business rules are defined.
Authorized administrator and staff permissions are identified.
Status transition rules are documented.
Effects on existing sessions are clarified.
Effects on future purchases and other protected operations are defined.
Customer notification requirements are identified.
Audit logging requirements are documented.
API request and response structures are agreed.
Definition of Done (DoD)
Customer account status management API is implemented.
Authorization checks are enforced.
Valid status transitions are implemented.
Account status is persisted successfully.
Session restrictions or revocation are applied according to policy.
Deactivated customers cannot perform restricted operations.
Status changes are recorded in audit history.
Appropriate error responses are implemented.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator can activate an eligible customer account.
An authorized administrator can deactivate an eligible customer account.
Only administrators or staff with the required permission can perform the action.
Customers cannot change their account status through administrative APIs.
Invalid status values are rejected.
Deactivated customers cannot log in or access restricted protected operations according to the authentication policy.
Existing sessions are handled according to the approved session-revocation policy.
Account status changes are recorded with the administrator identifier and timestamp.
The system preserves customer orders, payments and historical records.
The system returns an appropriate response after a successful status change.
Repeated status updates are handled safely.
If notifications are required by policy, the customer is notified through the configured notification workflow.
Required Field Names
Field Name	Purpose	Type / Source
customer_id	Customer whose status is being changed	Path parameter
account_status	New account status	Request
previous_status	Previous account status	Internal
status_reason	Reason for status change	Request, if required
changed_by	Administrator performing the action	Authentication context
changed_at	Status change timestamp	Database
deactivated_at	Deactivation timestamp	Database, conditional
activated_at	Activation timestamp	Database, conditional
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/admin/customers/{customer_id}/status

Security consideration: The backend must verify the administrator's permission for every status change. Hiding administrative actions in the frontend is not sufficient.

EPIC-02 – Cross-Story Development Rules
These rules apply to all 10 User Stories.

1. Common Definition of Ready Checklist
A User Story is ready for development when:

Business objective is understood.
Acceptance criteria are clear and testable.
Dependencies are identified.
Business rules are documented.
Required API behavior is understood.
Database impact is identified where applicable.
Required field names and validation rules are identified.
Error and security scenarios are documented.
Story is small enough to estimate and implement.
2. Common Definition of Done Checklist
A User Story is complete when:

Implementation is finished.
Code follows project conventions.
Required validation is implemented.
Unit and relevant integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
Acceptance criteria are verified.
3. EPIC-02 – Story Dependencies
Story ID	Dependencies / Related Stories	Reason
US-USER-001	EPIC-01 authentication	Profile retrieval requires authenticated customer identity
US-USER-002	US-USER-001, EPIC-01	Profile update requires an existing customer and authentication
US-USER-003	US-USER-007, database foundation	Address creation requires validation and address persistence
US-USER-004	US-USER-003, US-USER-007	Updating an address requires saved addresses and validation
US-USER-005	US-USER-003, EPIC-08	Address deletion requires address ownership and order dependency handling
US-USER-006	US-USER-003, US-USER-007	Default address selection requires saved, valid addresses
US-USER-007	Database foundation	Address validation must be consistent with the database contract
US-USER-008	EPIC-01, EPIC-08, EPIC-09	Deactivation affects authentication and must preserve order/payment history
US-USER-009	EPIC-01 authorization, EPIC-08	Administrative order history requires permissions and order data
US-USER-010	EPIC-01 authorization	Account status management requires administrator permissions
4. Important Business and Technical Rules
A. Customer ownership
Every customer profile and saved address belongs to a specific user.
Customers must access only their own profile and addresses.
Backend authorization must not rely on a customer-supplied owner ID.
All customer-specific database queries must apply ownership restrictions.
B. Address management
One customer can have multiple saved addresses.
A customer can have only one default saved address at a time.
A deleted address cannot be selected for future checkout.
Address changes must not modify historical order delivery snapshots.
Address ownership must be checked during read, update, delete and default selection operations.
C. Historical order preservation
When an order is created, the delivery address used for that order must be captured as an order-specific snapshot.

Suggested order snapshot fields:

Field Name	Purpose
recipient_name	Name of the delivery recipient at order time
recipient_phone	Contact number at order time
address_line_1	Primary delivery address
address_line_2	Additional address information
landmark	Delivery landmark
city	Delivery city
state	Delivery state
postal_code	Delivery PIN code
country_code	Delivery country
These values must remain unchanged when a customer later edits or deletes their saved address.

D. Account deactivation
Deactivation is different from permanent deletion.
Deactivated customers cannot make new purchases.
Existing orders and payments must remain available.
Pending returns, refunds and support obligations must not be lost.
Session handling must follow the approved authentication policy.
E. Administrator access
Only authorized administrators or staff can view customer order history.
Only authorized administrators or staff can activate or deactivate customers.
Administrative access must be enforced by the backend.
Sensitive customer and payment information must be protected.
Administrative changes should be auditable.
5. Suggested API Endpoint Summary
Story ID	Method	Suggested Endpoint
US-USER-001	GET	/api/v1/users/me
US-USER-002	PATCH	/api/v1/users/me
US-USER-003	POST	/api/v1/users/me/addresses
US-USER-004	PATCH	/api/v1/users/me/addresses/{address_id}
US-USER-005	DELETE	/api/v1/users/me/addresses/{address_id}
US-USER-006	PATCH	/api/v1/users/me/addresses/{address_id}/default
US-USER-007	Validation	Applied to address creation and update
US-USER-008	POST	/api/v1/users/me/deactivate
US-USER-009	GET	/api/v1/admin/customers/{customer_id}/orders
US-USER-010	PATCH	/api/v1/admin/customers/{customer_id}/status
These are proposed API contracts and may be refined during API design.

6. Epic Review Status
Item	Status
Epic ID	EPIC-02
Epic Name	User and Address Management
Epic Priority	P0 – Critical
Total User Stories	10
Detailed DoR	Prepared
Detailed DoD	Prepared
Acceptance Criteria	Prepared
Required Field Names	Proposed
API Endpoints	Proposed
Implementation Status	Not Started
Review Status	Approved User Story Baseline – Microservices Aligned
Baseline note: User-story IDs, intent and acceptance criteria are approved and locked. Suggested field names, endpoints and technical details are implementation guidance; unresolved business policies must be confirmed before the affected behavior is implemented.




⋮⋮⋮⋮
