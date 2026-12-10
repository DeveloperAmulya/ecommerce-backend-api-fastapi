










































E-Commerce Backend API
Business-Oriented Software Requirements Specification (SRS)
Document ID: EC-SRS-001
Document Version: 1.3
Previous Version: 1.2
Business Model: Single Vendor
Project Type: Backend REST API
Architecture: Microservices (13 business services)
Primary Framework: FastAPI
Currency: INR
Document Status: Proposed Revised Baseline – Pending Review and Approval

Document Control
Field	Details
Project	E-Commerce Backend API
Document	Business-Oriented Software Requirements Specification
Document ID	EC-SRS-001
Version	1.2
Previous Version	1.1
Owner	Project Owner
Business Model	Single Vendor
Architecture	Microservices (13 business services)
Primary Backend	FastAPI
Admin Application	Django
Database	PostgreSQL
Scope	Local development, integration testing, demonstration and project-lead review
Revision History
Version	Description
1.0	Initial requirements documentation
1.1	Functional modules, business model and technical requirements defined
1.2	Expanded business rules, workflows, implementation guidance, risks, security, pricing, payment, inventory, returns and operational requirements
1.3	Aligned architecture and delivery scope to the approved microservices direction and local-demo milestone; clarified service ownership and database boundaries
Important Document Interpretation
This document separates three types of information:

Baseline requirements: Requirements already defined in SRS v1.1.
Proposed additions: Additional business and technical requirements recommended for a production-oriented implementation.
Implementation guidance: Suggested development approaches. These are design recommendations, not proof that the functionality has been implemented.
The current project architecture decision is a microservices-based system. Any older reference in this document to a modular monolith is superseded by Version 1.3.

All proposed policies must be reviewed before the document becomes an approved baseline.

1. Executive Summary
1.1 Business Overview
The E-Commerce Backend API is a centralized online shopping management system designed for a single business that sells products directly to customers.

The company owns and controls the entire business operation, including:

Product catalog.
Product pricing.
Product categories.
Product variants.
Inventory.
Customer accounts.
Shopping carts.
Orders.
Payments.
Discounts and coupons.
Returns and refunds.
Delivery coordination.
Administrative reporting.
Customers interact with the platform to browse products, add items to their cart, place orders, make payments and track purchases.

Company administrators and authorized staff operate the platform through an internal administrative application.

1.2 Business Objectives
Objective	Business Value
Centralized product management	Maintain accurate product information
Inventory management	Reduce stock errors and overselling
Secure authentication	Protect customer and administrative accounts
Shopping cart	Improve shopping convenience
Order management	Track the complete purchase lifecycle
Payment integration	Enable reliable payment collection
Coupon management	Support promotional campaigns
Reviews and ratings	Build customer confidence
Admin reporting	Support business decisions
Automated testing	Reduce production defects
CI/CD	Improve deployment consistency
1.3 Expected Business Outcome
The final system should enable the company to:

Manage its complete product catalog.
Maintain accurate stock availability.
Accept customer orders.
Collect and reconcile payments.
Manage cancellations, returns and refunds.
Control staff permissions.
Monitor business performance.
Maintain reliable customer and transaction records.
2. Business Model and Scope
2.1 Business Model: Single Vendor
One company owns and operates the platform.

All products are sold by the same company. Customers purchase directly from that company.

Business ownership
Business operation	Responsible party
Product creation	Company
Product pricing	Company
Category management	Company
Inventory	Company
Order processing	Company
Payment collection	Company
Returns	Company
Refunds	Company
Customer support	Company
Delivery coordination	Company
Explicit exclusions
The first release will not support:

Independent seller registration.
Seller onboarding.
Seller commissions.
Seller payouts.
Seller-specific inventory.
Split orders across sellers.
Seller dashboards.
Marketplace settlement processing.
Business benefit: Single-vendor architecture simplifies stock ownership, pricing, order fulfillment, payment settlement and reporting.

Trade-off: The design is less suitable for a future marketplace. A multi-vendor expansion would require additional domain modelling and business workflows.

2.2 Project Scope
In scope
Authentication and Authorization.
User Management.
Product Management.
Category Management.
Inventory Management.
Shopping Cart.
Wishlist.
Order Management.
Payment Management.
Coupon and Discount Management.
Product Reviews and Ratings.
Admin Dashboard and Reporting.
Automated Testing.
Docker.
Jenkins CI/CD.
Git and GitHub.
Local multi-service deployment, integration testing, health checks and basic operational logging for the 31 December 2026 project-lead demo.
Out of scope for initial release
Multiple warehouses.
Native Android and iOS applications.
Marketplace seller services and multi-vendor workflows.
Real banking infrastructure.
Raw card storage.
AI recommendations.
International multi-currency settlement.
Advanced warehouse management.
3. Stakeholders and User Roles
3.1 Stakeholders
Stakeholder	Business responsibility
Business Owner	Overall business decisions
Administrator	Manage platform operations
Catalog Manager	Products and categories
Inventory Manager	Stock management
Order Manager	Order processing
Customer Support	Customer queries and assistance
Customer	Browse and purchase products
Developer	Application implementation
QA Engineer	Quality assurance
DevOps Engineer	Deployment and operations
3.2 User Roles
Customer
Customers must be able to:

Register and log in.
Manage personal profiles.
Maintain delivery addresses.
Browse and search products.
Manage cart and wishlist.
Place orders.
Make payments.
Track orders.
Request cancellations and eligible returns.
Submit product reviews.
Admin
Administrators must be able to:

Manage the entire business.
Create and manage products.
Manage categories.
Manage inventory.
Manage customers.
Manage orders.
Monitor payments.
Create coupons.
Moderate reviews.
Access business reports.
Manage staff permissions.
Staff
Staff members must receive only the permissions required for their responsibilities.

Proposed staff categories:

Staff role	Allowed responsibilities
Catalog Manager	Product and category management
Inventory Manager	Stock adjustments and inventory reports
Order Manager	Order processing and eligible status updates
Customer Support	Customer support and order visibility
A staff member must not automatically receive administrator permissions.

4. Business Rules Catalogue
The following rules govern multiple modules and must be applied consistently.

Rule ID	Business rule
BR-001	The platform operates under a single-vendor business model.
BR-002	Customers must authenticate before checkout.
BR-003	Customers cannot assign themselves privileged roles.
BR-004	Only active products can be purchased.
BR-005	Each sellable variant must have a unique SKU.
BR-006	Inventory is maintained at variant level.
BR-007	Available stock equals total stock minus reserved stock.
BR-008	Stock quantity cannot become negative.
BR-009	All final purchase amounts are calculated by the backend.
BR-010	Cart prices are indicative until checkout.
BR-011	Customers can access only their own private resources.
BR-012	Order items preserve historical product information.
BR-013	Delivery address snapshots must not change when saved addresses are edited.
BR-014	Payment success must be verified through trusted provider information.
BR-015	Payment operations must support idempotency.
BR-016	Coupon usage limits must be concurrency-safe.
BR-017	Every inventory adjustment must be auditable.
BR-018	Order status transitions must follow defined rules.
BR-019	Refunds must be linked to the original payment and order.
BR-020	Historical financial records must not be deleted through ordinary product or customer deletion.
BR-021	Administrative operations must be permission-controlled.
BR-022	Sensitive administrative actions must be auditable.
BR-023	External service failures must not silently corrupt local business records.
BR-024	Database transactions must preserve business consistency.
BR-025	The system must retain enough transaction information for reconciliation and investigation.
5. Functional Requirements – Detailed Business and Technical Specification
5.1 Authentication and Authorization
Requirement Prefix: AUTH

5.1.1 Business Objective
Authentication establishes the identity of a user.

Authorization determines which operations that user is allowed to perform.

The business must protect customer information, orders, payments, inventory and administrative operations from unauthorized access.

5.1.2 Business Problems
Without proper authentication and authorization:

Customers may access other customers' information.
Unauthorized users may modify product prices.
Staff may perform administrative operations outside their responsibility.
Attackers may abuse login endpoints.
Compromised refresh tokens may allow continued unauthorized access.
5.1.3 Detailed Requirements
ID	Requirement	Expected behavior
AUTH-001	User Registration	Register customers using required personal information
AUTH-002	Email Uniqueness	Reject duplicate email addresses
AUTH-003	Password Hashing	Store securely hashed passwords
AUTH-004	User Login	Authenticate valid registered users
AUTH-005	JWT Generation	Generate access and refresh tokens
AUTH-006	Token Validation	Validate signature, expiry and claims
AUTH-007	Token Refresh	Issue new access tokens using valid refresh tokens
AUTH-008	Logout	Revoke active refresh token or session
AUTH-009	Forgot Password	Initiate secure password recovery
AUTH-010	Reset Password	Accept valid, unexpired, single-use reset tokens
AUTH-011	Role Management	Support Customer, Staff and Admin
AUTH-012	Account Status	Support active, inactive and blocked states
AUTH-013	Access Control	Restrict endpoints using permissions
AUTH-014	Login Protection	Protect login against abuse and repeated failures
5.1.4 Business Workflow
Customer registration
Customer submits registration information.
Backend validates the request.
Backend normalizes the email address.
Database checks email uniqueness.
Password is hashed.
Customer account is created.
Default Customer role is assigned.
Registration confirmation is returned.
Login
Customer submits email and password.
Backend retrieves the account.
Account status is checked.
Password hash is verified.
Access and refresh tokens are issued.
The authentication event is recorded without logging credentials.
Refresh
Client submits a refresh token.
Backend validates its signature and expiry.
Backend checks revocation and session state.
A new access token is issued.
Refresh-token rotation is applied if selected.
Logout
Client requests logout.
Backend revokes the active refresh token or session.
Future refresh attempts using that credential are rejected.
5.1.5 Technical Development Approach
FastAPI responsibilities:

Authentication routers.
Pydantic request and response schemas.
Authentication service.
Password hashing utility.
JWT service.
Refresh-token persistence and revocation.
Role and permission dependencies.
Rate-limiting integration.
PostgreSQL considerations:

Suggested entities:

users
roles
permissions
user_roles
role_permissions
refresh_sessions
password_reset_tokens
login_attempts
These are logical entities; final normalization and table structure will be decided during database design.

Security recommendations:

Use Argon2id or another suitable modern password hashing configuration.
Never store plaintext passwords.
Use strong signing secrets or asymmetric keys.
Keep secrets outside source control.
Apply short-lived access tokens.
Store refresh credentials securely.
Avoid logging passwords, tokens or reset links.
Use secure password reset token generation and single-use validation.
5.1.6 Pros and Cons
Advantages	Trade-offs
Protects private resources	Additional implementation complexity
Supports staff segregation	Permission maintenance is required
Improves account security	Token revocation needs persistence
Supports auditability	Login protection needs configuration
5.1.7 Acceptance Criteria
Duplicate registration is rejected.
Passwords are not stored in plaintext.
Valid users can log in.
Invalid credentials are rejected.
Blocked accounts cannot authenticate.
Expired access tokens are rejected.
Revoked refresh tokens cannot be reused.
Customers cannot access admin endpoints.
Customers cannot assign themselves privileged roles.
Password reset tokens cannot be reused.
5.2 User Management
Requirement Prefix: USER

5.2.1 Business Objective
Maintain accurate customer information and delivery addresses.

Customer information is important for order fulfillment, customer support and business reporting.

5.2.2 Detailed Requirements
ID	Requirement	Expected behavior
USER-001	View Profile	Retrieve authenticated customer's profile
USER-002	Update Profile	Update permitted personal details
USER-003	Add Address	Save a delivery address
USER-004	Update Address	Modify an owned address
USER-005	Delete Address	Delete an eligible address
USER-006	Default Address	Select one default address
USER-007	Address Validation	Validate mandatory address information and PIN code format
USER-008	Account Deactivation	Support customer deactivation request
USER-009	Customer History	Allow authorized admin access to customer order history
USER-010	Customer Status	Allow authorized admin to activate or deactivate customers
5.2.3 Business Perspective
Customers may move homes or change their delivery preferences.

The platform must allow them to manage multiple addresses without changing previously placed orders.

For example:

A customer places an order using Address A. Later, the customer changes the saved address to Address B.

The historical order must continue to show Address A.

This is necessary for delivery disputes, customer support and financial records.

5.2.4 Development Approach
Suggested entities:

users
customer_profiles
customer_addresses
The address model should contain fields such as:

Address identifier.
Customer identifier.
Recipient name.
Phone.
Address line 1 and line 2.
City.
State.
PIN code.
Country.
Default-address flag.
Creation and update timestamps.
Rules:

A customer can have multiple addresses.
Only one address may be default.
The default-address operation must be transactionally safe.
Customers can modify only their own addresses.
An order must store a snapshot of the selected delivery address.
Deactivation must not erase historical financial and order records.
5.2.5 Pros and Cons
Advantages	Trade-offs
Better customer experience	Additional address validation
Multiple delivery choices	More database relationships
Supports accurate delivery records	Address snapshots require additional storage
Supports customer service	Deactivation policies need definition
5.2.6 Acceptance Criteria
Customers can retrieve their own profiles.
Customers cannot retrieve another customer's private profile.
Multiple addresses can be saved.
Only one address is marked default.
Deleting an address does not modify historical orders.
Deactivated customers cannot place new orders.
5.3 Product Management
Requirement Prefix: PROD

5.3.1 Business Objective
The company must maintain a centralized and accurate catalog of products available for purchase.

Product information directly affects customer purchasing decisions and business revenue.

5.3.2 Detailed Requirements
ID	Requirement	Expected behavior
PROD-001	Create Product	Admin creates a product
PROD-002	Update Product	Admin modifies product information
PROD-003	Delete Product	Support controlled soft deletion
PROD-004	Product Details	Customers view product details
PROD-005	Product Listing	Customers browse active products
PROD-006	Product Search	Search by name, SKU and keywords
PROD-007	Product Filtering	Filter by category, price and availability
PROD-008	Product Sorting	Sort by supported fields
PROD-009	Pagination	Retrieve bounded product result sets
PROD-010	Product Images	Maintain multiple product images
PROD-011	Product Variants	Support sellable variations
PROD-012	SKU Management	Maintain unique SKU per sellable variant
PROD-013	Product Pricing	Maintain MRP and selling price
PROD-014	Product Status	Support Draft, Active and Inactive
PROD-015	Product Availability	Show current availability
5.3.3 Business Perspective
A product is a commercial item offered by the company.

A product may have multiple variants.

Example:

Product: T-Shirt

Variant	SKU	Selling Price
Small, Black	TS-S-BLK	₹499
Medium, Black	TS-M-BLK	₹499
Large, Black	TS-L-BLK	₹549
Medium, Blue	TS-M-BLU	₹499
Each sellable variant must have its own SKU and inventory record.

This prevents the business from treating all sizes and colors as the same stock item.

5.3.4 Product Pricing Policy
Proposed initial policy:

MRP is the reference maximum retail price.
Selling price is the current product sale price.
Selling price must be non-negative.
Selling price must not exceed MRP under the initial pricing policy.
Final checkout prices are calculated by the backend.
Product price changes must not modify historical order-item snapshots.
Proposed tax policy
The initial implementation should support configurable GST/tax rates.

Before production, the business must decide whether catalog prices are tax-inclusive or tax-exclusive.

For this project, the recommended initial model is:

Treat selling price as the configured catalog price.
Store whether tax is included in the selling price.
Calculate tax using configured product tax classification.
Preserve the tax rate and tax amount on the order item.
Do not hardcode a single GST rate across all products.
This is a configurable software implementation, not a substitute for professional tax compliance review.

5.3.5 Development Approach
Suggested entities:

products
product_variants
product_images
product_attributes
product_attribute_values
product_categories
Implementation responsibilities:

FastAPI:

Admin product CRUD APIs.
Customer product listing APIs.
Search and filtering.
Product detail APIs.
Variant validation.
Product availability responses.
SQLAlchemy:

Product and variant relationships.
Query filtering.
Pagination.
Database constraints.
PostgreSQL:

Unique SKU constraints.
Price check constraints.
Foreign keys.
Search indexes.
Storage:

Local file storage in development.
Object storage through a storage interface in production.
5.3.6 Pros and Cons
Advantages	Trade-offs
Flexible catalog	Variant modelling adds complexity
Supports product-level merchandising	Images require storage management
SKU-level stock accuracy	Search optimization requires indexes
Historical price integrity	Snapshot data increases storage
5.3.7 Acceptance Criteria
Admin can create and update products.
Duplicate SKUs are rejected.
Inactive products cannot be purchased.
Customer listings exclude deleted products.
Product variants belong to valid products.
Search, filters, sorting and pagination work.
Historical order information remains unchanged after product updates.
5.4 Category Management
Requirement Prefix: CAT

Business Objective
Organize products into categories so customers can discover products efficiently.

Detailed Requirements
ID	Requirement	Expected behavior
CAT-001	Create Category	Admin creates categories
CAT-002	Update Category	Admin updates category details
CAT-003	Delete Category	Delete eligible categories
CAT-004	Category Listing	Customers browse categories
CAT-005	Parent Category	Support parent categories
CAT-006	Child Category	Support subcategories
CAT-007	Category Products	Retrieve products belonging to a category
CAT-008	Category Status	Activate or deactivate categories
Business Perspective
A company may sell electronics, clothing and home products.

Each category may contain subcategories.

Example:

Electronics
Mobiles
Laptops
Accessories
Clothing
Men
Women
Kids
A category hierarchy helps the customer navigate the catalog.

Development Approach
Suggested entity:

categories

Possible fields:

id
name
slug
description
parent_id
status
created_at
updated_at
A self-referencing foreign key can represent parent-child relationships.

Validation must prevent:

A category becoming its own parent.
Circular parent-child relationships.
Duplicate category slugs where uniqueness is required.
Deletion while dependent products or subcategories remain without an approved reassignment policy.
Pros and Cons
Advantages	Trade-offs
Easier navigation	Hierarchy validation is needed
Supports catalog organization	Deep hierarchies can complicate queries
Enables category filtering	Category changes affect product visibility
Acceptance Criteria
Admin can create and update categories.
Parent-child relationships work.
Cycles are rejected.
Inactive categories are handled according to catalog visibility rules.
Products can be retrieved by category.
Category deletion does not orphan products.
5.5 Inventory Management
Requirement Prefix: INV

Business Objective
Maintain accurate stock quantities and prevent the company from selling products that are unavailable.

Inventory errors directly affect revenue, customer satisfaction and fulfillment costs.

Detailed Requirements
ID	Requirement	Expected behavior
INV-001	Add Stock	Authorized staff can add stock
INV-002	Update Stock	Authorized staff can perform controlled stock adjustments
INV-003	Reduce Stock	Reduce stock during approved business operations
INV-004	Stock Availability	Calculate available stock
INV-005	Stock Reservation	Temporarily reserve stock during checkout
INV-006	Stock Release	Release expired or cancelled reservations
INV-007	Low Stock Alert	Identify low-stock variants
INV-008	Stock History	Record every stock movement
INV-009	Prevent Overselling	Prevent concurrent orders consuming unavailable stock
INV-010	Inventory Reports	Generate stock reports
Inventory Formula
Available Stock = Total Stock − Reserved Stock

Example:

Inventory value	Quantity
Total stock	100
Reserved stock	15
Available stock	85
Business Workflow
Stock purchase or replenishment
Authorized inventory staff receives new stock.
Staff selects a product variant.
Staff submits the received quantity.
Backend validates the quantity.
Database updates the stock.
A stock movement record is created.
Checkout reservation
Customer starts checkout.
Backend validates the requested variant and quantity.
Inventory is locked or updated atomically.
Available quantity is checked.
Stock is reserved.
Reservation expiry is recorded.
Payment is initiated.
Reservation release
Payment fails, times out or order is cancelled.
Backend checks the current reservation state.
Reservation is released exactly once.
Available stock is recalculated.
The operation is recorded.
Critical Concurrency Requirement
Suppose only one item remains in stock.

Two customers attempt to purchase it simultaneously.

The system must allow only one successful reservation.

Recommended implementation:

Use PostgreSQL transactions.
Use row-level locks or atomic conditional updates.
Use consistent lock ordering for multi-item reservations.
Validate available quantity inside the transaction.
Record reservation state and expiry.
Make release operations idempotent.
Do not calculate availability in application memory and then blindly update stock.

Development Approach
Suggested entities:

inventory
inventory_reservations
inventory_movements
stock_adjustments
Use SQLAlchemy transactions and PostgreSQL concurrency controls.

Pros and Cons
Advantages	Trade-offs
Prevents overselling	Lock contention under heavy traffic
Supports stock audit	More complex transaction handling
Supports reservation expiry	Requires expiry processing
Accurate stock reporting	Requires reconciliation and monitoring
Acceptance Criteria
Stock cannot become negative.
Available stock is calculated correctly.
Reservations expire correctly.
Cancelled reservations are released once.
Concurrent last-item purchases do not oversell.
Every stock adjustment creates a movement record.
5.6 Shopping Cart
Requirement Prefix: CART

Business Objective
Allow customers to collect products before purchasing.

The cart supports purchase planning and provides a summary of expected order costs.

Detailed Requirements
ID	Requirement	Expected behavior
CART-001	Create Cart	Retrieve or create one active cart
CART-002	Add Product	Add a sellable product variant
CART-003	Update Quantity	Change item quantity
CART-004	Remove Item	Remove an item
CART-005	View Cart	Retrieve current cart
CART-006	Calculate Subtotal	Calculate indicative subtotal
CART-007	Validate Stock	Check current availability
CART-008	Validate Price	Recalculate current prices at checkout
CART-009	Apply Coupon	Apply eligible coupons
CART-010	Clear Cart	Remove purchased items at the defined order/payment milestone
Business Rules
One active cart per customer.
Duplicate variants update the existing line.
Quantity must be greater than zero.
Inactive products cannot be checked out.
Cart prices are not guaranteed.
Backend calculates all totals.
Cart does not reserve inventory by default.
Important Checkout Policy
Recommended initial approach:

Validate the cart.
Recalculate current prices.
Validate tax and shipping.
Validate coupon.
Reserve inventory.
Create a pending order and its item snapshots.
Initiate payment.
Handle payment success or failure.
Clear the purchased cart items when the order is successfully created, while allowing an explicit retry flow for failed payments.
The system must prevent an abandoned payment attempt from creating multiple orders.

The exact retry policy must be implemented through order/payment state rather than blindly recreating orders.

Development Approach
Suggested entities:

carts
cart_items
Use a unique active-cart policy per customer and a unique cart/variant relationship.

Pros and Cons
Advantages	Trade-offs
Convenient shopping experience	Prices can change
Supports saved shopping activity	Cart cleanup is required
Enables coupon calculation	Checkout must revalidate everything
Reduces repeated product selection	Stock is not guaranteed
Acceptance Criteria
Customer can add and remove variants.
Duplicate variants update correctly.
Quantity validation works.
Cart totals are recalculated by backend.
Checkout rejects unavailable products.
Cart contents are handled correctly after order creation and payment failure.
5.7 Wishlist
Requirement Prefix: WISH

Business Objective
Allow customers to save products for future purchase.

Detailed Requirements
ID	Requirement	Expected behavior
WISH-001	Add Wishlist	Save a product to wishlist
WISH-002	Remove Wishlist	Remove a saved product
WISH-003	View Wishlist	Retrieve saved products
WISH-004	Duplicate Prevention	Prevent duplicate entries
WISH-005	Move to Cart	Add an available item to cart
WISH-006	Availability	Display current product availability
Business Rules
One wishlist per customer.
Duplicate product entries are not allowed.
Wishlist entries do not reserve inventory.
Inactive or deleted products must be displayed according to defined visibility rules.
Moving an item to cart requires current validation.
Development Approach
Suggested entities:

wishlists
wishlist_items
Use a unique customer/product relationship for duplicate prevention.

Pros and Cons
Advantages	Trade-offs
Improves customer engagement	Additional persistent records
Supports future purchase intent	Products may become unavailable
Makes repeat shopping easier	Availability must be refreshed
Acceptance Criteria
Customer can add and remove wishlist items.
Duplicate entries are rejected or treated idempotently.
Wishlist data is private to the customer.
Moving to cart validates product status and availability.
5.8 Order Management
Requirement Prefix: ORD

Business Objective
Manage the complete lifecycle of customer purchases from order creation to delivery, cancellation, return and refund.

Orders are critical financial and operational records.

Detailed Requirements
ID	Requirement	Expected behavior
ORD-001	Place Order	Create order from validated cart
ORD-002	Order Number	Generate unique order reference
ORD-003	Order Items	Preserve purchased item snapshots
ORD-004	Order Summary	Calculate order totals
ORD-005	Order History	Retrieve customer order history
ORD-006	Order Details	Retrieve individual order details
ORD-007	Cancel Order	Support eligible cancellations
ORD-008	Update Status	Authorized staff update order status
ORD-009	Order Tracking	Track order and delivery status
ORD-010	Return Request	Customers request eligible returns
ORD-011	Refund Request	Initiate eligible refunds
ORD-012	Notifications	Generate order notifications
Business Perspective
An order is a contractual purchase record between the company and the customer.

Product prices, names, SKU, tax and delivery information must remain historically accurate.

If a product price changes next week, the previous order must retain the price charged at purchase time.

Order Snapshot Requirements
Each order item should preserve:

Product ID reference where available.
Product name snapshot.
SKU snapshot.
Variant description.
Unit price.
Quantity.
Discount allocation.
Tax rate and tax amount.
Final line total.
The order should preserve:

Order number.
Customer reference.
Delivery address snapshot.
Order subtotal.
Discount.
Tax.
Shipping charge.
Final payable amount.
Currency.
Order status.
Creation time.
Proposed Order Statuses
Status	Meaning
PENDING	Order created, awaiting payment or confirmation
CONFIRMED	Payment or approved payment terms confirmed
PROCESSING	Company is preparing the order
SHIPPED	Order handed to delivery provider
DELIVERED	Delivery completed
CANCELLED	Order cancelled under policy
RETURN_REQUESTED	Customer requested return
RETURNED	Return accepted and completed
REFUNDED	Applicable refund completed
Proposed Status Transition Rules
Current status	Allowed next states
PENDING	CONFIRMED, CANCELLED
CONFIRMED	PROCESSING, CANCELLED
PROCESSING	SHIPPED, CANCELLED where eligible
SHIPPED	DELIVERED, RETURN_REQUESTED where policy allows
DELIVERED	RETURN_REQUESTED
RETURN_REQUESTED	RETURNED or rejected/closed
RETURNED	REFUNDED where applicable
CANCELLED	Terminal for normal order lifecycle
REFUNDED	Terminal for fully refunded order
Partial refunds may require payment/refund status to be tracked independently rather than treating the whole order as fully refunded.

Cancellation Policy
Proposed initial policy:

Customers can request cancellation before dispatch.
Staff can cancel under approved operational conditions.
Cancellation after dispatch requires a separate return/refusal workflow.
Inventory release or restocking must be handled exactly once.
If payment was collected, refund eligibility must be evaluated.
Cancellation reasons must be recorded.
Development Approach
Suggested entities:

orders
order_items
order_status_history
order_address_snapshots
order_cancellations
order_tracking_events
Use service-layer state transition validation.

The database transaction should coordinate order creation, stock reservation and related records.

Do not hold an open database transaction while waiting for an external payment provider.

Pros and Cons
Advantages	Trade-offs
Complete order history	Snapshot data requires storage
Supports business operations	State management is complex
Supports cancellations and returns	Refund and stock handling need coordination
Improves customer transparency	Requires audit history
Acceptance Criteria
Empty carts cannot create orders.
Orders have unique references.
Order items preserve price and product snapshots.
Customers can view only their own orders.
Duplicate order submissions are handled safely.
Invalid state transitions are rejected.
Cancellation updates stock and payment workflows correctly.
5.9 Payment Management
Requirement Prefix: PAY

Business Objective
Collect customer payments reliably and maintain accurate transaction records.

Payment processing must protect the business from duplicate charges, false success notifications and financial inconsistencies.

Detailed Requirements
ID	Requirement	Expected behavior
PAY-001	Initiate Payment	Initiate payment for an order
PAY-002	Payment Gateway	Integrate a sandbox payment provider
PAY-003	Payment Success	Process verified success events
PAY-004	Payment Failure	Handle failed transactions
PAY-005	Payment Status	Retrieve payment status
PAY-006	Transaction ID	Store provider transaction references
PAY-007	Payment History	Retrieve payment records
PAY-008	Refund Initiation	Initiate eligible refunds
PAY-009	Refund Status	Track refund state
PAY-010	Idempotency	Prevent duplicate payment operations
PAY-011	Webhook Verification	Verify provider webhook authenticity
PAY-012	Reconciliation	Compare local and provider records
Payment Lifecycle
Customer submits checkout.
Backend validates the order and reserves inventory.
Backend creates a payment attempt.
Backend requests payment initiation from provider.
Provider returns a payment reference or checkout session.
Customer completes payment through provider.
Provider sends a webhook.
Backend verifies the webhook signature.
Backend processes the event idempotently.
Backend updates payment state.
Backend confirms the order where appropriate.
Notification is generated.
Payment Statuses
INITIATED
SUCCESS
FAILED
CANCELLED
REFUND_PENDING
REFUNDED
REFUND_FAILED
The implementation should also distinguish an unknown or processing state from a confirmed failure when the provider's response is inconclusive.

Critical Technical Requirements
Idempotency
If a customer submits the same payment request twice, the system must not create two independent charges.

Webhook verification
Never trust a frontend message claiming that payment succeeded.

Verify the provider's signature and event information.

Duplicate webhook handling
Providers may retry webhooks.

The application must store and uniquely identify provider events and avoid processing the same event twice.

External provider failure
A payment request may time out even though the provider processed it.

The application must not immediately assume that payment failed.

A reconciliation or status lookup may be required.

Database transactions
Never keep a database transaction open while waiting for an external payment provider response.

Persist the payment attempt, perform the external request outside the transaction, then persist the result through a controlled state transition.

Suggested Entities
payments
payment_attempts
payment_webhook_events
refunds
payment_reconciliation_records
Pros and Cons
Advantages	Trade-offs
Reliable payment collection	External provider dependency
Better financial traceability	Webhook processing complexity
Supports retries	Reconciliation work is required
Protects against duplicate charges	Requires careful idempotency design
Acceptance Criteria
Payment attempts are linked to orders.
Provider transaction references are unique where required.
Frontend success is not trusted.
Invalid webhooks are rejected.
Duplicate webhooks do not duplicate business operations.
Failed payment handling releases stock according to policy.
Refunds are linked to original payments.
Reconciliation can identify mismatched transactions.
5.10 Coupon and Discount Management
Requirement Prefix: COUP

Business Objective
Enable the company to run promotional campaigns while protecting revenue and enforcing discount rules.

Detailed Requirements
ID	Requirement	Expected behavior
COUP-001	Create Coupon	Admin creates coupon
COUP-002	Update Coupon	Admin updates eligible coupon fields
COUP-003	Validate Coupon	Validate customer and order eligibility
COUP-004	Percentage Discount	Apply percentage discount
COUP-005	Fixed Discount	Apply fixed amount discount
COUP-006	Minimum Order	Enforce minimum order value
COUP-007	Expiration	Enforce coupon validity period
COUP-008	Usage Limit	Enforce total redemption limit
COUP-009	User Usage Limit	Enforce per-customer redemption limit
COUP-010	Coupon History	Record coupon usage
Business Policy
Proposed rules:

Coupon codes are unique and normalized.
Coupon validity is checked at checkout.
Coupon expiry uses a defined timezone policy.
Discounts cannot exceed the eligible order amount.
Percentage discounts may have a maximum discount cap.
Total and per-customer usage limits must be enforced transactionally.
Coupon stacking is disabled initially unless explicitly configured.
Cancelled or refunded orders must follow an approved coupon restoration policy.
Development Approach
Suggested entities:

coupons
coupon_redemptions
coupon_eligibility_rules
Use database constraints and transactions to prevent concurrent redemption beyond the configured limits.

Pros and Cons
Advantages	Trade-offs
Supports marketing campaigns	Incorrect configuration can reduce revenue
Encourages purchases	Validation logic can be complex
Provides campaign history	Usage counters need concurrency safety
Flexible promotions	Coupon stacking needs clear rules
Acceptance Criteria
Expired coupons are rejected.
Invalid codes are rejected.
Minimum order value is enforced.
Maximum discount is enforced.
Usage limits cannot be exceeded through concurrent requests.
Coupon history is recorded.
5.11 Product Reviews and Ratings
Requirement Prefix: REV

Business Objective
Allow eligible customers to share product feedback and help other customers make purchasing decisions.

Detailed Requirements
ID	Requirement	Expected behavior
REV-001	Add Review	Customer submits review
REV-002	Update Review	Customer updates own review
REV-003	Delete Review	Customer deletes own review
REV-004	Rating	Accept values from 1 to 5
REV-005	Average Rating	Calculate average product rating
REV-006	Moderation	Admin reviews and moderates submissions
REV-007	Verified Purchase	Identify eligible purchased-product reviews
REV-008	Review Listing	Display approved reviews
Business Rules
Ratings must be between 1 and 5.
Only eligible customers can submit verified-purchase reviews.
One review per customer per product in the initial release.
Unapproved reviews must not be publicly visible.
Customers can modify only their own reviews.
Moderation actions must be auditable.
Development Approach
Suggested entities:

product_reviews
review_moderation_history
Average ratings may initially be calculated using database aggregation.

If performance requires it later, a maintained aggregate can be introduced with consistency controls.

Pros and Cons
Advantages	Trade-offs
Improves customer confidence	Moderation requires staff effort
Provides product feedback	Abuse and spam protection needed
Helps product decisions	Aggregated ratings need consistency
Acceptance Criteria
Rating outside 1–5 is rejected.
Unauthorized reviews are rejected.
Customers cannot modify other users' reviews.
Only approved reviews are public.
Verified-purchase status is derived from actual purchase eligibility.
5.12 Admin Dashboard and Reporting
Requirement Prefix: ADM

Business Objective
Give company administrators visibility into business operations and allow authorized staff to manage their responsibilities.

Detailed Requirements
ID	Requirement	Expected behavior
ADM-001	Dashboard	Display business metrics
ADM-002	Customer Management	Manage customers
ADM-003	Product Management	Manage catalog
ADM-004	Inventory Dashboard	Display stock information
ADM-005	Order Dashboard	Monitor and manage orders
ADM-006	Payment Dashboard	View payment transactions
ADM-007	Coupon Dashboard	Manage coupons
ADM-008	Sales Reports	Generate sales reports
ADM-009	Revenue Reports	Display revenue summaries
ADM-010	Product Reports	Display best-selling products
ADM-011	Audit Logs	Track administrative actions
ADM-012	Permissions	Restrict administrative operations
Dashboard Metrics
Total customers.
Active customers.
Total products.
Available inventory.
Low-stock products.
Total orders.
Pending orders.
Completed orders.
Cancelled orders.
Total sales.
Total refunds.
Monthly revenue.
Best-selling products.
Business Perspective
The administrator needs a reliable picture of business performance.

For example, a dashboard showing total orders alone is not enough.

The company must be able to distinguish:

Created orders.
Paid orders.
Cancelled orders.
Refunded orders.
Net revenue.
Gross sales.
Revenue calculations must have clearly documented definitions. They must not simply add every order total regardless of payment or refund status.

Django Integration Architecture
Django will provide the internal administrative interface.

FastAPI will own the core business APIs and rules.

Recommended flow:

Staff accesses Django.
Django authenticates the staff member.
Django obtains or uses an authorized API credential/session.
Django calls protected FastAPI endpoints.
FastAPI checks permissions.
FastAPI performs business operations.
Django renders the returned data.
Django must not independently write core order, payment or inventory records.

Proposed Admin Permission Matrix
Operation	Admin	Catalog Manager	Inventory Manager	Order Manager	Support
Manage products	Yes	Yes	No	No	No
Manage categories	Yes	Yes	No	No	No
Adjust inventory	Yes	No	Yes	No	No
Process orders	Yes	No	No	Yes	Limited
View payment records	Yes	No	No	Limited	Limited
Manage coupons	Yes	No	No	No	No
View customer profile	Yes	Limited	No	Limited	Limited
Manage staff	Yes	No	No	No	No
View reports	Yes	Limited	Inventory reports	Order reports	No
This matrix is proposed and must be approved before implementation.

Pros and Cons
Advantages	Trade-offs
Centralized operations	Admin integration requires API security
Clear staff responsibilities	Permission design needs maintenance
Better reporting	Reports may require query optimization
Auditable actions	Audit storage grows over time
Acceptance Criteria
Admin dashboard displays validated metrics.
Staff permissions are enforced.
Django uses FastAPI for core business operations.
Sensitive actions are audited.
Unauthorized staff cannot perform restricted operations.
Financial reports use documented calculation rules.
6. Major Business Workflows
6.1 Registration and Login
Customer submits registration.
Backend validates data.
Backend checks email uniqueness.
Password is hashed.
Customer record is created.
Customer role is assigned.
Customer logs in.
Authentication tokens are issued.
6.2 Complete Purchase Workflow
Customer browses products.
Customer selects a variant.
Customer adds it to cart.
Backend validates product availability.
Customer selects a delivery address.
Backend reloads current prices.
Backend calculates product subtotal.
Backend calculates configured discounts.
Backend calculates tax.
Backend calculates shipping.
Backend calculates final payable amount.
Backend validates coupon eligibility.
Backend reserves inventory.
Backend creates a pending order with snapshots.
Backend creates a payment attempt.
Customer completes payment through the provider.
Backend verifies the payment result.
Order transitions to the correct state.
Purchased cart lines are cleared according to the retry policy.
Customer receives a notification.
6.3 Failed Payment Workflow
Payment attempt is created.
Provider reports a failure or remains in an unresolved state.
Backend records the event.
Backend checks whether the payment is definitively failed.
If failed, the reservation is released according to policy.
Order/payment states are updated.
Customer may retry under the defined retry rules.
Duplicate order or charge creation is prevented.
An inconclusive timeout must not automatically be treated as a confirmed payment failure.

6.4 Order Cancellation Workflow
Customer requests cancellation.
Backend verifies order ownership.
Backend checks cancellation eligibility.
Backend checks fulfillment and payment state.
Cancellation is recorded.
Inventory is released or restocked exactly once.
Refund is initiated where eligible.
Customer is notified.
6.5 Return and Refund Workflow
Customer submits a return request.
Backend checks the return window.
Backend checks product and order eligibility.
Request is recorded.
Authorized staff approves or rejects it.
Return logistics are coordinated.
Returned goods are inspected where applicable.
Refund eligibility and amount are calculated.
Refund is initiated.
Provider response is recorded.
Customer receives the outcome.
6.6 Inventory Adjustment Workflow
Authorized staff logs in.
Staff selects a product variant.
Staff enters an adjustment quantity and reason.
Backend validates permissions and quantity.
Database transaction updates stock.
Stock movement is recorded.
Low-stock condition is recalculated.
Audit event is recorded.
7. Pricing, Tax and Shipping Requirements
7.1 Business Objective
The system must calculate the exact payable amount before creating a payment attempt.

The backend is the authority for all pricing calculations.

7.2 Proposed Calculation Model
A configurable checkout calculation should support:

Product line amounts.
Item-level discounts.
Coupon discounts.
Tax.
Shipping charges.
Final payable amount.
A proposed calculation sequence:

Calculate item base amounts.
Apply eligible item-level discounts.
Calculate eligible coupon discount.
Determine the taxable base according to the configured tax policy.
Calculate tax.
Calculate shipping.
Calculate final payable amount.
The exact order of tax and discount calculation depends on the approved pricing and tax policy.

7.3 Money Handling
Use PostgreSQL NUMERIC for monetary amounts.
Use Python Decimal.
Never use binary floating-point arithmetic for financial totals.
Store currency explicitly.
Define rounding rules.
Store calculated snapshots on orders and order items.
7.4 Shipping Charges
Proposed initial approach:

Configurable standard shipping charge.
Configurable free-shipping threshold.
Shipping charge stored on the order.
Shipping calculation must be performed by the backend.
Shipping charge must not change historical orders.
7.5 Delivery Serviceability
The initial implementation may use configured PIN code serviceability.

Advanced courier integrations are future enhancements.

7.6 Acceptance Criteria
All financial calculations are performed by the backend.
Tax configuration is explicit.
Shipping calculation is reproducible.
Historical order totals remain unchanged.
Monetary calculations use decimal-safe types.
Invalid or inconsistent calculations are rejected.
8. Returns, Refunds and Customer Support Policies
8.1 Return Policy
The initial project should support configurable:

Return eligibility window.
Eligible product categories.
Return reasons.
Approval or rejection.
Return status tracking.
Return quantity validation.
Return completion.
The actual number of return days and non-returnable product categories must be business-approved.

8.2 Refund Policy
Support:

Full refunds.
Partial refunds where permitted.
Refund attempts.
Refund status.
Refund failure handling.
Refund reconciliation.
A refund must never exceed the refundable amount of the original payment.

8.3 Business Risks
Risk	Control
Duplicate refund	Idempotency
Refund exceeds payment	Database and service validation
Product returned but stock not updated	Controlled inspection and restocking workflow
Refund fails at provider	Retry and reconciliation
Unauthorized return	Ownership and permission checks
9. Non-Functional Requirements
Requirement Prefix: NFR

9.1 Performance
ID	Requirement	Target or verification
NFR-001	API Performance	p95 below 500 ms under defined normal API test conditions, excluding provider latency
NFR-002	Scalability	Support increased traffic through application and database optimization
Performance must be measured, not assumed.

9.2 Security
ID	Requirement	Expected behavior
NFR-003	Security	Protect data and endpoints
Security includes:

Password hashing.
JWT validation.
RBAC.
Ownership checks.
Input validation.
SQL injection prevention.
Rate limiting.
HTTPS.
Secret management.
Webhook verification.
Sensitive-data redaction.
9.3 Availability
ID	Requirement	Expected behavior
NFR-004	Availability	Initial monthly availability target of 99.5%
Availability calculations must define exclusions and monitoring methodology.

9.4 Reliability
ID	Requirement	Expected behavior
NFR-005	Reliability	Maintain consistent transactions and recoverable workflows
9.5 Maintainability
ID	Requirement	Expected behavior
NFR-006	Maintainability	Modular code and clear separation of responsibilities
9.6 Testability
ID	Requirement	Expected behavior
NFR-007	Testability	Critical business operations have automated tests
9.7 Logging
ID	Requirement	Expected behavior
NFR-008	Logging	Record relevant operational events and failures
Logs should include correlation identifiers where appropriate and exclude secrets and sensitive personal data.

9.8 Documentation
ID	Requirement	Expected behavior
NFR-009	Documentation	Maintain OpenAPI and technical documentation
9.9 Deployment
ID	Requirement	Expected behavior
NFR-010	Deployment	Application runs using Docker
9.10 CI/CD
ID	Requirement	Expected behavior
NFR-011	CI/CD	Jenkins automates build and test stages
9.11 Data Integrity
ID	Requirement	Expected behavior
NFR-012	Data Integrity	Enforce database constraints and relationships
9.12 Monitoring
ID	Requirement	Expected behavior
NFR-013	Monitoring	Provide health checks and operational monitoring
9.13 Backup
ID	Requirement	Expected behavior
NFR-014	Backup	Define database backup and recovery procedures
9.14 Compatibility
ID	Requirement	Expected behavior
NFR-015	Compatibility	APIs use consistent JSON response formats
10. API Requirements
10.1 Versioning
All customer and administrative APIs must use:

/api/v1/

10.2 API Design Principles
Resource-oriented endpoints.
Correct HTTP methods.
Consistent status codes.
Standard JSON responses.
Validation errors with useful details.
Pagination for collection endpoints.
Explicit authentication requirements.
Explicit permission requirements.
Idempotency for operations that require it.
10.3 HTTP Methods
Method	Purpose
GET	Retrieve
POST	Create or initiate action
PUT	Replace resource
PATCH	Partially update
DELETE	Delete or deactivate
10.4 HTTP Status Codes
Code	Meaning
200	OK
201	Created
204	No Content
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
409	Conflict
422	Validation Error
429	Too Many Requests
500	Internal Server Error
503	Service Unavailable
10.5 Standard Success Response
{
  "success": true,
  "message": "Product retrieved successfully",
  "data": {
    "id": 101,
    "name": "Example Product",
    "price": "22000.00"
  }
}
10.6 Standard Error Response
{
  "success": false,
  "message": "Product not found",
  "error_code": "PRODUCT_NOT_FOUND",
  "details": []
}
10.7 Pagination
Requirements:

Page number must be positive.
Page size must have a configurable maximum.
Sorting fields must use an allowlist.
Filtering must be validated.
Response must provide pagination metadata.
Large result sets must not be returned without limits.
11. Security Requirements
11.1 Security Controls
Area	Implementation requirement
Input Validation	Pydantic v2
Database Validation	PostgreSQL constraints
Password Security	Secure password hashing
Authentication	JWT
Authorization	RBAC and resource ownership
SQL Injection	Parameterized SQLAlchemy operations
Configuration	Environment variables and secret management
API Protection	Rate limiting
CORS	Explicit allowed origins
Payment Security	Verified webhooks
Logging	Redact sensitive information
Data Access	Enforce ownership checks
11.2 Additional Controls
Never commit secrets to GitHub.
Use HTTPS in production.
Protect admin endpoints.
Validate all external input.
Apply least-privilege permissions.
Avoid exposing internal exception details.
Audit sensitive administrative operations.
Define session and token expiration policies.
Define secure password reset behavior.
Protect file uploads against unsafe content.
11.3 Data Protection
The application must not store raw card numbers or CVV values.

Customer personal information must only be accessible to authorized users and operational staff.

Account deactivation and deletion must preserve legally and operationally required transaction history according to the approved retention policy.

12. External Integration Requirements
Integration	Purpose	Initial implementation
Payment Gateway	Payments and refunds	Sandbox provider
Email Service	Registration and order notifications	Test provider
Shipping Provider	Shipment tracking	Simulated integration
File Storage	Product images	Local development; object storage later
Monitoring	Health and error monitoring	Application logs and health endpoints
12.1 Integration Design
External providers must be accessed through dedicated service interfaces.

For example:

PaymentService
EmailService
ShippingService
StorageService
Business services should not depend directly on a specific vendor's SDK throughout the codebase.

12.2 Failure Handling
External calls must have:

Configured timeouts.
Safe error handling.
Retry rules where appropriate.
Idempotency where supported.
Structured logs.
Reconciliation for financial operations.
A retry must not accidentally duplicate a payment, email action with business consequences, or refund.

13. Error Handling Requirements
Scenario	Expected handling
Duplicate email	409 Conflict
Invalid password	401 Unauthorized
Expired token	401 Unauthorized
Unauthorized role	403 Forbidden
Product not found	404 Not Found
Insufficient stock	409 Conflict
Invalid coupon	400 Bad Request
Invalid quantity	422 Validation Error
Duplicate payment request	Idempotent response or state-aware conflict
Database unavailable	503 Service Unavailable
Unexpected exception	500 Internal Server Error
Error responses must not expose:

Internal SQL.
Stack traces.
Credentials.
Access tokens.
Secret configuration.
Sensitive payment details.
14. Technical Architecture Requirements
14.1 Selected Technology Stack
Technology	Responsibility
Python 3	Programming language
FastAPI	Main REST API framework
Pydantic v2	Validation and serialization
PostgreSQL	Relational database
Psycopg 3	PostgreSQL driver
SQLAlchemy 2.x	ORM and database operations
Django	Internal administration application
Alembic	Database migrations
Pytest	Automated testing
Docker	Containerization
Docker Compose	Local multi-container environment
Jenkins	CI/CD
Git	Version control
GitHub	Repository hosting
14.2 Microservices Architecture
The system shall be implemented as a microservices-based backend. Each business service owns its domain logic, API contract, data model, database access and migrations. Services shall communicate through authenticated APIs; one service must not read or write another service's database directly.

14.2.1 Business service boundaries
#	Business service	Primary responsibility	Logical database
1	Authentication Service	Credentials, authentication, tokens, roles and permissions	auth_db
2	User Service	Customer profiles and delivery addresses	user_db
3	Catalog Service	Products, categories, product images and supported variants	catalog_db
4	Inventory Service	Stock, reservations, stock movements and availability	inventory_db
5	Cart Service	Active carts and cart items	cart_db
6	Wishlist Service	Customer wishlists and saved products	wishlist_db
7	Pricing Service	Product/variant prices, tax and shipping calculations	pricing_db
8	Promotion Service	Promotions, coupons, eligibility and usage	promotion_db
9	Order Service	Checkout orchestration, order records and order lifecycle	order_db
10	Payment Service	Payment attempts, provider integration, refunds and reconciliation	payment_db
11	Return Service	Return requests, review, decisions and return lifecycle	return_db
12	Review Service	Product reviews, ratings and moderation	review_db
13	Notification Service	Notification requests, delivery attempts and status	notification_db
Category Management is part of Catalog Service; it is not a separate microservice. Admin reporting is initially provided through protected service APIs and the Django Admin Portal; a separate Reporting Service is not required for the initial demo.

14.2.2 Infrastructure components
API Gateway: single external entry point for client-facing APIs; routes requests to the owning service and applies shared gateway policies. It is infrastructure, not a business microservice.
Django Admin Portal: internal administration UI; communicates with protected APIs through the Gateway and must not access service databases directly.
PostgreSQL: for the initial local environment, one PostgreSQL server/container may host 13 separate logical databases. Each service receives its own database credentials and privileges. This is logical isolation, not a claim that 13 database servers are required.
Docker Compose: starts the Gateway, business services, PostgreSQL and required local support services for development and demonstration.
14.2.3 Service communication and consistency
Initial inter-service communication uses synchronous REST/HTTP with HTTPX.
Internal calls require authentication, explicit timeouts and correlation IDs.
Retries are permitted only where safe; non-idempotent operations require idempotency protection.
Do not use cross-service database transactions or foreign keys. Store external service identifiers as logical references and validate them through service APIs.
Checkout, payment, cancellation, inventory reservation and refund workflows must use explicit states, idempotency and compensating actions where distributed operations fail.
Critical background work must be persisted (for example, an event/work record) and processed by a controlled worker/polling process; do not rely solely on in-memory FastAPI background tasks.
A message broker is not a mandatory initial dependency unless separately approved.
14.2.4 Service internal layering
Each FastAPI business service should maintain clear internal separation:

Router → Dependencies → Pydantic Schema → Service → Repository → SQLAlchemy → Psycopg → its owned PostgreSQL database.

The API Gateway must not contain business-domain rules. Each service remains authoritative for its own data and business decisions.

14.3 Service-Level Layered Architecture
Recommended request flow:

Router → Dependencies → Pydantic Schema → Service → Repository → SQLAlchemy → Psycopg → PostgreSQL.

Router
Handles HTTP requests, response codes and endpoint declarations.

Schema
Validates input and controls response serialization.

Service
Implements business rules and coordinates operations.

Repository
Encapsulates database access.

Model
Represents database entities.

Dependency layer
Provides sessions, authentication context and shared application dependencies.

14.4 Architecture Rules
Business logic belongs in service layers.
Database models must be separate from API schemas.
Database transactions must be explicit.
Database migrations must use Alembic.
Django must not duplicate core FastAPI business rules.
Avoid direct database writes from the Django admin application into service databases.
A service must access only its own database; cross-service data access must use service APIs.
Each service owns its migrations, credentials and schema lifecycle.
Use logical identifiers rather than cross-database foreign keys.
Apply explicit timeouts, correlation IDs and safe retry/idempotency policies to service calls.
Use persisted workflow/event records for critical asynchronous work.
The API Gateway is an infrastructure component and must not own business-domain data.
Maintain automated tests for critical workflows.
Follow consistent naming conventions.
15. Database Requirements
15.1 Database Standards
The database must support:

Primary keys.
Foreign keys.
Unique constraints.
Check constraints.
One-to-One relationships.
One-to-Many relationships.
Many-to-Many relationships.
Indexing.
Composite indexes.
Transactions.
Normalization.
Connection pooling.
Query optimization.
Row-level locking.
Database migrations.
15.2 Financial Data
Use PostgreSQL NUMERIC for money.

Use Python Decimal for application calculations.

Store historical financial values on orders and order items.

15.3 Time Handling
Store timestamps consistently in UTC.
Convert to local display time at presentation boundaries.
Define expiry and scheduling behavior explicitly.
Use consistent time comparisons for reservations and coupons.
15.4 Referential Integrity
Define foreign key behavior carefully.

Historical order and payment records must not be destroyed by deleting related catalog or customer data.

15.5 Performance Dataset
Entity	Initial target records
Customers	50,000
Products	20,000
Categories	500
Addresses	100,000
Orders	150,000
Order Items	250,000
Payments	100,000
Reviews	20,000
Other records	10,000
Total	700,500
Synthetic data will be generated after core functionality is stable.

16. Testing Requirements
16.1 Test Categories
Test type	Scope
Unit	Individual service functions
API	Request and response validation
Integration	FastAPI and PostgreSQL
Authentication	JWT and RBAC
Database	Constraints and relationships
Transaction	Commit and rollback
Concurrency	Simultaneous stock reservations
Payment	Success, failure and duplicate webhooks
Performance	Large datasets and concurrent requests
Regression	Existing behavior after changes
16.2 Critical Test Scenarios
Two customers register with the same email.
Customer attempts to access an admin endpoint.
Customer adds unavailable product to cart.
Two customers attempt to purchase the last item simultaneously.
Payment provider sends duplicate webhooks.
Customer submits the same order request twice.
Coupon usage limit is reached.
Customer attempts to cancel a delivered order.
Database transaction fails during order creation.
Customer attempts to access another customer's order.
Payment succeeds but webhook delivery is delayed.
Payment provider request times out.
Reservation expires while payment is pending.
Refund is requested twice.
Coupon redemption is attempted concurrently.
Default address is changed while an order is being created.
Product is deactivated while present in a customer's cart.
Staff attempts to perform an operation outside their permission.
16.3 Testing Standards
Every critical test must have:

Preconditions.
Test input.
Expected result.
Actual result.
Pass/fail status.
Evidence.
Defect reference where applicable.
A test passing in a local mock environment does not automatically prove production integration reliability.

17. Deployment and Operational Requirements
17.1 Docker
The application must support a reproducible Docker-based environment.

Proposed services:

FastAPI.
Django.
PostgreSQL.
Optional reverse proxy.
Use Docker Compose for local development and integration testing.

17.2 Jenkins CI/CD
Proposed pipeline:

Developer pushes code to GitHub.
Jenkins detects the change.
Source code is checked out.
Dependencies are installed.
Linting and static checks run.
Unit tests execute.
Integration tests execute.
Docker image is built.
Image is tagged.
Deployment approval is obtained where required.
Application is deployed.
Health checks are performed.
Deployment result is recorded.
17.3 Production Infrastructure (Future Scope)
Production deployment is outside the initial local-demo delivery. If approved after the project-lead review, a future production deployment should define:

Hosting environment.
Domain and DNS.
Nginx or equivalent reverse proxy.
HTTPS/TLS.
Environment secrets.
Database networking.
Database persistence.
Database backups.
Monitoring.
Alerting.
Deployment credentials.
Rollback strategy.
17.4 Health Checks
Provide separate health checks where appropriate:

Application liveness.
Application readiness.
Database connectivity.
Critical external dependency status.
A liveness check should not fail merely because an optional external provider is unavailable.

17.5 Backup and Recovery
The operational plan must define:

Backup frequency.
Backup retention.
Backup encryption.
Recovery procedure.
Restore testing.
Recovery Point Objective (RPO).
Recovery Time Objective (RTO).
RPO and RTO targets must be approved rather than assumed.

17.6 Rollback
Deployment must support returning to a previously stable application version.

Database migrations must be designed with compatibility and recovery in mind. A rollback of application code does not automatically reverse a destructive database migration safely.

18. Performance and Capacity Requirements
18.1 Initial Targets
Metric	Proposed target
Concurrent virtual users	500
Product records	20,000
Customer records	50,000
Order records	150,000
API p95 latency	Below 500 ms
Critical checkout API	Below 1 second excluding provider latency
Initial availability target	99.5% monthly
These are test targets, not achieved production results.

18.2 Performance Engineering
The team must measure:

Query count.
Query execution time.
Database connection usage.
API latency.
Error rate.
Throughput.
Lock contention.
CPU and memory usage.
Optimization techniques may include:

Appropriate indexes.
Query plan analysis.
Pagination.
Connection pooling.
Efficient ORM loading.
Avoiding N+1 queries.
Caching where justified.
Redis is not mandatory for the initial release.

19. Development Phases
Phase	Activities	Deliverables
1	Requirements analysis	Approved SRS
2	System design	Architecture and component design
3	Database design	ERD, schema and SQL
4	Environment setup	Development environment
5	Authentication	Auth module
6	User management	User and address APIs
7	Product and categories	Catalog APIs
8	Inventory	Stock and reservation services
9	Cart and wishlist	Shopping functionality
10	Orders	Order lifecycle
11	Payments	Payment and refund integration
12	Coupons and reviews	Promotion and feedback modules
13	Django integration	Admin application
14	Automated testing	Test suite and reports
15	Performance optimization	Performance evidence
16	Docker	Containerized environment
17	Jenkins CI/CD	Pipeline
18	Documentation	Technical and user documentation
19	Deployment	Running deployed environment
20	UAT and sign-off	Acceptance evidence and release approval
20. Project Acceptance Criteria
The project is accepted only after the following have been verified.

Business functionality
Customer registration and authentication work.
JWT authentication and RBAC work.
User profile and address management work.
Product and category APIs work.
Product search, filtering, sorting and pagination work.
Inventory management is functional.
Overselling is prevented.
Cart and wishlist work.
Checkout calculations are correct.
Order placement and cancellation work.
Payment sandbox integration works.
Duplicate payment events are handled safely.
Coupons work correctly.
Reviews and moderation work.
Returns and refunds follow the approved policy.
Django administration is integrated.
Engineering quality
Database constraints are verified.
Transactions are verified.
Automated tests pass.
Critical concurrency tests pass.
Performance targets are measured.
Security tests pass.
API documentation is complete.
Docker Compose runs the application.
Jenkins pipeline works.
Database backups are tested.
Deployment and rollback procedures are documented.
UAT approval is recorded.
Sign-off conditions
A project must not be declared production-ready solely because all endpoints return successful responses.

The initial local-demo and project-lead review acceptance requires:

All in-scope requirements implemented or formally deferred.
Critical tests passed.
No unresolved critical security or data-integrity defects.
External integrations verified in the intended environment.
Local database backup/restore procedure documented and a restore test performed where included in the demo scope.
Docker Compose startup and service health checks verified.
Basic logs and correlation IDs support troubleshooting.
Acceptance evidence recorded. Production hosting, production rollback and production monitoring are deferred.
21. Risks, Advantages and Trade-offs
Decision	Advantages	Disadvantages / Risks	Mitigation
Microservices	Independent domain ownership and service-level change boundaries	Distributed debugging, deployment and consistency are more complex	Clear contracts, service-owned databases, correlation IDs, timeouts, idempotency and local Compose orchestration
FastAPI	Modern Python API framework	Requires disciplined architecture	Layered design and tests
Django Admin	Mature administration tooling	Integration complexity	Protected FastAPI API communication
PostgreSQL	Strong relational consistency	Requires database tuning	Indexes and query analysis
SQLAlchemy	Flexible ORM and transaction management	ORM misuse can cause inefficient queries	Repository conventions
Psycopg 3	Direct PostgreSQL driver support	Connection management must be configured	Pooling and lifecycle management
Docker	Reproducible environments	Container operations need learning	Compose and health checks
Jenkins	Automated CI/CD	Pipeline maintenance	Version-controlled pipeline
Sandbox Payment	Safe development and testing	Does not prove live-provider readiness	Separate production verification
Central Inventory	Simple single-vendor stock model	Does not represent multiple warehouses	Future inventory extension
22. Future Enhancements
Potential future additions:

Multiple warehouse management.
Advanced shipping integration.
Redis caching.
Background job processing.
Advanced notifications.
Analytics dashboards.
Product recommendations.
Multi-currency support.
Advanced observability.
Distributed tracing.
Message broker and event streaming, if justified after the initial demo.
Separate PostgreSQL server/container per service, if operational needs justify it.
Production hosting, live payment processing and production-grade observability after lead approval.
Future enhancements are not part of initial-release acceptance unless formally added to scope.

23. Requirement Change Management
All changes to the approved SRS must be documented.

A requirement change must contain:

Change ID.
Existing requirement ID.
Description of requested change.
Business reason.
Impact on scope.
Impact on architecture.
Impact on database.
Impact on APIs.
Impact on testing.
Approval decision.
Document version.
A change must not silently alter a previously approved business rule.

24. Final Business and Technical Summary
The E-Commerce Backend API is a single-vendor online shopping platform designed around centralized business operations.

Its architecture will use 13 business microservices built with FastAPI. Each service owns its business logic and logical PostgreSQL database. An API Gateway provides the external entry point; the Django Admin Portal consumes protected APIs and does not access service databases directly. SQLAlchemy 2.x, Psycopg 3 and Alembic provide service-level persistence and migrations. Docker Compose supports the local multi-service demonstration, and Jenkins automates agreed build and test stages.

The most important business capabilities are:

Secure customer and staff access.
Accurate product and pricing management.
Reliable inventory and reservation management.
Correct cart and checkout behavior.
Consistent order lifecycle management.
Reliable payment and refund handling.
Controlled coupon redemption.
Auditable administration.
Automated verification.
Reproducible deployment and operational recovery.
The project must prioritize correctness of financial transactions, inventory consistency, security, data integrity and recoverability over merely increasing the number of API endpoints.

25. Document Approval
Approval item	Status
Business model	Pending confirmation
Functional requirements	Pending review
Pricing and GST policy	Pending confirmation
Shipping policy	Pending confirmation
Cancellation policy	Pending confirmation
Return policy	Pending confirmation
Refund policy	Pending confirmation
Staff permission matrix	Pending confirmation
Non-functional targets	Pending confirmation
Technical architecture	Pending confirmation
SRS v1.3 revised baseline	Pending review and approval
Document: E-Commerce Backend API – Business-Oriented SRS
Document ID: EC-SRS-001
Version: 1.3
Business Model: Single Vendor
Architecture: Microservices (13 business services)
Status: Revised Draft – Pending Review and Approval
Next Activity: Review the revised microservices-aligned SRS and confirm remaining open business policies
Following Activity: Requirement Traceability Matrix (RTM)

End of Document




⋮⋮⋮⋮
