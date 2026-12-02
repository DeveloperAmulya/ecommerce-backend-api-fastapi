# EPIC-07: Wishlist Management
**Document ID:** EC-AGILE-EPIC-07  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review

## 1. Epic Overview

**Business Objective:** Allow customers to save products for future purchases.

**Primary Actor:** Customer.

### Scope
1. Add products to a wishlist.
2. Remove wishlist products.
3. View saved products.
4. Prevent duplicate wishlist entries.
5. Move wishlist products to the shopping cart.
6. View current product availability.

### Common Business Rules

1. Only authenticated customers can manage their wishlists.
2. Each customer can have their own wishlist.
3. A customer cannot access another customer's wishlist.
4. A product can be saved only if it exists and satisfies the approved wishlist eligibility policy.
5. The same product must not appear more than once in the same customer's wishlist.
6. Wishlist entries do not reserve inventory.
7. Wishlist entries do not guarantee product prices.
8. Product availability must be retrieved from the current product and inventory records.
9. Moving an item to the cart must use the shopping cart functionality from EPIC-06.
10. Removing a wishlist item must not affect the product, inventory or cart.

---

# 2. Detailed User Stories

## US-WISH-001: Add Products to Wishlist

**User Story:**  
As a customer, I want to add products to my wishlist so that I can save them for later.

**Business Purpose:**  
Customers should be able to save products they are interested in purchasing in the future without adding them to the shopping cart.

### Definition of Ready (DoR)
- Customer authentication must be available.
- Product information must be available from EPIC-03.
- Wishlist ownership rules must be defined.
- Product eligibility rules must be established.
- Duplicate wishlist behavior must be agreed.
- Wishlist database relationships must be designed.

### Definition of Done (DoD)
- Authenticated customers can add eligible products to their wishlists.
- Product existence and eligibility are validated.
- Duplicate entries are prevented.
- Wishlist entries are associated with the authenticated customer.
- Database constraints protect against duplicate entries.
- Unit and integration tests pass.

### Acceptance Criteria
1. Only authenticated customers can add products to their wishlists.
2. The requested product must exist.
3. The product must satisfy the configured wishlist eligibility policy.
4. The system must associate the wishlist entry with the authenticated customer.
5. A customer must not be able to add an entry to another customer's wishlist.
6. The system must prevent duplicate entries for the same customer and product.
7. Adding a product to the wishlist must not reserve inventory.
8. Adding a product to the wishlist must not create a cart item.
9. The system must return the saved product information.
10. Invalid product references must return an appropriate error.

### Required Field Names

**Request fields:**
- `product_id`

**Response fields:**
- `wishlist_item_id`
- `wishlist_id`
- `product_id`
- `product_name`
- `message`
- `created_at`

**Database fields – wishlists:**
- `id`
- `customer_id`
- `created_at`
- `updated_at`

**Database fields – wishlist_items:**
- `id`
- `wishlist_id`
- `product_id`
- `created_at`

**Suggested API:**
- `POST /api/v1/wishlist/items`

**Suggested service methods:**
- `add_wishlist_item()`
- `validate_product_eligibility()`
- `get_or_create_customer_wishlist()`

**Dependencies:**
- EPIC-01: Authentication and Authorization
- EPIC-02: User and Address Management
- EPIC-03: Product Management
- EPIC-16: Application Architecture and Database Foundation

---

## US-WISH-002: Remove Wishlist Products

**User Story:**  
As a customer, I want to remove wishlist products so that I can manage saved items.

**Business Purpose:**  
Customers should be able to remove products they are no longer interested in purchasing.

### Definition of Ready (DoR)
- Wishlist creation and retrieval must be available.
- Wishlist item ownership rules must be defined.
- Wishlist item identification must be established.
- Removal behavior must be agreed.
- Product deletion and archival behavior must be considered.

### Definition of Done (DoD)
- Customers can remove their own wishlist entries.
- The system validates wishlist ownership.
- The selected entry is removed.
- Other wishlist entries remain unchanged.
- Removal does not modify product or inventory records.
- Unit and integration tests pass.

### Acceptance Criteria
1. An authenticated customer can remove a wishlist entry.
2. The requested wishlist item must exist.
3. The wishlist item must belong to the authenticated customer.
4. A customer cannot remove another customer's wishlist item.
5. The selected wishlist entry must no longer appear in the customer's wishlist.
6. Other wishlist entries must remain unchanged.
7. Removing a wishlist item must not delete the product.
8. Removing a wishlist item must not change inventory quantities.
9. Removing a wishlist item must not remove the corresponding product from the shopping cart.
10. Invalid wishlist item IDs must return an appropriate error.

### Required Field Names

**Path fields:**
- `wishlist_item_id`

**Response fields:**
- `wishlist_item_id`
- `message`
- `deleted_at` (only if soft deletion is selected)

**Database fields:**
- `id`
- `wishlist_id`
- `product_id`
- `created_at`

**Suggested API:**
- `DELETE /api/v1/wishlist/items/{wishlist_item_id}`

**Suggested service methods:**
- `remove_wishlist_item()`
- `validate_wishlist_item_ownership()`

**Dependencies:**
- US-WISH-001
- EPIC-01: Authentication and Authorization
- EPIC-03: Product Management

---

## US-WISH-003: View Wishlist

**User Story:**  
As a customer, I want to view my wishlist so that I can review saved products.

**Business Purpose:**  
Customers should be able to retrieve all their saved products and review relevant product information.

### Definition of Ready (DoR)
- Wishlist creation must be available.
- Wishlist item relationships must be designed.
- Customer ownership validation must be available.
- Product information retrieval must be available.
- Response structure and pagination requirements must be defined.
- Behavior for inactive or deleted products must be established.

### Definition of Done (DoD)
- Customers can retrieve their own wishlist.
- Only the authenticated customer's entries are returned.
- Product details are included in the response.
- Unavailable products are handled according to the approved policy.
- Empty wishlist responses are supported.
- Unit and integration tests pass.

### Acceptance Criteria
1. An authenticated customer can view their wishlist.
2. The system must identify the wishlist using the authenticated customer's identity.
3. Only that customer's saved products must be returned.
4. The response must include relevant product details.
5. The response must include product image information where available.
6. The response must include current product status and availability information where available.
7. Inactive or discontinued products must be represented according to the approved display policy.
8. An empty wishlist must return a valid empty response.
9. The API must not expose another customer's saved products.
10. Wishlist retrieval must support pagination if the configured wishlist size requires it.

### Required Field Names

**Query fields:**
- `page`
- `page_size`

**Response fields:**
- `wishlist_id`
- `customer_id`
- `items`
- `item_count`
- `created_at`
- `updated_at`

**Wishlist item response fields:**
- `wishlist_item_id`
- `product_id`
- `product_name`
- `product_description`
- `product_image`
- `product_status`
- `availability_status`
- `created_at`

**Suggested API:**
- `GET /api/v1/wishlist`

**Suggested service methods:**
- `get_customer_wishlist()`
- `get_wishlist_items()`
- `get_wishlist_product_details()`

**Dependencies:**
- US-WISH-001
- EPIC-01: Authentication and Authorization
- EPIC-03: Product Management
- EPIC-05: Inventory Management

---

## US-WISH-004: Prevent Duplicate Wishlist Entries

**User Story:**  
As the system, I want to prevent duplicate wishlist entries so that saved products are not repeated.

**Business Purpose:**  
A customer should not see the same product repeatedly in their wishlist when they submit multiple add requests.

### Definition of Ready (DoR)
- Wishlist ownership model must be established.
- Product identification rules must be defined.
- Duplicate detection behavior must be agreed.
- Database uniqueness constraints must be designed.
- Concurrent add-request scenarios must be considered.

### Definition of Done (DoD)
- Duplicate entries are prevented at application level.
- Database constraints enforce uniqueness.
- Concurrent requests cannot create duplicate entries.
- Duplicate requests return a consistent response.
- Unit and integration tests cover repeated and concurrent requests.

### Acceptance Criteria
1. The same product must not appear more than once in one customer's wishlist.
2. The system must check whether the product already exists in the customer's wishlist.
3. If the product already exists, the system must not create another entry.
4. Repeated add requests must not create duplicate records.
5. Duplicate prevention must be enforced at database level.
6. Concurrent requests for the same customer and product must not create duplicate entries.
7. The API must return a consistent response when a duplicate request is submitted.
8. The same product may appear in different customers' wishlists.
9. Duplicate prevention must not affect other customers' wishlist entries.

### Required Field Names

**Internal fields:**
- `wishlist_id`
- `customer_id`
- `product_id`

**Database fields:**
- `id`
- `wishlist_id`
- `product_id`
- `created_at`

**Suggested database constraint:**
- Unique constraint on `(wishlist_id, product_id)`.

**Suggested service methods:**
- `check_existing_wishlist_item()`
- `prevent_duplicate_wishlist_entry()`

**Dependencies:**
- US-WISH-001
- EPIC-16: Application Architecture and Database Foundation
- EPIC-17: Quality Assurance and Performance

---

## US-WISH-005: Move Wishlist Products to Cart

**User Story:**  
As a customer, I want to move wishlist products to cart so that I can purchase them.

**Business Purpose:**  
Customers should be able to select a saved product and add it to their shopping cart without manually searching for it again.

### Definition of Ready (DoR)
- Wishlist retrieval must be available.
- Shopping cart functionality from EPIC-06 must be available.
- Product-to-variant selection rules must be defined.
- Product eligibility rules must be established.
- Inventory validation behavior must be documented.
- Existing cart item behavior must be agreed.
- Wishlist removal after a successful move must be decided.

### Definition of Done (DoD)
- Customers can select eligible wishlist products for cart addition.
- Product status and variant eligibility are validated.
- Inventory availability is checked according to cart rules.
- Cart operations reuse EPIC-06 functionality.
- Existing cart lines are handled without duplication.
- Wishlist entries follow the approved retention/removal policy.
- Tests cover available, unavailable and invalid products.

### Acceptance Criteria
1. An authenticated customer can move an eligible wishlist product to their cart.
2. The wishlist item must belong to the authenticated customer.
3. The product must exist and be eligible for purchase.
4. If a product has multiple variants, the customer must select the required sellable variant before adding it to the cart.
5. The system must validate the selected variant's status.
6. The system must check current inventory availability according to EPIC-06 and EPIC-05 rules.
7. The cart operation must reuse the existing cart service instead of duplicating cart business logic.
8. The default quantity must be one unless the customer specifies another valid quantity.
9. If the same variant already exists in the cart, the existing cart quantity must be updated according to EPIC-06 rules.
10. Moving an item to the cart must not reserve inventory.
11. If the product is unavailable, the system must inform the customer and must not add it as a purchasable cart line.
12. The wishlist entry must be retained or removed according to the approved business policy.
13. A failed cart operation must not incorrectly remove the wishlist entry.

### Required Field Names

**Path fields:**
- `wishlist_item_id`

**Request fields:**
- `variant_id`
- `quantity`

**Response fields:**
- `wishlist_item_id`
- `cart_id`
- `cart_item_id`
- `product_id`
- `variant_id`
- `quantity`
- `message`
- `availability_status`

**Suggested API:**
- `POST /api/v1/wishlist/items/{wishlist_item_id}/move-to-cart`

**Suggested service methods:**
- `move_wishlist_item_to_cart()`
- `validate_wishlist_product()`
- `validate_variant_availability()`
- `add_cart_item()`

**Dependencies:**
- US-WISH-001
- US-WISH-003
- EPIC-03: Product Management
- EPIC-05: Inventory Management
- EPIC-06: Shopping Cart Management

---

## US-WISH-006: View Wishlist Product Availability

**User Story:**  
As a customer, I want to see wishlist product availability so that I know whether a product can be purchased.

**Business Purpose:**  
A saved product may become unavailable after being added to the wishlist. Customers should see current availability rather than relying on old information.

### Definition of Ready (DoR)
- Wishlist retrieval must be available.
- Product status must be available from EPIC-03.
- Inventory availability must be available from EPIC-05.
- Availability response states must be defined.
- Rules for inactive, discontinued and out-of-stock products must be documented.

### Definition of Done (DoD)
- Wishlist availability is retrieved from current product and inventory data.
- Availability is not treated as a stored guarantee.
- Unavailable and inactive products are clearly identified.
- Customers can distinguish unavailable products from available products.
- Tests cover inventory and product-status changes.

### Acceptance Criteria
1. The system must display current availability for saved products.
2. Availability must be obtained from the current product and inventory records.
3. The system must distinguish available and unavailable products.
4. Inactive or discontinued products must not be represented as purchasable.
5. The system must calculate availability using the inventory rules from EPIC-05.
6. Wishlist availability must not reserve stock.
7. Wishlist availability must not guarantee that stock will remain available during checkout.
8. The system must refresh availability when the wishlist is retrieved or when an appropriate refresh is requested.
9. Customers must receive clear availability information.
10. Final stock validation must still occur during checkout.

### Required Field Names

**Query fields:**
- `wishlist_item_id` (optional, if retrieving one item's availability)

**Response fields:**
- `product_id`
- `variant_id` (where availability is variant-specific)
- `product_status`
- `availability_status`
- `available_quantity` (only if the public availability policy permits showing the quantity)
- `is_available`
- `last_checked_at`

**Suggested APIs:**
- `GET /api/v1/wishlist/availability`
- `GET /api/v1/wishlist/items/{wishlist_item_id}/availability`

**Suggested service methods:**
- `get_wishlist_availability()`
- `validate_product_status()`
- `get_current_inventory_availability()`

**Dependencies:**
- US-WISH-003
- EPIC-03: Product Management
- EPIC-05: Inventory Management

---

# 3. Proposed Database Design

The following tables are proposed for EPIC-07. Final names, constraints and relationships must be confirmed during database design.

## 3.1 wishlists

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| customer_id | UUID | Wishlist owner |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

Suggested constraints:
- Foreign key to customers.
- Unique constraint on `customer_id` if the design allows one wishlist per customer.

## 3.2 wishlist_items

| Field | Suggested Type | Purpose |
|---|---|---|
| id | UUID | Primary key |
| wishlist_id | UUID | Parent wishlist |
| product_id | UUID | Saved product |
| created_at | TIMESTAMPTZ | Date added |

Suggested constraints:
- Foreign key to wishlists.
- Foreign key to products.
- Unique constraint on `(wishlist_id, product_id)`.

### Important Product Variant Design Note

The supplied stories refer to saving **products**, not individual product variants.

Recommended initial design:
- Save the product at wishlist level.
- When moving a product to the cart, require the customer to select a sellable variant if the product has multiple variants.
- If a product has exactly one default sellable variant, the system may select it automatically.

This keeps wishlist behavior simple while preserving the variant-level inventory model from EPIC-03 and EPIC-05.

---

# 4. Suggested API Summary

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/wishlist/items` | Add a product |
| DELETE | `/api/v1/wishlist/items/{wishlist_item_id}` | Remove a saved product |
| GET | `/api/v1/wishlist` | View wishlist |
| POST | `/api/v1/wishlist/items/{wishlist_item_id}/move-to-cart` | Move product to cart |
| GET | `/api/v1/wishlist/availability` | Retrieve availability |
| GET | `/api/v1/wishlist/items/{wishlist_item_id}/availability` | Retrieve one item's availability |

---

# 5. Cross-Story Dependencies

| User Story | Dependencies | Reason |
|---|---|---|
| US-WISH-001 | EPIC-01, EPIC-03, EPIC-16 | Authentication, product validation and persistence |
| US-WISH-002 | US-WISH-001, EPIC-01 | Wishlist item ownership |
| US-WISH-003 | US-WISH-001, EPIC-03, EPIC-05 | Product details and current availability |
| US-WISH-004 | US-WISH-001, EPIC-16, EPIC-17 | Database uniqueness and concurrency tests |
| US-WISH-005 | US-WISH-001, EPIC-03, EPIC-05, EPIC-06 | Product eligibility, stock and cart integration |
| US-WISH-006 | US-WISH-003, EPIC-03, EPIC-05 | Current product and inventory status |

---

# 6. Common Definition of Ready

Before implementation:
1. User-story intent is clear.
2. Acceptance criteria are reviewed.
3. Wishlist ownership rules are agreed.
4. Product eligibility rules are defined.
5. API request and response fields are documented.
6. Database relationships and constraints are understood.
7. Dependencies on product, inventory and cart modules are identified.
8. Negative scenarios and authorization cases are considered.
9. Testing requirements are documented.

# 7. Common Definition of Done

A story is complete only when:
1. Implementation follows the modular monolith architecture.
2. Business logic is implemented in the service layer.
3. Pydantic schemas validate request and response data.
4. SQLAlchemy database operations are implemented correctly.
5. PostgreSQL constraints and migrations are included where required.
6. Customer ownership and authorization are enforced.
7. Unit and integration tests pass.
8. Relevant edge cases are covered.
9. API documentation is updated.
10. No unresolved critical defects remain.
11. Code review is completed.
12. Git changes are committed and pushed.
13. Acceptance criteria are verified.

---

# 8. Review Status

**EPIC-07: Wishlist Management**

- Total user stories: 6
- Detailed drafts prepared: 6
- Story points: Not assigned
- Sprint allocation: Not assigned
- Implementation status: Not started
- Review status: Pending individual story review

The stories must be reviewed and approved individually before implementation.