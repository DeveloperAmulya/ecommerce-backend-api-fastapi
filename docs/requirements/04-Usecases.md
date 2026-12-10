
























Use Case Specification Document
Document ID: EC-UC-001
Project: E-Commerce Backend API (EC-001)
Version: 1.1 – Revised Draft for Review
Business Model: Single Vendor
Architecture: Microservices (13 business services)
Currency: INR

1. Purpose
This document describes the interactions between users, external systems, and the E-Commerce Backend API.

It defines the major use cases, actors, preconditions, main success flows, alternative flows, postconditions, and business rules.

This document supports:

Functional requirement analysis.
System design.
API design.
Database design.
Test case preparation.
Requirements Traceability Matrix (RTM).
Project implementation and validation.
Use cases describe end-to-end system behaviour. They do not replace the approved user stories or their acceptance criteria.

2. Project Overview
The E-Commerce Backend API is a single-vendor online shopping platform.

Customers can register, log in, browse products, manage shopping carts, maintain wishlists, place orders, make payments, and request returns.

Administrators can manage products, categories, inventory, coupons, orders, customers, reviews, and reports.

The backend will be implemented as 13 FastAPI business microservices using Python, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, Psycopg 3 and Alembic. An API Gateway provides the external API entry point. Each service owns its logical database and communicates with other services through protected APIs.

A Django-based internal administration portal will consume protected APIs through the API Gateway and will not access service databases directly.

Razorpay Test Mode will be used for the initial payment demonstration.

2.1 Microservices Interaction Rules
Each use case is executed by the service that owns the relevant business capability.
A service must not read or write another service's database directly.
Cross-service information is obtained through authenticated service APIs.
The API Gateway routes client and Django Admin Portal requests to the owning service; it does not own business rules or business data.
The initial local environment may run 13 logical service databases on one PostgreSQL server/container, with separate credentials and privileges.
Initial service-to-service communication uses REST/HTTP. Critical distributed workflows must persist their state and support idempotent recovery or compensating actions.
Correlation IDs shall be propagated across service calls for troubleshooting.
3. Actors
3.1 Guest
A guest is an unauthenticated visitor.

Responsibilities:

Browse published products.
View product details.
Browse categories.
Search products.
View publicly available product information.
A guest must authenticate before accessing protected shopping and checkout operations.

3.2 Customer
A customer is a registered user of the application.

Responsibilities:

Register and log in.
Manage profile information.
Manage delivery addresses.
Browse and search products.
Manage shopping cart.
Manage wishlist.
Apply eligible coupons.
Place orders.
Make payments.
View order and payment history.
Submit product reviews.
Request eligible returns.
3.3 Staff
Staff members perform authorized operational activities.

Responsibilities may include:

View assigned operational information.
Manage permitted order operations.
Review return requests.
View inventory information.
Perform authorized administrative tasks.
Staff access shall be restricted according to assigned permissions.

3.4 Administrator
An administrator manages the business operations of the single-vendor platform.

Responsibilities:

Manage customers.
Manage products.
Manage categories.
Manage inventory.
Manage coupons.
Manage orders.
Review and moderate product reviews.
Approve eligible refund requests.
View dashboards and reports.
Review audit records.
Perform authorized reconciliation operations.
3.5 System
The system represents backend application processes and scheduled jobs.

Responsibilities:

Validate requests.
Execute business rules.
Reserve inventory.
Calculate order totals.
Update order and payment states.
Process verified webhooks.
Execute payment reconciliation.
Send notifications.
Maintain audit records.
3.6 Razorpay
Razorpay is the external payment provider.

Responsibilities:

Create provider-side payment orders through the integration.
Display the supported payment checkout.
Process test-mode card payments.
Return payment-related information.
Send configured webhook events.
Process authorized refund requests.
Only Razorpay Test Mode is in scope for the initial local demonstration.

3.7 Email Test Service
The email test service is an external integration used to verify notification workflows.

Responsibilities:

Receive test email requests.
Support verification of notification content and delivery behaviour.
Avoid sending unintended production emails during local development.
3.8 Developer
The developer is responsible for implementation and local verification.

Responsibilities:

Run the application.
Execute automated tests.
Run database migrations.
Verify Docker configuration.
Review application logs.
Validate CI pipeline results.
3.9 Jenkins
Jenkins represents the CI automation system.

Responsibilities:

Execute configured build stages.
Run automated tests.
Report pipeline results.
Support repeatable validation of code changes.
3.10 Business Service Ownership
Business service	Use-case responsibility
Authentication Service	UC-001 to UC-005 authentication and token lifecycle
User Service	UC-006 and customer profile/address data in UC-007
Catalog Service	UC-008 to UC-010 product and category catalogue
Inventory Service	UC-011 and UC-012 stock and reservation operations
Cart Service	UC-013 cart lifecycle
Wishlist Service	UC-014 wishlist lifecycle
Order Service	UC-015 and UC-021 checkout/order lifecycle
Payment Service	UC-016 to UC-018 payment, refund and reconciliation
Promotion Service	UC-019 coupon eligibility and redemption
Review Service	UC-020 review and rating lifecycle
Return Service	UC-022 return lifecycle
Notification Service	Notifications triggered by relevant use cases
Shared infrastructure	API Gateway, Docker Compose, Jenkins and operational checks; these are not business services
Category management is part of Catalog Service. Admin reporting is initially supported by protected service APIs consumed by Django Admin Portal; no separate Reporting Service is required for the initial demo.

4. Use Case Catalogue
The following use cases describe the major application workflows.

Authentication and Authorization
UC-001: Register Customer
UC-002: Login
UC-003: Refresh Access Token
UC-004: Logout
UC-005: Recover Password
User and Address Management
UC-006: Manage Customer Profile and Address
UC-007: Manage Customer Account Status
Product and Category Management
UC-008: Manage Product Catalogue
UC-009: Browse and Search Products
UC-010: Manage Categories
Inventory Management
UC-011: Adjust and Monitor Inventory
UC-012: Reserve Stock at Checkout
Shopping Features
UC-013: Manage Shopping Cart
UC-014: Manage Wishlist
Order and Payment Management
UC-015: Checkout and Place Order
UC-016: Pay for Order Using Razorpay Sandbox
UC-017: View Payment History and Status
UC-018: Approve and Process Refund
Coupons and Reviews
UC-019: Apply Coupon
UC-020: Submit and Moderate Product Review
Order Operations and Returns
UC-021: Manage Orders and Tracking
UC-022: Request and Review Return
Administration and System Operations
UC-023: View Admin Dashboard and Reports
UC-024: Review Audit Logs
UC-025: Run Payment Reconciliation
UC-026: Run Local Application and CI Checks
5. Detailed Use Case Specifications
UC-001: Register Customer
Primary Actor: Customer

Goal: Create a new customer account.

Preconditions:

The customer is not already registered with the same email address.
The registration endpoint is available.
Main Success Flow:

Customer opens the registration functionality.
Customer enters name, email, phone number, and password.
System validates the required fields.
System checks whether the email address is already registered.
System securely hashes the password.
System creates the customer account.
System stores the customer information.
System returns a registration success response.
Alternative Flows:

If required fields are missing, the system returns validation errors.
If the email address already exists, registration is rejected.
If the password does not satisfy configured validation rules, the system rejects the request.
If a database operation fails, the system returns an appropriate error response.
Postconditions:

A customer account is created successfully.
The password is stored as a secure hash.
The customer can proceed to login.
UC-002: Login
Primary Actor: Customer, Staff, or Administrator

Goal: Authenticate an existing user.

Preconditions:

The user account exists.
The account is permitted to authenticate.
The login endpoint is available.
Main Success Flow:

User submits email and password.
System validates the request.
System retrieves the account information.
System verifies the password.
System checks the account status.
System validates the user's assigned role.
System generates the required authentication tokens.
System returns the authentication response.
Alternative Flows:

If the email or password is incorrect, authentication fails.
If the account is inactive or blocked, access is rejected.
If the request is invalid, validation errors are returned.
If authentication services fail, an appropriate error response is returned.
Postconditions:

An authenticated user receives valid tokens.
User permissions are determined by the assigned role.
UC-003: Refresh Access Token
Primary Actor: Authenticated User

Goal: Obtain a new access token using a valid refresh token.

Preconditions:

The user has a valid refresh token.
The refresh token has not expired or been revoked.
Main Success Flow:

User submits the refresh token.
System validates the token signature.
System checks token expiration and required claims.
System verifies that the token has not been revoked.
System generates a new access token according to the configured token policy.
System returns the new authentication response.
Alternative Flows:

If the token is expired, the request is rejected.
If the token is invalid, the request is rejected.
If the token has been revoked, the request is rejected.
Postconditions:

A valid access token is issued.
Invalid or revoked tokens cannot be used to obtain access.
UC-004: Logout
Primary Actor: Authenticated User

Goal: End the user's authenticated session according to the token management policy.

Preconditions:

The user is authenticated.
Main Success Flow:

User submits a logout request.
System validates the user's authentication.
System invalidates or revokes the relevant refresh token or session record according to the implemented token policy.
System returns a logout success response.
Alternative Flows:

If the token is invalid, the system returns an appropriate authentication error.
If the session is already invalidated, the system handles the request according to the logout policy.
Postconditions:

The relevant refresh session cannot be used again.
The user must authenticate again to obtain a new session.
UC-005: Recover Password
Primary Actor: Customer, Staff, or Administrator

Goal: Allow a user to recover access by resetting their password.

Preconditions:

The user account exists.
The password recovery functionality is available.
The notification integration is configured for the environment.
Main Success Flow:

User submits the registered email address.
System validates the request.
System creates a secure, time-limited password-reset token.
System initiates a password-reset notification.
User opens the reset link.
User submits a new password.
System validates the reset token.
System validates the new password.
System securely hashes the new password.
System updates the password.
System invalidates the reset token.
System returns a password-reset success response.
Alternative Flows:

If the reset token is expired, the operation is rejected.
If the token is invalid or already used, the operation is rejected.
If the new password is invalid, validation errors are returned.
If notification delivery fails, the system handles the failure without exposing account-sensitive information.
Postconditions:

The password is updated securely.
The reset token cannot be reused.
UC-006: Manage Customer Profile and Address
Primary Actor: Customer

Goal: View and update profile information and delivery addresses.

Preconditions:

Customer is authenticated.
Main Success Flow:

Customer requests profile information.
System verifies authentication and resource ownership.
System returns the customer's profile.
Customer submits profile updates.
System validates the submitted information.
System updates the profile.
Customer can add or update a delivery address.
System validates address fields.
System stores the address against the authenticated customer.
System returns the updated information.
Alternative Flows:

If the customer attempts to access another user's profile, access is denied.
If the submitted information is invalid, validation errors are returned.
If an address does not satisfy required validation, it is rejected.
Postconditions:

The customer's permitted profile and address information is updated.
Customer data remains associated with the correct account.
UC-007: Manage Customer Account Status
Primary Actor: Administrator

Goal: Manage customer account status through authorized administrative operations.

Preconditions:

Administrator is authenticated.
Administrator has the required permissions.
The target customer account exists.
Main Success Flow:

Administrator searches for a customer.
System retrieves the permitted customer information.
Administrator selects an account-status operation.
System validates administrator permissions.
System validates the requested status transition.
System updates the customer account status.
System records the administrative action.
System returns the result.
Alternative Flows:

If the administrator lacks permission, the operation is rejected.
If the customer does not exist, the system returns a not-found response.
If the requested status transition is invalid, the operation is rejected.
Postconditions:

Customer account status is updated only through an authorized operation.
The administrative action is auditable.
UC-008: Manage Product Catalogue
Primary Actor: Administrator

Goal: Create, update, publish, unpublish, and manage product information.

Preconditions:

Administrator is authenticated.
Administrator has product-management permissions.
Main Success Flow:

Administrator opens product management.
Administrator chooses to create or update a product.
Administrator submits product details.
System validates product information.
System verifies the associated category.
System validates applicable price and product attributes.
System stores the product information.
Administrator may publish or unpublish the product.
System updates the product status.
System records the relevant administrative action.
Alternative Flows:

If required fields are missing, validation fails.
If the selected category is invalid, the product operation is rejected.
If the administrator lacks permission, access is denied.
If product data violates business constraints, the operation is rejected.
Postconditions:

Product information is created or updated.
Product visibility follows its publication status.
Changes are auditable.
UC-009: Browse and Search Products
Primary Actor: Customer or Guest

Goal: Discover products available in the catalogue.

Preconditions:

The catalogue API is available.
Public product visibility rules are configured.
Main Success Flow:

Customer or guest opens the product catalogue.
System retrieves published products.
User applies search criteria or filters.
System validates search and filter parameters.
System retrieves matching products.
System applies sorting and pagination.
System returns the product list.
User opens a product.
System returns the permitted product details.
Alternative Flows:

If no products match, the system returns an empty result.
If pagination parameters are invalid, validation errors are returned.
Unpublished products are not exposed through public catalogue operations.
Postconditions:

User can view permitted product information.
No protected administrative information is exposed.
UC-010: Manage Categories
Primary Actor: Administrator

Goal: Create and manage product categories.

Preconditions:

Administrator is authenticated.
Administrator has category-management permissions.
Main Success Flow:

Administrator opens category management.
Administrator creates or selects a category.
Administrator submits category information.
System validates the category details.
System validates any parent-category relationship.
System stores the category.
Administrator may update the category status.
System returns the updated category information.
Alternative Flows:

If the category name violates uniqueness rules, the request is rejected.
If the parent category is invalid, the request is rejected.
If an operation conflicts with existing product relationships, the system follows the approved category-deletion policy.
If the administrator lacks permission, access is denied.
Postconditions:

Category information is maintained.
Product-category relationships remain consistent.
UC-011: Adjust and Monitor Inventory
Primary Actor: Administrator or Authorized Staff

Goal: Maintain stock information and monitor inventory.

Preconditions:

User is authenticated.
User has inventory permissions.
The product exists.
Main Success Flow:

Administrator or staff opens inventory management.
System retrieves current stock information.
User selects a product.
User submits an authorized stock adjustment.
System validates the adjustment.
System applies the stock change.
System records the inventory movement.
System returns the updated stock information.
Alternative Flows:

If the product does not exist, the request is rejected.
If the adjustment would violate inventory constraints, it is rejected.
If the user lacks permission, access is denied.
If concurrent inventory changes occur, the system protects stock consistency.
Postconditions:

Inventory quantity is updated correctly.
Inventory movement history is maintained.
UC-012: Reserve Stock at Checkout
Primary Actor: Customer and System

Goal: Reserve available stock for an order during checkout.

Preconditions:

Customer is authenticated.
Customer has a valid cart.
Products exist and are eligible for purchase.
Inventory is available.
Main Success Flow:

Customer starts checkout.
System retrieves cart items.
System validates product availability.
System checks available inventory.
System reserves the required stock using a concurrency-safe operation.
System associates the reservation with the checkout/order workflow.
System continues the order-creation process.
Alternative Flows:

If stock is insufficient, checkout is rejected or the affected items are reported.
If the reservation operation fails, the transaction is rolled back as appropriate.
If another checkout consumes the available stock first, the system returns an availability error.
If payment remains uncertain, the system shall not release stock merely because a browser checkout was closed.
Postconditions:

Required stock is reserved according to the inventory policy.
Inventory consistency is maintained.
Reservation expiry and release follow the approved order and payment rules.
UC-013: Manage Shopping Cart
Primary Actor: Customer

Goal: Add, view, update, and remove products from the shopping cart.

Preconditions:

Customer is authenticated.
Products are available in the catalogue.
Main Success Flow:

Customer selects a product.
Customer adds the product to the cart.
System validates the product and requested quantity.
System checks applicable product and availability rules.
System creates or updates the cart item.
Customer views the cart.
System retrieves cart items and current permitted pricing information.
Customer changes quantity or removes an item.
System validates the change.
System updates the cart.
System returns the latest cart details.
Alternative Flows:

If a product is unavailable, the system rejects the addition.
If the requested quantity is invalid, validation fails.
If the product becomes unavailable after being added, the cart reflects the applicable availability state.
If the customer attempts to access another user's cart, access is denied.
Postconditions:

Cart contents reflect the customer's latest valid changes.
The cart remains associated with the authenticated customer.
UC-014: Manage Wishlist
Primary Actor: Customer

Goal: Add products to and remove products from a personal wishlist.

Preconditions:

Customer is authenticated.
The product exists.
Main Success Flow:

Customer opens a product.
Customer selects the wishlist action.
System validates the product.
System checks whether the product is already in the wishlist.
System adds the product if it is not already present.
System returns the updated wishlist.
Customer may remove the product.
System validates ownership and updates the wishlist.
Alternative Flows:

If the product does not exist, the request is rejected.
If the product is already in the wishlist, the system follows the duplicate-handling policy.
If the customer attempts to access another user's wishlist, access is denied.
Postconditions:

Wishlist contents are updated.
Wishlist ownership is maintained.
UC-015: Checkout and Place Order
Primary Actor: Customer and System

Goal: Convert a valid shopping cart into an order.

Preconditions:

Customer is authenticated.
Cart contains eligible items.
A valid delivery address is available.
Products are available for purchase.
Checkout business rules are configured.
Main Success Flow:

Customer initiates checkout.
System retrieves the customer's cart.
System validates the cart items.
System validates product availability.
System validates the selected delivery address.
System retrieves authoritative product prices.
System calculates item subtotals.
System calculates applicable discounts.
System calculates GST according to the configured tax rules.
System calculates shipping charges according to the configured shipping rules.
System calculates the final payable amount.
System reserves the required inventory.
System creates the internal order in the pending-payment state.
System stores order items and price snapshots.
System returns the order details and payment initiation information.
Alternative Flows:

If the cart is empty, checkout is rejected.
If a product is unavailable, checkout is rejected or the affected item is reported.
If the delivery address is invalid, checkout is rejected.
If coupon validation fails, the coupon is not applied.
If inventory reservation fails, the order-creation transaction is rolled back as appropriate.
If pricing changes before order creation, the system uses the authoritative current price and returns the recalculated total for confirmation according to the checkout policy.
Postconditions:

A pending-payment order is created.
Order items and price snapshots are stored.
Required inventory is reserved according to the reservation policy.
The order is not confirmed merely because it was created.
UC-016: Pay for Order Using Razorpay Sandbox
Primary Actor: Customer, System, and Razorpay

Goal: Complete payment for an order using Razorpay Test Mode.

Preconditions:

Customer is authenticated.
A valid pending-payment order exists.
The payment window is active.
Razorpay Test Mode integration is configured.
Only supported payment methods are enabled: Credit Card and Debit Card.
Main Success Flow:

Customer selects the payment option.
Backend validates order ownership and order status.
Backend verifies the authoritative payable amount and INR currency.
Backend checks the payment-attempt limit.
Backend creates a Razorpay order through the provider integration.
Backend stores the payment attempt and provider reference.
System returns the required checkout information.
Customer completes the test-mode checkout.
Razorpay processes the test payment.
Backend verifies the payment signature.
Backend retrieves or verifies the authoritative provider payment status.
Backend confirms that the payment is captured.
Backend updates the internal payment state to CAPTURED.
Backend confirms the order according to the approved order lifecycle.
System initiates the appropriate notification.
Alternative Flows:

If payment fails, the payment attempt is recorded as failed.
If checkout is closed, the system verifies the actual provider status instead of automatically marking payment failed.
If the provider response is uncertain, the payment is marked UNKNOWN until verified.
If the payment window expires, a later successful payment is handled under the automatic-refund policy.
If more than one payment is captured for the same order, additional successful captures are automatically refunded.
If the maximum of three payment attempts is reached, further attempts are rejected according to the application policy.
If the provider is unavailable, the system records the appropriate failure or uncertain state and supports reconciliation.
If a webhook is duplicated, it is processed idempotently.
Postconditions:

A successful captured payment is recorded.
The order is confirmed only after backend verification of captured payment.
Payment and order statuses remain separate.
Sensitive card data is not stored by the application.
The initial implementation uses test mode and does not process real-money transactions.
UC-017: View Payment History and Status
Primary Actor: Customer or Administrator

Goal: Retrieve payment information and payment status.

Preconditions:

Customer is authenticated for customer-facing operations.
Administrator is authenticated and authorized for administrative operations.
The payment record exists.
Main Success Flow:

User requests payment details or payment history.
System validates authentication and permissions.
System verifies customer ownership where applicable.
System retrieves the permitted payment records.
System returns payment status, amount, currency, and safe provider metadata.
System returns related refund information where permitted.
Alternative Flows:

If the payment does not exist, a not-found response is returned.
If the customer attempts to access another customer's payment, access is denied.
If the user lacks administrative permissions, access is denied.
Postconditions:

Only authorized payment information is returned.
Sensitive card information is never exposed.
UC-018: Approve and Process Refund
Primary Actor: Administrator, System, and Razorpay

Goal: Process an authorized refund request.

Preconditions:

A captured payment exists.
The refund request is valid.
Administrator has refund approval permission.
The payment provider is available for the relevant operation.
Main Success Flow:

Administrator reviews the refund request.
System retrieves the related order and captured payment.
System validates refund eligibility.
System calculates the refundable amount.
System checks previous successful and processing refunds.
Administrator approves the refund.
Backend creates the provider refund request.
System stores the refund record and provider reference.
System verifies the provider response or subsequent webhook.
System updates the refund status.
System records the refund audit event.
System initiates the refund notification.
Alternative Flows:

If the payment is not captured, the refund request is rejected.
If the administrator lacks permission, the operation is rejected.
If the refund amount exceeds the remaining refundable amount, it is rejected.
If the provider outcome is uncertain, the refund remains in an UNKNOWN or appropriate pending state until verified.
If a refund request is duplicated, idempotency prevents duplicate processing.
Partial refunds require a meaningful reason and authorized administrator approval.
Automatic Refund Cases:

The system may initiate automatic full refunds without customer-requested administrator approval for:

Successful payment received after the payment window has expired.
Additional successful captures for an order that already has a captured payment.
Postconditions:

Refund status is recorded.
The total successful refunds cannot exceed the captured amount.
Refund activity is auditable.
The customer receives an appropriate notification after the relevant refund event.
Important Business Rule:

The customer-facing estimate is two business days after successful refund initiation. This is an estimate, not a guarantee of the date on which the customer's bank or card issuer will credit the funds.

UC-019: Apply Coupon
Primary Actor: Customer and System

Goal: Apply an eligible coupon to a shopping cart or checkout.

Preconditions:

Customer is authenticated.
Cart contains eligible items.
Coupon exists and is active.
Coupon rules are configured.
Main Success Flow:

Customer enters a coupon code.
System retrieves the coupon.
System validates coupon status.
System checks validity dates.
System checks usage limits.
System checks applicable products or categories.
System checks minimum order requirements.
System calculates the eligible discount.
System updates the checkout calculation.
System returns the revised order summary.
Alternative Flows:

If the coupon does not exist, it is rejected.
If the coupon is expired or inactive, it is rejected.
If the customer is not eligible, it is rejected.
If the usage limit is reached, it is rejected.
If concurrent coupon usage occurs, the system protects usage-limit consistency.
Postconditions:

An eligible coupon is applied.
The discount is calculated according to coupon rules.
Final pricing is recalculated by the backend.
UC-020: Submit and Moderate Product Review
Primary Actor: Customer and Administrator

Goal: Allow customers to submit product reviews and administrators to moderate them.

Preconditions:

Customer is authenticated to submit a review.
Product exists.
Review eligibility rules are satisfied.
Administrator is authorized for moderation.
Main Success Flow:

Customer opens the purchased product.
Customer selects the review option.
Customer submits rating and review content.
System validates the rating and content.
System checks review eligibility.
System stores the review according to its initial status.
Administrator opens review moderation.
Administrator reviews the submitted content.
Administrator approves or rejects the review according to policy.
System updates the review status.
Approved reviews become visible according to publication rules.
Alternative Flows:

If the rating is outside the allowed range, the request is rejected.
If the customer is not eligible to review, the request is rejected.
If duplicate-review rules are violated, the request is rejected or handled according to the approved policy.
If an administrator lacks moderation permission, access is denied.
Postconditions:

Review information is stored.
Review visibility follows moderation rules.
Moderation actions are auditable.
UC-021: Manage Orders and Tracking
Primary Actor: Staff, Administrator, or Customer

Goal: View orders and manage permitted order lifecycle operations.

Preconditions:

Customer is authenticated for customer-facing operations.
Staff or administrator is authenticated and authorized for operational actions.
The order exists.
Main Success Flow:

Customer requests their order history or order details.
System verifies customer ownership.
System returns permitted order information.
Authorized staff or administrator retrieves an order.
Staff or administrator performs a permitted order operation.
System validates the current order status.
System validates the requested status transition.
System updates the order.
System records the relevant status change.
System initiates the appropriate notification where configured.
Alternative Flows:

If the order does not exist, a not-found response is returned.
If the customer does not own the order, access is denied.
If the requested status transition is invalid, it is rejected.
If the staff member lacks permission, the operation is rejected.
Postconditions:

Order information is available to authorized users.
Valid order transitions are recorded.
Order history remains traceable.
UC-022: Request and Review Return
Primary Actor: Customer, Staff, or Administrator

Goal: Allow a customer to request a return and authorized staff to review it.

Preconditions:

Customer is authenticated.
The order exists and belongs to the customer.
The order and item satisfy the configured return eligibility rules.
The return request is within the configured return window.
Main Success Flow:

Customer opens an eligible order.
Customer selects an item for return.
Customer submits the return reason and required details.
System verifies order ownership.
System checks return eligibility.
System creates the return request.
Authorized staff or administrator reviews the request.
Staff or administrator approves or rejects the request.
System updates the return status.
System records the decision.
If approved, the return and refund workflows continue according to policy.
Alternative Flows:

If the return window has expired, the request is rejected.
If the item is not eligible, the request is rejected.
If the order does not belong to the customer, access is denied.
If the reviewer lacks permission, the operation is rejected.
Postconditions:

Return request status is stored.
Review decisions are auditable.
Approved returns can proceed to the applicable refund workflow.
Open Configuration:

The exact return-window duration remains to be finalized. The current project policy is that all products are eligible within a fixed configured return window.

UC-023: View Admin Dashboard and Reports
Primary Actor: Administrator

Goal: View business summaries and operational reports.

Preconditions:

Administrator is authenticated.
Administrator has dashboard and reporting permissions.
Main Success Flow:

Administrator opens the dashboard.
System validates permissions.
System retrieves the required business information.
System calculates or retrieves the permitted summary metrics.
System returns dashboard information.
Administrator selects a report.
System validates report filters.
System retrieves the relevant data.
System returns the report results.
Alternative Flows:

If the administrator lacks permission, access is denied.
If report filters are invalid, validation errors are returned.
If no records match the filters, an empty result is returned.
If reporting data retrieval fails, an appropriate error response is returned.
Postconditions:

Authorized administrators can view the permitted dashboard and reports.
Report access follows role and permission policies.
UC-024: Review Audit Logs
Primary Actor: Administrator

Goal: Review recorded security and business activity.

Preconditions:

Administrator is authenticated.
Administrator has audit-log access permission.
Main Success Flow:

Administrator opens audit-log functionality.
System validates permissions.
Administrator provides search or filter criteria.
System validates the filters.
System retrieves matching audit records.
System returns permitted audit information.
Administrator reviews the records.
Alternative Flows:

If the administrator lacks permission, access is denied.
If filters are invalid, validation errors are returned.
If no matching records exist, an empty result is returned.
Postconditions:

Authorized audit information is available.
Audit records remain protected against unauthorized modification.
Sensitive secrets are not exposed in audit output.
UC-025: Run Payment Reconciliation
Primary Actor: System or Authorized Administrator

Goal: Compare internal payment records with Razorpay provider records and identify inconsistencies.

Preconditions:

Razorpay Test Mode integration is configured.
Reconciliation functionality is available.
The initiating administrator has permission if manually triggered.
Main Success Flow:

Scheduled system process or authorized administrator starts reconciliation.
System identifies unresolved payment records.
System retrieves the relevant provider payment information.
System compares internal and provider states.
System identifies matching records.
System identifies mismatches and unresolved outcomes.
System records reconciliation results.
System applies only valid, verified state transitions.
System records reconciliation audit information.
System makes the reconciliation summary available to authorized administrators.
Alternative Flows:

If the provider is unavailable, affected records remain unresolved.
If provider information is incomplete, the record is marked for further verification.
If a payment is confirmed as successful after the allowed payment window, the automatic-refund policy is applied.
If an additional successful capture is identified, the automatic-refund policy is applied.
If a record is already reconciled, repeated processing must not create duplicate financial effects.
Postconditions:

Reconciliation results are stored.
Unresolved records remain identifiable.
Payment states are updated only using verified information.
Reconciliation operations are idempotent and auditable.
Reconciliation Frequency:

The project payment policy specifies reconciliation every 15 minutes for unresolved PENDING, AUTHORIZED, and UNKNOWN payment records.

UC-026: Run Local Application and CI Checks
Primary Actor: Developer and Jenkins

Goal: Verify that the application can be built, tested, and executed in the local development environment.

Preconditions:

Source code is available in the Git repository.
Required environment configuration is available.
Required dependencies are installed or available through Docker.
PostgreSQL and other required local services are configured.
Main Success Flow:

Developer checks out the project source code.
Developer configures the local environment.
Developer starts required services using Docker Compose.
Developer applies database migrations.
Developer starts the FastAPI application.
Developer verifies application health.
Developer executes automated tests.
Jenkins checks out the configured source revision.
Jenkins executes the configured build and test stages.
Jenkins reports pipeline results.
Developer reviews failures and fixes identified issues.
Alternative Flows:

If dependencies are missing, the build fails with an appropriate error.
If database migrations fail, application validation is blocked until the issue is resolved.
If automated tests fail, the pipeline reports failure.
If Docker services fail to start, local environment validation is incomplete.
Postconditions:

Build and test results are available.
Application readiness is verified for the local environment.
Failures are documented for correction.
Initial Delivery Boundary:

The initial project delivery is local development, testing, demonstration, and lead approval on December 31, 2026.

Production hosting and live payment processing are outside the initial delivery boundary. The initial goal is a complete local-development demonstration and project-lead review on 31 December 2026.

6. Cross-Use-Case Business Rules
The following rules apply across multiple use cases.

6.1 Authentication and Access Control
Protected operations require authentication.
Authorization shall be checked independently of authentication.
Customer resources shall be protected by ownership validation.
Administrative operations shall require appropriate permissions.
Sensitive operations shall be auditable.
6.2 Product and Inventory
Only products permitted by publication rules shall be visible in the public catalogue.
Product prices shall be determined by the backend.
Inventory updates shall be concurrency-safe.
Stock shall not become negative.
Inventory reservations shall follow the approved order and payment lifecycle.
6.3 Cart and Checkout
Checkout requires authentication.
Backend pricing shall be authoritative.
Cart totals shall be recalculated during checkout.
GST shall be calculated according to configured tax rules.
Shipping charges shall follow configured shipping rules.
Coupon eligibility shall be validated by the backend.
6.4 Orders
Order creation shall not automatically mean order confirmation.
Orders shall follow the approved order lifecycle.
Customer cancellation is permitted before dispatch according to the project policy.
Order status transitions shall be validated.
6.5 Payments
Razorpay shall be the payment provider for Version 1.
Only Credit Card and Debit Card payment methods are in scope for Version 1.
Payment currency shall be INR.
Razorpay Test Mode shall be used for the initial local demonstration.
The maximum number of payment attempts per internal order is three.
The payment completion window is 15 minutes from internal order creation.
Only one captured payment shall be applied to an order.
Additional successful captures shall be automatically refunded.
Late successful payments after expiry shall be automatically refunded.
Customer-requested refunds require authorized administrator approval.
Partial refunds require a meaningful reason and authorized administrator approval.
Backend verification of captured payment is required before order confirmation.
Webhook signatures shall be verified.
Duplicate webhook events shall be handled idempotently.
Payment and order statuses shall be maintained separately.
Card numbers, CVV, PIN, and OTP shall never be stored.
Uncertain payment outcomes shall be reconciled before unsafe retry or release actions.
6.6 Returns and Refunds
Return eligibility shall follow the configured return window.
Return requests shall be associated with the correct order and customer.
Refunds shall not exceed the remaining refundable captured amount.
Refund operations shall be idempotent.
Refund status shall be tracked separately from payment status.
Refund approval and processing actions shall be auditable.
6.7 Notifications
Notifications shall be triggered for applicable business events.
Duplicate notifications shall be avoided where required.
Notification failures shall not silently corrupt order or payment state.
Local development shall use a test email integration.
6.8 Data and Audit
Important business operations shall be recorded.
Sensitive information shall not be exposed in logs.
Database transactions shall preserve data consistency.
Financial records and audit records shall be traceable.
7. External System Interactions
7.1 Razorpay Integration
The Payment Service shall integrate with Razorpay Standard Checkout in Test Mode.

The expected high-level interaction is coordinated by the Order and Payment Services through their APIs:

Customer initiates checkout.
Backend validates the internal order.
Backend creates a Razorpay order.
Customer completes Razorpay checkout in Test Mode.
Backend verifies the payment signature.
Backend verifies the provider payment status.
Backend processes verified webhook events.
Backend updates internal payment and order states.
Backend reconciles unresolved payment outcomes.
The Payment Service remains authoritative for payment state; the Order Service remains authoritative for order lifecycle state. Neither service may update the other's database directly.

7.2 Email Test Integration
The application shall use a test email integration during local development.

Expected notifications may include:

Registration-related notification.
Password recovery notification.
Order confirmation notification.
Payment status notification.
Refund status notification.
Return status notification.
Actual notification events and templates shall follow the approved notification requirements.

7.3 Jenkins Integration
Jenkins shall execute the agreed build and testing workflow.

Expected stages may include:

Source checkout.
Dependency installation.
Static checks, where configured.
Automated tests.
Build validation.
Pipeline result reporting.
Production deployment is outside the initial delivery boundary. Local Docker Compose execution, service health checks and CI build/test validation are in scope.

8. Requirements Traceability
The use cases are intended to support traceability between functional requirements, user stories, APIs, database entities, and test cases.

The following FR groups are used by this document:

FR-AUTH: Authentication and Authorization.
FR-USER: User and Address Management.
FR-PROD: Product Management.
FR-CAT: Category Management.
FR-INV: Inventory Management.
FR-CART: Shopping Cart.
FR-WISH: Wishlist.
FR-ORD: Order Management.
FR-PAY: Payment Management.
FR-COUP: Coupon and Discount Management.
FR-REV: Product Reviews and Ratings.
FR-ADM: Admin Dashboard and Reporting.
FR-PRICE: Pricing, Tax, and Shipping.
FR-RETURN: Returns and Refunds.
FR-NOTIF: Notification Management.
FR-ARCH: Application Architecture and Database Foundation.
FR-QA: Quality Assurance and Performance.
FR-DEVOPS: Deployment and DevOps.
Use-case to functional-requirement mapping:

UC-001 → FR-AUTH-001 to FR-AUTH-003.
UC-002 → FR-AUTH-004 to FR-AUTH-006, FR-AUTH-012, FR-AUTH-014.
UC-003 → FR-AUTH-005 to FR-AUTH-007.
UC-004 → FR-AUTH-008.
UC-005 → FR-AUTH-009 to FR-AUTH-010, FR-NOTIF-002.
UC-006 → FR-USER-001 to FR-USER-007.
UC-007 → FR-USER-009 to FR-USER-010, FR-ADM-011 to FR-ADM-012.
UC-008 → FR-PROD-001 to FR-PROD-003, FR-PROD-010 to FR-PROD-014.
UC-009 → FR-PROD-004 to FR-PROD-009, FR-PROD-015.
UC-010 → FR-CAT-001 to FR-CAT-008.
UC-011 → FR-INV-001 to FR-INV-004, FR-INV-007 to FR-INV-008, FR-INV-010.
UC-012 → FR-INV-004 to FR-INV-006, FR-INV-009, FR-ORD-001.
UC-013 → FR-CART-001 to FR-CART-008, FR-CART-010.
UC-014 → FR-WISH-001 to FR-WISH-006.
UC-015 → FR-CART-006 to FR-CART-009, FR-PRICE-001 to FR-PRICE-009, FR-INV-005, FR-ORD-001 to FR-ORD-004.
UC-016 → FR-PAY-001 to FR-PAY-006, FR-PAY-010 to FR-PAY-012.
UC-017 → FR-PAY-005 to FR-PAY-007, FR-ADM-006.
UC-018 → FR-PAY-008 to FR-PAY-010, FR-RETURN-004 to FR-RETURN-010, FR-NOTIF-005.
UC-019 → FR-CART-009, FR-COUP-001 to FR-COUP-010, FR-PRICE-006.
UC-020 → FR-REV-001 to FR-REV-008.
UC-021 → FR-ORD-005 to FR-ORD-009, FR-ADM-005.
UC-022 → FR-ORD-010 to FR-ORD-011, FR-RETURN-001 to FR-RETURN-010.
UC-023 → FR-ADM-001 to FR-ADM-010, FR-INV-010.
UC-024 → FR-ADM-011 to FR-ADM-012.
UC-025 → FR-PAY-012.
UC-026 → FR-ARCH-001 to FR-ARCH-010, FR-QA-001 to FR-QA-010, FR-DEVOPS-001 to FR-DEVOPS-014.
Traceability Note: The FR references above are document-level mapping references. They must be checked against the final approved Functional Requirements Document and the locked detailed user stories before being treated as final RTM mappings.

9. Use Case Validation and Testing
Each use case shall be validated through appropriate tests.

Testing shall include:

Successful execution of the main flow.
Validation of preconditions.
Validation of alternative flows.
Authorization and ownership checks.
Business-rule validation.
Database transaction validation.
Error handling.
Duplicate-request handling where applicable.
Audit-record verification for sensitive operations.
Regression testing.
Payment-related use cases shall additionally verify:

Test-mode payment success.
Test-mode payment failure.
Signature verification.
Duplicate webhook handling.
Out-of-order webhook handling.
Late successful payment handling.
Duplicate captured payment handling.
Refund approval and processing.
Payment reconciliation.
Idempotency.
10. Assumptions and Open Decisions
The following project decisions are not fully finalized and must not be treated as fixed implementation values until approved.

10.1 Tax Configuration
GST is exclusive and added during checkout.
Exact tax rates and product tax classifications remain to be finalized.
10.2 Shipping Configuration
Shipping charges shall be configurable.
Flat shipping and free-shipping threshold rules are planned.
Exact shipping amounts and threshold values remain to be finalized.
10.3 Return Window
All products are eligible for return within a fixed configured return window.
The exact number of days remains to be finalized.
10.4 Payment
Razorpay is the selected provider.
Credit Card and Debit Card are the supported Version 1 methods.
Test Mode is used for the initial demonstration.
Automatic Capture is the selected capture mode.
Provider account configuration must be verified during implementation.
Production live keys and live payment processing are deferred.
10.5 Deployment
Initial delivery is local development, testing, demonstration, and lead approval.
Production hosting and deployment are deferred until lead approval.
11. Document Acceptance Criteria
This Use Case Specification Document is ready for approval when:

All major actors are identified.
All 26 use cases are documented.
Each use case includes its goal and preconditions.
Main success flows are documented.
Relevant alternative flows are documented.
Postconditions are defined.
Cross-use-case business rules are documented.
External system interactions are described.
Traceability references are reviewed against the approved FRD and user stories.
Open decisions are clearly identified.
Use cases are reviewed by the project stakeholder or lead.
12. Document Status
Document ID: EC-UC-001
Document Name: Use Case Specification Document
Version: 1.1
Status: Revised Draft – Pending Review and Approval
Project: E-Commerce Backend API (EC-001)
Business Model: Single Vendor
Architecture: Microservices (13 business services)

Approval Status: Pending Review and Approval

Delivery Boundary: Local development, multi-service integration testing, demonstration and project-lead review on 31 December 2026. Production hosting and live payment processing are outside this initial delivery.

Architecture Baseline: 13 business microservices with service-owned logical databases. Category is part of Catalog Service. API Gateway is infrastructure, not a business service. Django Admin Portal communicates through protected APIs. The local environment may host the 13 logical databases on one PostgreSQL server/container using separate service credentials.

Important Note: This document is based on the current project scope, SRS decisions and known requirements. It must be reviewed against the approved and locked user-story baseline before final approval. Any change to approved story scope or acceptance criteria requires the project's formal change-control process.




