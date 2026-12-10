



EPIC-07: Wishlist Management
Document ID: EC-AGILE-EPIC-07
Version: 1.1
Status: Approved User Story Baseline – Microservices Alignment Revision

Architecture Allocation and Boundaries
Owning component: Wishlist Service.

Wishlist Service owns wishlist records and entries. Product details and availability are obtained from Catalog and Inventory services through APIs. Wishlist records do not reserve stock or guarantee prices, and moving an item to cart uses Cart Service APIs.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

1. Epic Overview
Business Objective: Allow customers to save products for future purchases.

Primary Actor: Customer.

Scope
Add products to a wishlist.
Remove wishlist products.
View saved products.
Prevent duplicate wishlist entries.
Move wishlist products to the shopping cart.
View current product availability.
Common Business Rules
Only authenticated customers can manage their wishlists.
Each customer can have their own wishlist.
A customer cannot access another customer's wishlist.
A product can be saved only if it exists and satisfies the approved wishlist eligibility policy.
The same product must not appear more than once in the same customer's wishlist.
Wishlist entries do not reserve inventory.
Wishlist entries do not guarantee product prices.
Product availability must be retrieved from the current product and inventory records.
Moving an item to the cart must use the shopping cart functionality from EPIC-06.
Removing a wishlist item must not affect the product, inventory or cart.
2. Detailed User Stories
US-WISH-001: Add Products to Wishlist
User Story:
As a customer, I want to add products to my wishlist so that I can save them for later.

Business Purpose:
Customers should be able to save products they are interested in purchasing in the future without adding them to the shopping cart.

Definition of Ready (DoR)
Customer authentication must be available.
Product information must be available from EPIC-03.
Wishlist ownership rules must be defined.
Product eligibility rules must be established.
Duplicate wishlist behavior must be agreed.
Wishlist database relationships must be designed.
Definition of Done (DoD)
Authenticated customers can add eligible products to their wishlists.
Product existence and eligibility are validated.
Duplicate entries are prevented.
Wishlist entries are associated with the authenticated customer.
Database constraints protect against duplicate entries.
Unit and integration tests pass.
Acceptance Criteria
Only authenticated customers can add products to their wishlists.
The requested product must exist.
The product must satisfy the configured wishlist eligibility policy.
The system must associate the wishlist entry with the authenticated customer.
A customer must not be able to add an entry to another customer's wishlist.
The system must prevent duplicate entries for the same customer and product.
Adding a product to the wishlist must not reserve inventory.
Adding a product to the wishlist must not create a cart item.
The system must return the saved product information.
Invalid product references must return an appropriate error.
Required Field Names
Request fields:

product_id
Response fields:

wishlist_item_id
wishlist_id
product_id
product_name
message
created_at
Database fields – wishlists:

id
customer_id
created_at
updated_at
Database fields – wishlist_items:

id
wishlist_id
product_id
created_at
Suggested API:

POST /api/v1/wishlist/items
Suggested service methods:

add_wishlist_item()
validate_product_eligibility()
get_or_create_customer_wishlist()
Dependencies:

EPIC-01: Authentication and Authorization
EPIC-02: User and Address Management
EPIC-03: Product Management
EPIC-16: Application Architecture and Database Foundation
US-WISH-002: Remove Wishlist Products
User Story:
As a customer, I want to remove wishlist products so that I can manage saved items.

Business Purpose:
Customers should be able to remove products they are no longer interested in purchasing.

Definition of Ready (DoR)
Wishlist creation and retrieval must be available.
Wishlist item ownership rules must be defined.
Wishlist item identification must be established.
Removal behavior must be agreed.
Product deletion and archival behavior must be considered.
Definition of Done (DoD)
Customers can remove their own wishlist entries.
The system validates wishlist ownership.
The selected entry is removed.
Other wishlist entries remain unchanged.
Removal does not modify product or inventory records.
Unit and integration tests pass.
Acceptance Criteria
An authenticated customer can remove a wishlist entry.
The requested wishlist item must exist.
The wishlist item must belong to the authenticated customer.
A customer cannot remove another customer's wishlist item.
The selected wishlist entry must no longer appear in the customer's wishlist.
Other wishlist entries must remain unchanged.
Removing a wishlist item must not delete the product.
Removing a wishlist item must not change inventory quantities.
Removing a wishlist item must not remove the corresponding product from the shopping cart.
Invalid wishlist item IDs must return an appropriate error.
Required Field Names
Path fields:

wishlist_item_id
Response fields:

wishlist_item_id
message
deleted_at (only if soft deletion is selected)
Database fields:

id
wishlist_id
product_id
created_at
Suggested API:

DELETE /api/v1/wishlist/items/{wishlist_item_id}
Suggested service methods:

remove_wishlist_item()
validate_wishlist_item_ownership()
Dependencies:

US-WISH-001
EPIC-01: Authentication and Authorization
EPIC-03: Product Management
US-WISH-003: View Wishlist
User Story:
As a customer, I want to view my wishlist so that I can review saved products.

Business Purpose:
Customers should be able to retrieve all their saved products and review relevant product information.

Definition of Ready (DoR)
Wishlist creation must be available.
Wishlist item relationships must be designed.
Customer ownership validation must be available.
Product information retrieval must be available.
Response structure and pagination requirements must be defined.
Behavior for inactive or deleted products must be established.
Definition of Done (DoD)
Customers can retrieve their own wishlist.
Only the authenticated customer's entries are returned.
Product details are included in the response.
Unavailable products are handled according to the approved policy.
Empty wishlist responses are supported.
Unit and integration tests pass.
Acceptance Criteria
An authenticated customer can view their wishlist.
The system must identify the wishlist using the authenticated customer's identity.
Only that customer's saved products must be returned.
The response must include relevant product details.
The response must include product image information where available.
The response must include current product status and availability information where available.
Inactive or discontinued products must be represented according to the approved display policy.
An empty wishlist must return a valid empty response.
The API must not expose another customer's saved products.
Wishlist retrieval must support pagination if the configured wishlist size requires it.
Required Field Names
Query fields:

page
page_size
Response fields:

wishlist_id
customer_id
items
item_count
created_at
updated_at
Wishlist item response fields:

wishlist_item_id
product_id
product_name
product_description
product_image
product_status
availability_status
created_at
Suggested API:

GET /api/v1/wishlist
Suggested service methods:

get_customer_wishlist()
get_wishlist_items()
get_wishlist_product_details()
Dependencies:

US-WISH-001
EPIC-01: Authentication and Authorization
EPIC-03: Product Management
EPIC-05: Inventory Management
US-WISH-004: Prevent Duplicate Wishlist Entries
User Story:
As the system, I want to prevent duplicate wishlist entries so that saved products are not repeated.

Business Purpose:
A customer should not see the same product repeatedly in their wishlist when they submit multiple add requests.

Definition of Ready (DoR)
Wishlist ownership model must be established.
Product identification rules must be defined.
Duplicate detection behavior must be agreed.
Database uniqueness constraints must be designed.
Concurrent add-request scenarios must be considered.
Definition of Done (DoD)
Duplicate entries are prevented at application level.
Database constraints enforce uniqueness.
Concurrent requests cannot create duplicate entries.
Duplicate requests return a consistent response.
Unit and integration tests cover repeated and concurrent requests.
Acceptance Criteria
The same product must not appear more than once in one customer's wishlist.
The system must check whether the product already exists in the customer's wishlist.
If the product already exists, the system must not create another entry.
Repeated add requests must not create duplicate records.
Duplicate prevention must be enforced at database level.
Concurrent requests for the same customer and product must not create duplicate entries.
The API must return a consistent response when a duplicate request is submitted.
The same product may appear in different customers' wishlists.
Duplicate prevention must not affect other customers' wishlist entries.
Required Field Names
Internal fields:

wishlist_id
customer_id
product_id
Database fields:

id
wishlist_id
product_id
created_at
Suggested database constraint:

Unique constraint on (wishlist_id, product_id).
Suggested service methods:

check_existing_wishlist_item()
prevent_duplicate_wishlist_entry()
Dependencies:

US-WISH-001
EPIC-16: Application Architecture and Database Foundation
EPIC-17: Quality Assurance and Performance
US-WISH-005: Move Wishlist Products to Cart
User Story:
As a customer, I want to move wishlist products to cart so that I can purchase them.

Business Purpose:
Customers should be able to select a saved product and add it to their shopping cart without manually searching for it again.

Definition of Ready (DoR)
Wishlist retrieval must be available.
Shopping cart functionality from EPIC-06 must be available.
Product-to-variant selection rules must be defined.
Product eligibility rules must be established.
Inventory validation behavior must be documented.
Existing cart item behavior must be agreed.
Wishlist removal after a successful move must be decided.
Definition of Done (DoD)
Customers can select eligible wishlist products for cart addition.
Product status and variant eligibility are validated.
Inventory availability is checked according to cart rules.
Cart operations reuse EPIC-06 functionality.
Existing cart lines are handled without duplication.
Wishlist entries follow the approved retention/removal policy.
Tests cover available, unavailable and invalid products.
Acceptance Criteria
An authenticated customer can move an eligible wishlist product to their cart.
The wishlist item must belong to the authenticated customer.
The product must exist and be eligible for purchase.
If a product has multiple variants, the customer must select the required sellable variant before adding it to the cart.
The system must validate the selected variant's status.
The system must check current inventory availability according to EPIC-06 and EPIC-05 rules.
The cart operation must reuse the existing cart service instead of duplicating cart business logic.
The default quantity must be one unless the customer specifies another valid quantity.
If the same variant already exists in the cart, the existing cart quantity must be updated according to EPIC-06 rules.
Moving an item to the cart must not reserve inventory.
If the product is unavailable, the system must inform the customer and must not add it as a purchasable cart line.
The wishlist entry must be retained or removed according to the approved business policy.
A failed cart operation must not incorrectly remove the wishlist entry.
Required Field Names
Path fields:

wishlist_item_id
Request fields:

variant_id
quantity
Response fields:

wishlist_item_id
cart_id
cart_item_id
product_id
variant_id
quantity
message
availability_status
Suggested API:

POST /api/v1/wishlist/items/{wishlist_item_id}/move-to-cart
Suggested service methods:

move_wishlist_item_to_cart()
validate_wishlist_product()
validate_variant_availability()
add_cart_item()
Dependencies:

US-WISH-001
US-WISH-003
EPIC-03: Product Management
EPIC-05: Inventory Management
EPIC-06: Shopping Cart Management
US-WISH-006: View Wishlist Product Availability
User Story:
As a customer, I want to see wishlist product availability so that I know whether a product can be purchased.

Business Purpose:
A saved product may become unavailable after being added to the wishlist. Customers should see current availability rather than relying on old information.

Definition of Ready (DoR)
Wishlist retrieval must be available.
Product status must be available from EPIC-03.
Inventory availability must be available from EPIC-05.
Availability response states must be defined.
Rules for inactive, discontinued and out-of-stock products must be documented.
Definition of Done (DoD)
Wishlist availability is retrieved from current product and inventory data.
Availability is not treated as a stored guarantee.
Unavailable and inactive products are clearly identified.
Customers can distinguish unavailable products from available products.
Tests cover inventory and product-status changes.
Acceptance Criteria
The system must display current availability for saved products.
Availability must be obtained from the current product and inventory records.
The system must distinguish available and unavailable products.
Inactive or discontinued products must not be represented as purchasable.
The system must calculate availability using the inventory rules from EPIC-05.
Wishlist availability must not reserve stock.
Wishlist availability must not guarantee that stock will remain available during checkout.
The system must refresh availability when the wishlist is retrieved or when an appropriate refresh is requested.
Customers must receive clear availability information.
Final stock validation must still occur during checkout.
Required Field Names
Query fields:

wishlist_item_id (optional, if retrieving one item's availability)
Response fields:

product_id
variant_id (where availability is variant-specific)
product_status
availability_status
available_quantity (only if the public availability policy permits showing the quantity)
is_available
last_checked_at
Suggested APIs:

GET /api/v1/wishlist/availability
GET /api/v1/wishlist/items/{wishlist_item_id}/availability
Suggested service methods:

get_wishlist_availability()
validate_product_status()
get_current_inventory_availability()
Dependencies:

US-WISH-003
EPIC-03: Product Management
EPIC-05: Inventory Management
3. Proposed Database Design
The following tables are proposed for EPIC-07. Final names, constraints and relationships must be confirmed during database design.

3.1 wishlists
Field	Suggested Type	Purpose
id	UUID	Primary key
customer_id	UUID	Wishlist owner
created_at	TIMESTAMPTZ	Creation timestamp
updated_at	TIMESTAMPTZ	Last update timestamp
Suggested constraints:

Logical reference to User Service customer ID; validate through User Service API. Do not create a cross-service foreign key.
Unique constraint on customer_id if the design allows one wishlist per customer.
3.2 wishlist_items
Field	Suggested Type	Purpose
id	UUID	Primary key
wishlist_id	UUID	Parent wishlist
product_id	UUID	Saved product
created_at	TIMESTAMPTZ	Date added
Suggested constraints:

Foreign key to wishlists.
Logical reference to Catalog Service product ID; validate through Catalog Service API. Do not create a cross-service foreign key.
Unique constraint on (wishlist_id, product_id).
Important Product Variant Design Note
The supplied stories refer to saving products, not individual product variants.

Recommended initial design:

Save the product at wishlist level.
When moving a product to the cart, require the customer to select a sellable variant if the product has multiple variants.
If a product has exactly one default sellable variant, the system may select it automatically.
This keeps wishlist behavior simple while preserving the variant-level inventory model from EPIC-03 and EPIC-05.

4. Suggested API Summary
Method	Endpoint	Purpose
POST	/api/v1/wishlist/items	Add a product
DELETE	/api/v1/wishlist/items/{wishlist_item_id}	Remove a saved product
GET	/api/v1/wishlist	View wishlist
POST	/api/v1/wishlist/items/{wishlist_item_id}/move-to-cart	Move product to cart
GET	/api/v1/wishlist/availability	Retrieve availability
GET	/api/v1/wishlist/items/{wishlist_item_id}/availability	Retrieve one item's availability
5. Cross-Story Dependencies
User Story	Dependencies	Reason
US-WISH-001	EPIC-01, EPIC-03, EPIC-16	Authentication, product validation and persistence
US-WISH-002	US-WISH-001, EPIC-01	Wishlist item ownership
US-WISH-003	US-WISH-001, EPIC-03, EPIC-05	Product details and current availability
US-WISH-004	US-WISH-001, EPIC-16, EPIC-17	Database uniqueness and concurrency tests
US-WISH-005	US-WISH-001, EPIC-03, EPIC-05, EPIC-06	Product eligibility, stock and cart integration
US-WISH-006	US-WISH-003, EPIC-03, EPIC-05	Current product and inventory status
6. Common Definition of Ready
Before implementation:

User-story intent is clear.
Acceptance criteria are reviewed.
Wishlist ownership rules are agreed.
Product eligibility rules are defined.
API request and response fields are documented.
Database relationships and constraints are understood.
Dependencies on product, inventory and cart modules are identified.
Negative scenarios and authorization cases are considered.
Testing requirements are documented.
7. Common Definition of Done
A story is complete only when:

Implementation follows the approved microservices architecture and service ownership boundaries.
Business logic is implemented in the service layer.
Pydantic schemas validate request and response data.
SQLAlchemy database operations are implemented correctly.
PostgreSQL constraints and migrations are included where required.
Customer ownership and authorization are enforced.
Unit and integration tests pass.
Relevant edge cases are covered.
API documentation is updated.
No unresolved critical defects remain.
Code review is completed.
Git changes are committed and pushed.
Acceptance criteria are verified.
8. Review Status
EPIC-07: Wishlist Management

Total user stories: 6
Detailed drafts prepared: 6
Story points: Not assigned
Sprint allocation: Not assigned
Implementation status: Not started
Review status: Approved and locked user-story baseline
The approved user-story baseline is locked. Future changes to story IDs, intent or acceptance criteria require explicit change control.




