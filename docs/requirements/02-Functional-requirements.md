
























Functional Requirements Document (FRD)
Document ID: EC-FRD-001
Project: E-Commerce Backend API (EC-001)
Version: 1.1 – Revised Draft for Review
Business Model: Single Vendor
Architecture: Microservices (13 business services)
API Version: /api/v1/
Currency: INR

Purpose
This document converts the current SRS functional scope and agreed project decisions into structured functional requirements. Detailed approved User Story wording and acceptance criteria remain governed by the locked Epic documents.
Scope and actors
Single-company store; no multiple sellers, seller commissions, seller payouts or split orders.
Actor Responsibilities
Guest Browse public products and categories.
Customer Register, authenticate, manage profile/addresses, browse, cart, wishlist, checkout, pay, view orders, request cancellation/return, review eligible products.
Staff Perform assigned inventory and order operations.
Admin Manage catalogue, inventory, customers, orders, payments, coupons, reviews, reports and permissions.
System / Provider Execute background processing, provider communication, webhooks, reconciliation and notifications.
Business service ownership
Business service	Functional requirement groups owned
Authentication Service	FR-AUTH
User Service	FR-USER
Catalog Service	FR-PROD, FR-CAT
Inventory Service	FR-INV
Cart Service	FR-CART
Wishlist Service	FR-WISH
Order Service	FR-ORD
Payment Service	FR-PAY
Promotion Service	FR-COUP
Review Service	FR-REV
Pricing Service	FR-PRICE
Return Service	FR-RETURN
Notification Service	FR-NOTIF
Shared infrastructure	FR-ARCH, FR-QA, FR-DEVOPS; API Gateway is infrastructure, not a business service
Functional requirements
Authentication and Authorization (FR-AUTH)
FR ID Requirement Functional description
FR-AUTH-001 Customer registration Customers shall be able to register using name, email, phone and password.
FR-AUTH-002 Email uniqueness The system shall reject registration attempts using an email address already registered.
FR-AUTH-003 Password hashing The system shall store passwords only as secure hashes and shall never store plaintext passwords.
FR-AUTH-004 User login Registered users shall be able to authenticate using valid credentials.
FR-AUTH-005 JWT generation The system shall generate access and refresh tokens after successful authentication.
FR-AUTH-006 Token validation The system shall validate token signature, expiry and required claims.
FR-AUTH-007 Token refresh The system shall issue a new access token when a valid refresh token is presented.
FR-AUTH-008 Logout The system shall revoke the active refresh token or session on logout.
FR-AUTH-009 Forgot password The system shall allow a user to initiate password recovery.
FR-AUTH-010 Reset password The system shall support password reset using a secure, time-limited, single-use token.
FR-AUTH-011 Role management The system shall support Customer, Staff and Admin roles.
FR-AUTH-012 Account status The system shall support active, inactive and blocked account states.
FR-AUTH-013 Access control The system shall restrict protected APIs according to assigned roles and permissions.
FR-AUTH-014 Login protection The system shall apply rate limiting and failed-login protection.
User and Address Management (FR-USER)
FR ID Requirement Functional description
FR-USER-001 View profile Customers shall be able to view their own profiles.
FR-USER-002 Update profile Customers shall be able to update permitted personal information.
FR-USER-003 Add address Customers shall be able to save delivery addresses.
FR-USER-004 Update address Customers shall be able to modify their saved addresses.
FR-USER-005 Delete address Customers shall be able to delete eligible saved addresses.
FR-USER-006 Default address Customers shall be able to select one default address.
FR-USER-007 Address validation The system shall validate required address fields and PIN code.
FR-USER-008 Account deactivation Customers shall be able to request account deactivation.
FR-USER-009 Customer history Authorized administrators shall be able to view a customer's order history.
FR-USER-010 Customer status Authorized administrators shall be able to activate or deactivate customer accounts.

Product Management (FR-PROD)
FR ID Requirement Functional description
FR-PROD-001 Create product Authorized administrators shall be able to create products.
FR-PROD-002 Update product Authorized administrators shall be able to update product information.
FR-PROD-003 Delete product The system shall support soft deletion of products.
FR-PROD-004 Product details Customers shall be able to view product details.
FR-PROD-005 Product listing Customers shall be able to browse products.
FR-PROD-006 Product search Customers shall be able to search products by name, SKU and keywords.
FR-PROD-007 Product filtering Customers shall be able to filter products by category, price and availability.
FR-PROD-008 Product sorting Customers shall be able to sort products by price, name and creation date.
FR-PROD-009 Pagination Product listing APIs shall support pagination.
FR-PROD-010 Product images The system shall support multiple images for a product.
FR-PROD-011 Product variants The system shall support variants such as size, color and other attributes.
FR-PROD-012 SKU management The system shall maintain a unique SKU for each sellable variant.
FR-PROD-013 Product pricing The system shall maintain MRP and selling price.
FR-PROD-014 Product status The system shall support draft, active and inactive product states.
FR-PROD-015 Product availability The system shall display stock availability.

Category Management (FR-CAT)
FR ID Requirement Functional description
FR-CAT-001 Create category Authorized administrators shall be able to create categories.
FR-CAT-002 Update category Authorized administrators shall be able to update category information.
FR-CAT-003 Delete category The system shall allow deletion only for eligible categories.
FR-CAT-004 Category listing Customers shall be able to browse categories.
FR-CAT-005 Parent category The system shall support parent categories.
FR-CAT-006 Child category The system shall support subcategories.
FR-CAT-007 Category products The system shall retrieve products belonging to a category.
FR-CAT-008 Category status Authorized administrators shall be able to activate or deactivate categories.

Inventory Management (FR-INV)
FR ID Requirement Functional description
FR-INV-001 Add stock Authorized users shall be able to add stock.
FR-INV-002 Update stock Authorized users shall be able to adjust stock.
FR-INV-003 Reduce stock The system shall reduce inventory during appropriate business operations.
FR-INV-004 Stock availability The system shall provide available stock quantities.
FR-INV-005 Stock reservation The system shall temporarily reserve stock during checkout.
FR-INV-006 Stock release The system shall release expired or cancelled reservations.
FR-INV-007 Low stock alert The system shall identify variants below configured low-stock thresholds.
FR-INV-008 Stock history The system shall maintain stock movement history.
FR-INV-009 Prevent overselling The system shall prevent concurrent orders from consuming unavailable stock.
FR-INV-010 Inventory reports Authorized users shall be able to generate inventory reports.

Shopping Cart (FR-CART)
FR ID Requirement Functional description
FR-CART-001 Create or retrieve cart The system shall create or retrieve a customer's active cart.
FR-CART-002 Add product Customers shall be able to add product variants to their cart.
FR-CART-003 Update quantity Customers shall be able to modify cart item quantities.
FR-CART-004 Remove item Customers shall be able to remove items from their cart.
FR-CART-005 View cart Customers shall be able to retrieve their cart items.
FR-CART-006 Calculate subtotal The system shall calculate the cart subtotal.
FR-CART-007 Validate stock The system shall validate stock availability before checkout.
FR-CART-008 Validate price The system shall recalculate current product prices at checkout.
FR-CART-009 Apply coupon Customers shall be able to apply eligible coupons to the cart.
FR-CART-010 Clear cart The system shall clear purchased cart items after successful order creation.

Wishlist Management (FR-WISH)
FR ID Requirement Functional description
FR-WISH-001 Add wishlist item Customers shall be able to add products to their wishlist.
FR-WISH-002 Remove wishlist item Customers shall be able to remove products from their wishlist.
FR-WISH-003 View wishlist Customers shall be able to retrieve their saved products.
FR-WISH-004 Prevent duplicates The system shall prevent duplicate wishlist entries for the same customer and product.
FR-WISH-005 Move to cart Customers shall be able to move an available wishlist product to their cart.
FR-WISH-006 Wishlist availability The system shall display current product availability for wishlist items.

Order Management (FR-ORD)
FR ID Requirement Functional description
FR-ORD-001 Place order Authenticated customers shall be able to create orders from valid carts.
FR-ORD-002 Order number The system shall generate unique order references.
FR-ORD-003 Order items The system shall store purchased product information in order items.
FR-ORD-004 Order summary The system shall calculate final order totals.
FR-ORD-005 Order history Customers shall be able to retrieve their own order history.
FR-ORD-006 Order details Customers shall be able to retrieve their own order details.
FR-ORD-007 Cancel order Customers shall be able to cancel orders that meet cancellation rules; the agreed baseline allows cancellation before dispatch.
FR-ORD-008 Update order status Authorized staff shall be able to update order status according to permitted transitions.
FR-ORD-009 Order tracking Customers shall be able to track order and delivery status.
FR-ORD-010 Return request Customers shall be able to request returns within the configured return window.
FR-ORD-011 Refund request The system shall support eligible refund workflows, coordinated with payment and returns rules.
FR-ORD-012 Order notifications The system shall trigger notifications for relevant order events.

Payment Management (FR-PAY)
FR ID Requirement Functional description
FR-PAY-001 Initiate payment An authenticated customer shall be able to initiate payment for an eligible order.
FR-PAY-002 Payment provider sandbox The system shall integrate with the Razorpay sandbox using Standard Checkout for local test-mode validation.
FR-PAY-003 Process successful payment The system shall confirm payment only after backend verification of the captured payment state.
FR-PAY-004 Handle payment failure The system shall record verified failures and handle timeouts or uncertain outcomes without assuming failure.
FR-PAY-005 Payment status Customers shall be able to retrieve the status of their own payments.
FR-PAY-006 Transaction references The system shall persist relevant provider transaction references.
FR-PAY-007 Payment history Customers shall be able to retrieve their own payment history.
FR-PAY-008 Refund initiation Authorized administrators shall approve customer-requested refunds; automatic late/duplicate-capture refunds follow the approved payment rules.
FR-PAY-009 Refund status Customers shall be able to retrieve the status of their own refunds.
FR-PAY-010 Payment idempotency The system shall prevent duplicate payment and refund operations through idempotency controls.
FR-PAY-011 Webhook verification The system shall verify provider webhook signatures, deduplicate events and handle out-of-order delivery.
FR-PAY-012 Payment reconciliation The system shall reconcile local and provider payment/refund records and flag mismatches.

Coupon and Discount Management (FR-COUP)
FR ID Requirement Functional description
FR-COUP-001 Create coupon Authorized administrators shall be able to create coupons.
FR-COUP-002 Update coupon Authorized administrators shall be able to update coupon details.
FR-COUP-003 Validate coupon The system shall validate coupon eligibility and code validity.
FR-COUP-004 Percentage discount The system shall support percentage discounts.
FR-COUP-005 Fixed discount The system shall support fixed-amount discounts.
FR-COUP-006 Minimum order value The system shall support minimum order value conditions.
FR-COUP-007 Coupon expiration The system shall enforce coupon validity periods.
FR-COUP-008 Global usage limit The system shall enforce total coupon usage limits.
FR-COUP-009 Per-customer usage limit The system shall enforce per-customer coupon usage limits.
FR-COUP-010 Coupon history The system shall maintain coupon usage history.

Product Reviews and Ratings (FR-REV)
FR ID Requirement Functional description
FR-REV-001 Add review Eligible customers shall be able to submit product reviews.
FR-REV-002 Update review Customers shall be able to update their own reviews.
FR-REV-003 Delete review Customers shall be able to delete their own reviews.
FR-REV-004 Rating validation The system shall accept ratings only from 1 to 5.
FR-REV-005 Average rating The system shall calculate product average ratings.
FR-REV-006 Review moderation Authorized administrators shall be able to moderate reviews.
FR-REV-007 Verified purchase The system shall identify reviews associated with verified purchases.
FR-REV-008 Review listing Customers shall be able to view approved reviews.

Admin Dashboard and Reporting (FR-ADM)
FR ID Requirement Functional description
FR-ADM-001 Dashboard Authorized administrators shall be able to view business metrics.
FR-ADM-002 Customer management Authorized administrators shall be able to manage customer records.
FR-ADM-003 Product management Authorized administrators shall be able to manage the product catalogue.
FR-ADM-004 Inventory dashboard Authorized administrators shall be able to view inventory information.
FR-ADM-005 Order dashboard Authorized administrators shall be able to monitor and manage orders.
FR-ADM-006 Payment dashboard Authorized administrators shall be able to view payment transactions without exposing sensitive card data.
FR-ADM-007 Coupon dashboard Authorized administrators shall be able to manage coupons.
FR-ADM-008 Sales reports Authorized administrators shall be able to generate sales reports.
FR-ADM-009 Revenue reports Authorized administrators shall be able to view revenue summaries.
FR-ADM-010 Product reports Authorized administrators shall be able to view best-selling product reports.
FR-ADM-011 Audit logs The system shall record administrative actions in audit logs.
FR-ADM-012 Admin permissions The system shall restrict administrative operations according to assigned permissions.

Pricing, Tax and Shipping (FR-PRICE)
FR ID Requirement Functional description
FR-PRICE-001 Price calculation The backend shall calculate the payable amount using current product and variant prices.
FR-PRICE-002 MRP and selling price The system shall retain MRP and selling price for applicable sellable variants.
FR-PRICE-003 GST calculation GST shall be calculated and added at checkout; exact tax classification and rates remain to be configured.
FR-PRICE-004 Shipping charge The system shall calculate shipping using configurable shipping rules.
FR-PRICE-005 Free shipping threshold The system shall support a configurable free-shipping threshold.
FR-PRICE-006 Coupon and discount application The system shall apply eligible discounts in the checkout calculation.
FR-PRICE-007 Order price snapshot The system shall preserve the applicable item price and charge snapshots on the order.
FR-PRICE-008 Backend amount authority The backend shall calculate the authoritative payable amount; client-submitted totals shall not be trusted.
FR-PRICE-009 Currency and precision The initial checkout currency shall be INR and monetary calculations shall use appropriate decimal/paise precision.

Returns and Refunds (FR-RETURN)
FR ID Requirement Functional description
FR-RETURN-001 Return eligibility The system shall determine return eligibility using the configured return window; all products are eligible in the current baseline.
FR-RETURN-002 Submit return request Customers shall be able to submit return requests for eligible delivered orders/items.
FR-RETURN-003 Return reason The system shall capture the customer's return reason.
FR-RETURN-004 Return review Authorized staff shall be able to review return requests.
FR-RETURN-005 Approve return Authorized staff shall be able to approve eligible return requests.
FR-RETURN-006 Reject return Authorized staff shall be able to reject return requests with a recorded reason.
FR-RETURN-007 Return status Customers and authorized staff shall be able to view return status.
FR-RETURN-008 Refund linkage Approved return refunds shall be linked to the original payment and order.
FR-RETURN-009 Refund completion The system shall update refund status from verified provider outcomes.
FR-RETURN-010 Return audit trail The system shall preserve return and refund decision history.

Notification Management (FR-NOTIF)
FR ID Requirement Functional description
FR-NOTIF-001 Registration notification The system shall trigger a notification for relevant registration events.
FR-NOTIF-002 Password recovery notification The system shall send password recovery messages through the configured test email integration.
FR-NOTIF-003 Order notifications The system shall notify customers about relevant order lifecycle events.
FR-NOTIF-004 Payment notifications The system shall notify customers of verified payment outcomes.
FR-NOTIF-005 Refund notifications The system shall notify customers of refund lifecycle events.
FR-NOTIF-006 Notification deduplication The system shall avoid duplicate notifications for the same business event.
FR-NOTIF-007 Notification delivery record The system shall retain notification delivery status and relevant error information.

Application Architecture and Database Foundation (FR-ARCH)
FR ID Requirement Functional description
FR-ARCH-001 Microservices architecture The backend shall be structured as 13 independently deployable business services with clear domain ownership and API contracts.
FR-ARCH-002 Layer separation The FastAPI application shall separate routers, schemas, services, repositories and models.
FR-ARCH-003 Database connectivity The application shall connect to PostgreSQL using SQLAlchemy 2.x and Psycopg 3.
FR-ARCH-004 Database migrations Database schema changes shall be managed through Alembic migrations.
FR-ARCH-005 Configuration management Environment-specific configuration and secrets shall be externalized from source code.
FR-ARCH-006 Transaction management Database transactions shall preserve consistency for critical business operations.
FR-ARCH-007 Django administration The internal Django admin portal shall use protected business APIs through the API Gateway and shall not duplicate core business rules or access service databases directly.
FR-ARCH-008 API versioning Customer and administrative API routes shall follow the /api/v1/ versioning convention.
FR-ARCH-009 Common error handling The application shall provide consistent JSON success and error response formats.
FR-ARCH-010 Health checks Each business service and the API Gateway shall expose health and readiness checks for local operation and operational verification.
FR-ARCH-011 Service-owned data Each business service shall own its logical database, credentials, schema and Alembic migration history; services shall not directly access another service's database.
FR-ARCH-012 API Gateway External client and Django Admin Portal requests shall enter through the API Gateway, which routes requests to the owning service without implementing business-domain rules.
FR-ARCH-013 Inter-service communication Initial service-to-service communication shall use authenticated REST/HTTP calls with explicit timeouts, correlation IDs and safe retry policies.
FR-ARCH-014 Distributed workflow safety Cross-service workflows shall use explicit states, idempotency and compensating actions where required; critical background work shall be persisted before processing.
FR-ARCH-015 Local multi-service environment Docker Compose shall support local execution of the API Gateway, business services, PostgreSQL and required support components.

Quality Assurance and Performance (FR-QA)
FR ID Requirement Functional description
FR-QA-001 Unit testing Critical service and domain logic shall have automated unit tests.
FR-QA-002 API testing API request, response, validation and status-code behavior shall be tested.
FR-QA-003 Integration testing Integration tests shall cover each FastAPI service and its owned PostgreSQL database.
FR-QA-004 Authentication testing Authentication, token lifecycle and role permissions shall be tested.
FR-QA-005 Database testing Constraints, relationships and migrations shall be tested.
FR-QA-006 Transaction testing Commit, rollback and consistency behavior shall be tested.
FR-QA-007 Concurrency testing Concurrent inventory reservation and other critical race conditions shall be tested.
FR-QA-008 Payment testing Payment success, failure, duplicate webhooks and refund scenarios shall be tested in sandbox/test mode.
FR-QA-009 Performance testing The application shall be tested against the defined dataset and concurrency targets.
FR-QA-010 Regression testing Previously passing behavior shall be re-tested after relevant changes.

Deployment and DevOps (FR-DEVOPS)
FR ID Requirement Functional description
FR-DEVOPS-001 Dockerfile The application shall have a repeatable Docker build.
FR-DEVOPS-002 Docker Compose The local application and supporting services shall be runnable using Docker Compose.
FR-DEVOPS-003 Environment variables Runtime configuration shall be supplied through environment-specific configuration.
FR-DEVOPS-004 Jenkins pipeline Jenkins shall automate the agreed build and test stages.
FR-DEVOPS-005 Git workflow Source changes shall be managed using Git.
FR-DEVOPS-006 GitHub repository The project source and documentation shall be maintained in the designated GitHub repository.
FR-DEVOPS-007 Automated test stage The CI pipeline shall execute automated tests.
FR-DEVOPS-008 Build verification The CI pipeline shall report build success or failure.
FR-DEVOPS-009 Secret protection Secrets shall not be committed to the repository.
FR-DEVOPS-010 Local setup documentation The repository shall document local installation and startup steps.
FR-DEVOPS-011 API documentation The project shall provide API documentation through OpenAPI/Swagger.
FR-DEVOPS-012 Logging The application shall record operational events and errors without exposing secrets.
FR-DEVOPS-013 Backup and recovery procedure A PostgreSQL backup and recovery procedure shall be documented.
FR-DEVOPS-014 Local demo readiness The local application shall support repeatable demo setup and verification.

Cross-module business rules
Only one vendor operates the platform; all products and inventory belong to the company.
All checkout operations require customer authentication.
All customer-facing resource access must enforce ownership; administrative actions must enforce role/permission checks.
Product SKUs must be unique at sellable variant level. Product price cannot be negative; the initial SRS states selling price must not exceed MRP.
Inventory is centralized logically and maintained at product-variant level. Available stock = total stock − reserved stock.
Reservations must expire and be released when appropriate. Concurrent checkout must not oversell stock.
Cart prices are indicative; the backend recalculates authoritative amounts at checkout.
GST is exclusive and added at checkout. Exact tax classification and tax rates remain to be configured.
Shipping charges use configurable flat-charge and free-shipping-threshold rules. Actual configured values remain to be decided.
Customer cancellation is allowed before dispatch under the agreed project decision.
All products are currently considered return-eligible within a fixed return window; exact number of days remains undecided.
Razorpay is the selected payment provider for test mode. Version 1 supports Credit Card and Debit Card only, through Standard Checkout.
Payment capture mode is Automatic Capture. An order is confirmed only after the backend verifies captured payment state.
Payment attempt policy: maximum three attempts per internal order; payment completion window: 15 minutes from internal order creation. These are application-level rules.
Late successful capture after expiry and duplicate successful capture must trigger automatic full refund under the approved payment rules; the expired order is not reactivated.
Customer-requested refunds require authorized administrator approval. Partial refunds are not default and require a meaningful reason and approval.
Customer-facing refund estimate is two business days after successful refund initiation; this is not a guarantee of the card issuer's posting date.
Payment status and order status are separate state machines. Unknown provider outcomes must be reconciled before retrying or releasing reserved inventory.
Webhook processing must verify signatures, deduplicate event IDs, tolerate out-of-order delivery and be idempotent.
Raw card number, CVV, PIN and OTP must never be stored. Payment audit logs must not contain sensitive payment data.
Razorpay sandbox/test mode only for the initial local demo. No real money or live payment keys.
Django is the internal administration portal. It shall call protected APIs through the API Gateway; it must not independently write service-owned business records.
Each business microservice owns its own data and logical PostgreSQL database. For the local demo, the 13 logical databases may run on one PostgreSQL server/container with separate service credentials.
Category management is implemented within Catalog Service, not as a separate service.
API Gateway is an infrastructure component, not one of the 13 business services.
Initial inter-service communication is synchronous REST/HTTP using HTTPX; a message broker is not mandatory for the initial demo.
Reporting is initially delivered through protected APIs and the Django Admin Portal; no separate Reporting Service is required for the initial demo.
Production hosting and live payment processing are outside the initial delivery. The target is a repeatable local-development demo and project-lead review on 31 December 2026.
Main functional workflows
Customer registration and login

Customer submits registration details.

System validates input and checks email uniqueness.

System hashes password and creates a Customer account.

On login, system verifies credentials and account status.

System issues access and refresh tokens.
Product purchase and checkout

Customer browses products and adds variants to cart.

Customer selects a delivery address and starts checkout.

Backend reloads current product prices and validates stock/coupon.

Backend calculates subtotal, GST, shipping and discount.

Backend reserves stock and creates an order with item/address/price snapshots.

Backend initiates Razorpay payment in test mode.

Backend verifies provider signature and captured state; only then confirms order.

System sends relevant notifications.
Order cancellation and return

Customer requests cancellation before dispatch or submits return within configured return window.

System checks ownership and lifecycle eligibility.

Authorized staff reviews where required.

System updates order/return state and releases/restocks inventory according to policy.

If a refund is due, refund is linked to the original captured payment and processed under payment rules.
Inventory adjustment

Authorized staff selects a product variant.

Staff submits adjustment quantity and reason.

System validates permission and resulting quantity.

System updates stock transactionally and records stock movement.

System recalculates low-stock status.
Payment reconciliation

Scheduled or authorized manual reconciliation selects unresolved payments/refunds.

System fetches provider status from Razorpay.

System compares provider and local references, amount, currency and state.

System records reconciliation result and discrepancies.

Authorized operator reviews unresolved mismatches.

API conventions
Convention Baseline
Versioning All routes use /api/v1/.
HTTP methods GET retrieve; POST create/action; PUT replace; PATCH partial update; DELETE delete/deactivate.
Success/error Consistent JSON envelopes.
Pagination page, page_size, total_records, total_pages.
Status codes 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500, 503.

Traceability and change control
Every FR must map in the RTM to approved User Stories, acceptance criteria, API/service components, database entities and test cases. Proposed technical mappings require design review. Changes to approved stories/business rules require documented approval.

Document status and delivery boundary

This document is Version 1.1, a revised draft pending review and approval. The initial delivery is a local-development demonstration and project-lead review on 31 December 2026. Production hosting and live payment processing are outside the initial delivery.

Open decisions
Exact GST classifications and rates.
Exact shipping charge and free-shipping threshold.
Exact return-window duration and calculation.
Final story-level priorities and story-to-FR mapping.
Detailed staff permission matrix.
Final payment/order state-transition and inventory reservation rules.



