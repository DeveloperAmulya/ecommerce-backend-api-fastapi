# EPIC-03: Product Management

**Epic ID:** EPIC-03  
**Epic Priority:** P0 – Critical  
**Epic Name:** Product Management  
**Business Objective:** Enable the company to manage its complete product catalog, variants, images and prices.  
**Primary Actors:** Admin, Catalog Manager, Customer.  
**Total User Stories:** 15  
**Related Epics:** EPIC-04 Category Management, EPIC-05 Inventory Management, EPIC-10 Coupon and Discount Management, EPIC-13 Pricing, Tax and Shipping.

**Technology Context:** Python, FastAPI, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, Psycopg 3, Docker, Django Admin.

**Architecture:** Modular Monolith. FastAPI owns product catalog APIs and business logic. Django Admin will provide an internal interface through protected backend capabilities.

---

# US-PROD-001 – Create Products

## User Story

As an administrator, I want to create products so that they can be listed for sale.

## Definition of Ready (DoR)

- Product creation workflow is documented.
- Product mandatory and optional fields are identified.
- Product name, description and slug rules are defined.
- Product-to-category relationship is understood.
- Product status and publishing workflow are documented.
- Product and variant responsibilities are distinguished.
- Initial product pricing rules are identified.
- SKU handling is understood and linked to US-PROD-012.
- Product image handling requirements are identified.
- Database relationships and constraints are designed.
- Product creation API request and response structures are agreed.
- Administrator and Catalog Manager permissions are defined.
- Dependencies on EPIC-04 Category Management are identified.

## Definition of Done (DoD)

- Product creation API is implemented.
- Pydantic request and response schemas are created.
- Product service and repository operations are implemented.
- Required field and business validations are implemented.
- Product records are persisted successfully in PostgreSQL.
- Product category relationships are validated.
- Product creation permissions are enforced.
- Default product status is assigned according to the approved workflow.
- Product creation does not automatically create inventory records unless explicitly included in the agreed design.
- Duplicate or invalid product identifiers are handled.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator or Catalog Manager can create a product.
2. Product creation requires all mandatory fields.
3. Product name must satisfy configured length and validation rules.
4. Product description must satisfy configured validation rules.
5. The selected category must exist and be eligible for product assignment.
6. Product slug must follow the configured uniqueness rules.
7. Product status must use a supported value.
8. Invalid product data is rejected.
9. Unauthorized users cannot create products.
10. Successfully created products receive a unique database identifier.
11. Product creation returns the newly created product information.
12. A product in DRAFT status must not appear in normal customer listings.
13. Product creation must not create duplicate product records when a request is retried according to the agreed API behavior.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| name | Product display name | Request |
| slug | URL-friendly product identifier | Request or generated |
| description | Detailed product description | Request |
| short_description | Short product summary | Optional request |
| category_id | Associated category identifier | Request |
| brand_name | Product brand | Optional request |
| product_status | Product lifecycle status | Request or default |
| id | Unique product identifier | Database-generated |
| created_by | Administrator who created the product | Authentication context |
| created_at | Product creation timestamp | Database |
| updated_at | Last update timestamp | Database |

**Suggested API:** `POST /api/v1/admin/products`

**Important design rule:** Product-level information and variant-level information should be stored separately. A product may have multiple sellable variants.

---

# US-PROD-002 – Update Product Information

## User Story

As an administrator, I want to update product information so that the catalog stays accurate.

## Definition of Ready (DoR)

- Product update workflow is documented.
- Editable and non-editable product fields are identified.
- Partial update behavior is defined.
- Product ownership and identifier handling are understood.
- Category update rules are documented.
- Product status update rules are identified.
- SKU and variant changes are handled separately.
- Historical order references and product snapshots are considered.
- Validation rules for each editable field are documented.
- API request and response structures are agreed.

## Definition of Done (DoD)

- Product update API is implemented.
- Only permitted fields can be updated.
- Pydantic validation is implemented.
- Product existence is checked before update.
- Category changes are validated.
- Product and variant data are not unintentionally overwritten.
- Historical order information remains unchanged.
- Product update timestamps are maintained.
- Invalid updates do not partially modify records.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can update an existing product.
2. Only permitted product fields can be modified through the product update API.
3. Invalid field values are rejected.
4. A customer cannot update product information.
5. Updating a category requires the new category to exist and be eligible.
6. Product identifiers and system-managed fields cannot be modified directly.
7. Variant information is updated through the appropriate variant operations.
8. Updating product information does not modify historical order-item snapshots.
9. The `updated_at` timestamp changes after a successful update.
10. Invalid requests do not partially update the product.
11. Updating a product does not automatically publish it unless the requested status transition is explicitly allowed.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product being updated | Path parameter |
| name | Updated product name | Optional request |
| slug | Updated product slug | Optional request |
| description | Updated product description | Optional request |
| short_description | Updated short description | Optional request |
| category_id | Updated category identifier | Optional request |
| brand_name | Updated brand | Optional request |
| product_status | Updated lifecycle status | Optional request |
| updated_by | Administrator performing update | Authentication context |
| updated_at | Last update timestamp | Database |

**Suggested API:** `PATCH /api/v1/admin/products/{product_id}`

---

# US-PROD-003 – Soft-Delete Products

## User Story

As an administrator, I want to soft-delete products so that discontinued items are removed from normal listings without losing history.

## Definition of Ready (DoR)

- Product deletion workflow is documented.
- Soft deletion behavior is defined.
- Physical deletion restrictions are documented.
- Product references from order items are identified.
- Product variant and inventory relationships are considered.
- Active orders and pending transactions are considered.
- Product visibility rules after deletion are defined.
- Restoration or reactivation policy is clarified.
- Administrator permissions are identified.
- Database soft-deletion fields are agreed.

## Definition of Done (DoD)

- Product soft-delete API is implemented.
- Only authorized administrators can delete products.
- Product deletion updates the approved deletion status or timestamp.
- Deleted products are excluded from normal customer listings.
- Historical order information remains accessible.
- Product and variant records are preserved according to retention policy.
- Inventory and active-order dependencies are handled safely.
- Repeated deletion requests are handled consistently.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can soft-delete a product.
2. A product is not physically removed from PostgreSQL through the normal deletion operation.
3. Deleted products are hidden from normal customer product listings.
4. Deleted products cannot be added to new carts or new orders.
5. Existing order-item records remain available.
6. Historical order-item product information is not modified or deleted.
7. Product deletion is recorded with a timestamp and responsible administrator.
8. Products referenced by active orders are handled according to the approved business policy.
9. Unauthorized users cannot delete products.
10. Repeated deletion requests return a consistent response.
11. Restoration, if supported, follows the approved product lifecycle rules.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product being deleted | Path parameter |
| is_deleted | Indicates soft-deleted status | Database |
| deleted_at | Deletion timestamp | Database |
| deleted_by | Administrator who deleted the product | Authentication context |
| deletion_reason | Reason for deletion | Optional request |
| product_status | Product lifecycle status | Database |
| updated_at | Last update timestamp | Database |

**Suggested API:** `DELETE /api/v1/admin/products/{product_id}`

**Important business rule:** Product deletion must preserve historical order information. Consider whether deletion should also disable all associated variants and prevent future purchases.

---

# US-PROD-004 – View Product Details

## User Story

As a customer, I want to view product details so that I can make purchasing decisions.

## Definition of Ready (DoR)

- Customer-facing product detail requirements are documented.
- Product information displayed to customers is identified.
- Product variant information is identified.
- Product image display requirements are defined.
- Price display rules are understood.
- Product availability integration with EPIC-05 is identified.
- Product visibility and status rules are documented.
- Product detail response structure is agreed.
- Historical or inactive product visibility rules are clarified.

## Definition of Done (DoD)

- Product detail API is implemented.
- Product existence and visibility are validated.
- Product information is retrieved successfully.
- Associated variants are returned.
- Associated product images are returned.
- Customer-visible pricing information is returned according to the pricing rules.
- Availability information is integrated according to the agreed inventory contract.
- Internal administrative fields are not exposed.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. A customer can retrieve details for an eligible product.
2. The response contains the product's name and description.
3. The response includes associated product images.
4. The response includes available variants.
5. The response includes relevant price information.
6. Product availability is returned for each sellable variant where supported.
7. Draft, inactive and soft-deleted products are not accessible through normal customer product detail APIs.
8. Invalid product identifiers return an appropriate not-found response.
9. Administrative-only fields are not exposed.
10. Product detail retrieval does not modify product or inventory records.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product identifier | Path parameter |
| name | Product name | Database |
| slug | Product URL identifier | Database |
| description | Product description | Database |
| short_description | Short product summary | Database |
| category_id | Product category | Database |
| brand_name | Product brand | Database |
| product_status | Product status | Database |
| images | Product image collection | Related records |
| variants | Product variant collection | Related records |
| mrp | Maximum retail price | Variant/pricing data |
| selling_price | Current selling price | Variant/pricing data |
| availability_status | Availability indicator | Inventory service |
| created_at | Product creation timestamp | Database |

**Suggested API:** `GET /api/v1/products/{product_id}`

---

# US-PROD-005 – Browse Products

## User Story

As a customer, I want to browse products so that I can discover available items.

## Definition of Ready (DoR)

- Customer product listing requirements are documented.
- Product eligibility and visibility rules are defined.
- Default listing behavior is agreed.
- Product category and image relationships are understood.
- Listing response fields are identified.
- Pagination behavior is defined and linked to US-PROD-009.
- Product availability display rules are identified.
- Default sorting behavior is agreed.
- Query performance and database indexing requirements are considered.

## Definition of Done (DoD)

- Customer product listing API is implemented.
- Only eligible products are returned.
- Product listing supports the agreed response structure.
- Product summary information is returned.
- Product images and relevant variant/pricing summaries are included where appropriate.
- Pagination integration is implemented.
- Database queries are optimized for the agreed catalog size.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Customers can browse eligible products without administrative permissions.
2. Only products in customer-visible lifecycle states are returned.
3. Soft-deleted products are excluded.
4. Draft and inactive products are excluded.
5. Product listing returns relevant product summary information.
6. Product images and customer-facing pricing information are returned according to the response contract.
7. Product availability is displayed according to the agreed inventory integration.
8. The API supports pagination.
9. Empty catalogs return a valid empty result rather than an error.
10. Listing results do not expose internal administrative fields.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| page | Requested page number | Query parameter |
| page_size | Number of products per page | Query parameter |
| category_id | Optional category filter | Query parameter |
| name | Product name | Database |
| slug | Product URL identifier | Database |
| short_description | Product summary | Database |
| primary_image | Main product image | Related records |
| starting_price | Lowest eligible variant price, if supported | Derived |
| product_status | Product lifecycle status | Database |
| availability_status | Product availability summary | Inventory-derived |
| total_records | Total matching products | Response |
| total_pages | Total result pages | Response |

**Suggested API:** `GET /api/v1/products`

---

# US-PROD-006 – Search Products

## User Story

As a customer, I want to search products by name, SKU or keyword so that I can find products quickly.

## Definition of Ready (DoR)

- Supported search fields are documented.
- Search behavior and matching strategy are defined.
- Product name and SKU relationships are understood.
- Keyword normalization rules are agreed.
- Case-insensitive search behavior is defined.
- Search result visibility rules are identified.
- Search query limits and validation rules are documented.
- Database indexes and search performance requirements are considered.
- SKU search behavior across product variants is clarified.

## Definition of Done (DoD)

- Product search API is implemented.
- Search query validation is implemented.
- Product name, SKU and keyword matching are supported according to the agreed strategy.
- Only eligible customer-visible products are returned.
- Search results follow the agreed pagination behavior.
- Search queries are safely parameterized through the data-access layer.
- Appropriate database indexes are added where justified.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Customers can search products using a product name.
2. Customers can search using a sellable variant SKU.
3. Customers can search using supported product keywords.
4. Search matching follows the configured case-sensitivity and partial-match rules.
5. Empty or whitespace-only search queries are handled according to the API contract.
6. Search results contain only eligible products.
7. Draft, inactive and deleted products are excluded.
8. Search results support pagination.
9. Invalid or excessively long queries are rejected.
10. Search input cannot cause SQL injection.
11. No matching products return an appropriate empty result.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| q | Search query | Query parameter |
| name | Product name | Database |
| sku | Variant SKU | Related database record |
| keywords | Product search keywords | Database |
| page | Requested page | Query parameter |
| page_size | Results per page | Query parameter |
| product_id | Matching product identifier | Database |
| total_records | Total matching products | Response |
| total_pages | Total pages | Response |

**Suggested API:** `GET /api/v1/products/search?q={search_term}`

**Implementation recommendation:** Start with PostgreSQL-supported search capabilities and appropriate indexes. Consider full-text search or trigram search if catalog size and search requirements justify them.

---

# US-PROD-007 – Filter Products

## User Story

As a customer, I want to filter products so that I can narrow my choices.

## Definition of Ready (DoR)

- Supported filter options are identified.
- Category filtering requirements are documented.
- Price range filtering rules are defined.
- Availability filter behavior is clarified.
- Variant-level versus product-level filtering behavior is understood.
- Filter combinations and validation rules are documented.
- Product visibility rules are identified.
- Database query and index requirements are considered.
- Filter behavior with pagination is defined.

## Definition of Done (DoD)

- Product filtering API behavior is implemented.
- Category filters are implemented.
- Price filters are implemented.
- Availability filters are integrated with inventory information.
- Multiple filters can be combined according to the API contract.
- Invalid filter values are rejected.
- Filtered results follow product visibility rules.
- Pagination works with filtered results.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Customers can filter products by category.
2. Customers can filter products by minimum price.
3. Customers can filter products by maximum price.
4. Customers can filter products by availability.
5. Minimum price cannot exceed maximum price.
6. Negative or invalid price values are rejected.
7. Multiple filters can be applied together.
8. Products must satisfy all active filters according to the defined filter combination behavior.
9. Draft, inactive and deleted products are excluded.
10. Filtered results support pagination.
11. Empty filter results return an appropriate empty response.
12. Availability filters use the agreed inventory availability definition.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| category_id | Category filter | Query parameter |
| min_price | Minimum price filter | Query parameter |
| max_price | Maximum price filter | Query parameter |
| availability | Availability filter | Query parameter |
| page | Page number | Query parameter |
| page_size | Number of results | Query parameter |
| product_id | Filtered product identifier | Database |
| category_id | Product category identifier | Database |
| selling_price | Variant selling price | Database |
| available_quantity | Available stock quantity | Inventory-derived |
| availability_status | Availability status | Inventory-derived |

**Suggested API:** `GET /api/v1/products?category_id={id}&min_price={amount}&max_price={amount}&availability={status}`

**Important consideration:** Price and availability filters should define how products with multiple variants are treated. For example, a product can match a price filter if at least one eligible variant falls within the requested price range.

---

# US-PROD-008 – Sort Products

## User Story

As a customer, I want to sort products so that I can compare them easily.

## Definition of Ready (DoR)

- Supported sort fields are identified.
- Default sort behavior is documented.
- Ascending and descending directions are defined.
- Price sorting behavior for products with multiple variants is agreed.
- Invalid sort field handling is documented.
- Sorting behavior with filters and pagination is defined.
- Database query ordering and indexing requirements are considered.

## Definition of Done (DoD)

- Product sorting is implemented.
- Supported sort fields are validated.
- Ascending and descending sorting are supported.
- Default sorting is applied when no sort field is supplied.
- Price sorting follows the agreed variant pricing rule.
- Stable sorting is implemented using a deterministic secondary field.
- Sorting works with filtering and pagination.
- Invalid sort parameters are rejected.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Customers can sort products by supported fields.
2. Supported fields include configured options such as name, price and creation date.
3. Ascending and descending directions are supported.
4. Invalid sort fields are rejected.
5. Invalid sort directions are rejected.
6. Default sorting is applied when no sorting parameter is supplied.
7. Price sorting follows the defined product-level price calculation, such as the minimum eligible variant selling price.
8. Sorting works together with filters and pagination.
9. Sorting results are deterministic when multiple products have equal values.
10. Internal fields cannot be used as arbitrary sort expressions.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| sort_by | Field used for sorting | Query parameter |
| sort_order | ASC or DESC | Query parameter |
| name | Product name | Database |
| created_at | Product creation timestamp | Database |
| selling_price | Variant selling price | Database |
| product_id | Stable secondary sort identifier | Database |

**Suggested API:** `GET /api/v1/products?sort_by=price&sort_order=asc`

---

# US-PROD-009 – Paginated Product Results

## User Story

As a customer, I want paginated product results so that large catalogs are easy to browse.

## Definition of Ready (DoR)

- Pagination strategy is selected.
- Default page size is defined.
- Maximum page size is defined.
- Page numbering convention is agreed.
- Invalid page and page-size behavior is documented.
- Pagination metadata fields are identified.
- Pagination interaction with search, filters and sorting is understood.
- Query performance requirements are considered.

## Definition of Done (DoD)

- Product pagination is implemented.
- Page and page-size validation is implemented.
- Maximum page size is enforced.
- Pagination metadata is returned.
- Pagination works with search, filtering and sorting.
- Empty pages return consistent results.
- Database queries use appropriate pagination techniques.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Product listing supports page-based pagination.
2. The default page number is applied when omitted.
3. The default page size is applied when omitted.
4. Page number must be a valid positive integer.
5. Page size must be a valid positive integer.
6. Page size cannot exceed the configured maximum.
7. The API returns only the requested page of products.
8. Response metadata includes total records and total pages where applicable.
9. Pagination works with search, filtering and sorting.
10. Requests for pages beyond the available result range return a valid empty result or the agreed response.
11. Invalid pagination parameters are rejected.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| page | Requested page number | Query parameter |
| page_size | Requested records per page | Query parameter |
| offset | Calculated database offset | Internal |
| limit | Database result limit | Internal |
| total_records | Total matching records | Response |
| total_pages | Total pages | Response |
| current_page | Current page number | Response |
| has_next | Whether a next page exists | Response |
| has_previous | Whether a previous page exists | Response |
| results | Product records in current page | Response |

**Suggested API:** `GET /api/v1/products?page=1&page_size=20`

---

# US-PROD-010 – Upload Multiple Product Images

## User Story

As an administrator, I want to upload multiple product images so that customers can view products.

## Definition of Ready (DoR)

- Product image requirements are documented.
- Supported image file types are defined.
- Maximum file size is defined.
- Maximum number of images per product is defined.
- Image storage approach is selected.
- Image upload and retrieval workflows are understood.
- Image ordering and primary image selection rules are defined.
- Product-to-image relationship is designed.
- File validation and security requirements are documented.
- Failure and cleanup behavior for unsuccessful uploads is identified.

## Definition of Done (DoD)

- Product image upload API is implemented.
- Only authorized administrators can upload product images.
- File type and file size validation are implemented.
- Image storage integration is implemented.
- Image metadata is stored in PostgreSQL.
- Multiple images can be associated with a product.
- Primary image selection is supported according to the agreed design.
- Image ordering is supported if required.
- Unsafe file uploads are rejected.
- Failed uploads do not leave inconsistent database records or orphaned storage objects.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can upload multiple images for a product.
2. Images must be associated with an existing product.
3. Only supported file types are accepted.
4. Files exceeding the configured maximum size are rejected.
5. The maximum image count per product is enforced.
6. The system validates file content rather than relying only on the submitted filename or extension.
7. Image metadata is saved successfully.
8. Customers can retrieve images for customer-visible products.
9. A product can have a primary image according to the configured rule.
10. Unauthorized users cannot upload product images.
11. Failed uploads do not create inconsistent image metadata.
12. The system does not store arbitrary executable files as product images.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product receiving the image | Path parameter |
| files | Uploaded image files | Multipart request |
| alt_text | Image accessibility description | Optional request |
| is_primary | Indicates primary image | Request |
| display_order | Image display sequence | Request |
| id | Unique image identifier | Database-generated |
| storage_key | Image storage reference | Database |
| original_filename | Original uploaded filename | Database |
| content_type | Verified MIME type | Database |
| file_size | Image size in bytes | Database |
| uploaded_by | Administrator who uploaded the image | Authentication context |
| created_at | Upload timestamp | Database |

**Suggested API:** `POST /api/v1/admin/products/{product_id}/images`

**Storage recommendation:** Store image files in object or file storage and store metadata and storage references in PostgreSQL. Avoid storing large binary images directly in product table records.

---

# US-PROD-011 – Define Product Variants

## User Story

As an administrator, I want to define product variants so that different sizes and colors can be sold.

## Definition of Ready (DoR)

- Product variant requirements are documented.
- Variant attributes are identified.
- Supported attribute types and values are defined.
- Product-to-variant relationship is designed.
- Variant SKU requirements are understood.
- Variant pricing behavior is defined.
- Variant inventory relationship with EPIC-05 is identified.
- Variant status and availability rules are documented.
- Duplicate variant combinations are considered.
- Variant creation and update API contracts are agreed.

## Definition of Done (DoD)

- Product variant creation and management APIs are implemented.
- Variants are associated with the correct product.
- Attribute validation is implemented.
- Variant SKU requirements are enforced.
- Variant pricing and inventory relationships are maintained.
- Duplicate or invalid variant combinations are handled according to policy.
- Variant status is managed correctly.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can create variants for an existing product.
2. Every variant belongs to exactly one product.
3. Variant attributes such as size and color are supported.
4. Required variant attributes must be provided according to the product's configuration.
5. Invalid attribute values are rejected.
6. Variant SKU must satisfy US-PROD-012.
7. Each sellable variant can be tracked independently by inventory.
8. Variants can be updated according to the permitted update rules.
9. A customer can view eligible variants when viewing product details.
10. Variants belonging to one product cannot be accidentally associated with another product.
11. Product deletion or deactivation follows the agreed variant lifecycle rules.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Parent product identifier | Path parameter |
| variant_name | Variant display name | Request |
| sku | Unique sellable variant SKU | Request |
| attributes | Variant attribute collection | Request |
| size | Variant size, if applicable | Attribute |
| color | Variant color, if applicable | Attribute |
| variant_status | Variant lifecycle status | Request or default |
| id | Unique variant identifier | Database-generated |
| created_at | Variant creation timestamp | Database |
| updated_at | Last update timestamp | Database |

**Suggested API:** `POST /api/v1/admin/products/{product_id}/variants`

**Design recommendation:** Model variants as separate records related to products. Avoid creating separate product records for every size/color combination when those combinations belong to the same catalog product.

---

# US-PROD-012 – Unique SKU for Product Variants

## User Story

As an administrator, I want unique SKUs for variants so that stock can be tracked independently.

## Definition of Ready (DoR)

- SKU format and validation rules are defined.
- SKU uniqueness scope is clarified.
- SKU normalization and case-sensitivity rules are documented.
- SKU-to-variant relationship is understood.
- Database uniqueness constraints are designed.
- Concurrent SKU creation behavior is considered.
- SKU update restrictions are documented.
- Inventory integration requirements are identified.
- API validation and error responses are agreed.

## Definition of Done (DoD)

- SKU validation logic is implemented.
- SKU uniqueness is enforced at application level.
- Database-level uniqueness is enforced.
- Duplicate normalized SKUs are rejected.
- SKU lookup and variant association work correctly.
- Concurrent duplicate SKU requests are handled safely.
- SKU updates follow the approved business rules.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Every sellable variant must have a unique SKU.
2. Duplicate SKUs are rejected.
3. SKU uniqueness is enforced across the entire single-vendor catalog unless an alternative scope is explicitly approved.
4. SKU comparison follows the agreed normalization and case-sensitivity rules.
5. Concurrent requests cannot create duplicate sellable SKUs.
6. Invalid SKU formats are rejected.
7. A SKU identifies one sellable variant.
8. Inventory records can be associated with the correct variant through its identifier.
9. SKU changes do not accidentally transfer historical inventory or order references.
10. Duplicate SKU errors return an appropriate conflict response.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| sku | Submitted SKU | Request |
| normalized_sku | Normalized SKU for uniqueness checks | Internal/database |
| product_id | Parent product identifier | Database |
| variant_id | Sellable variant identifier | Database |
| id | Variant identifier | Database-generated |
| created_at | Record creation timestamp | Database |
| updated_at | Last update timestamp | Database |

**Database consideration:** Use a unique constraint or unique index on the normalized SKU. Application-level checks alone are not sufficient to prevent concurrent duplicate creation.

---

# US-PROD-013 – Manage MRP and Selling Price

## User Story

As an administrator, I want to manage MRP and selling price so that product pricing remains accurate.

## Definition of Ready (DoR)

- Product pricing responsibilities are documented.
- MRP and selling price definitions are agreed.
- Product-level versus variant-level pricing is clarified.
- Currency handling is defined.
- Negative and zero-price policies are documented.
- Selling price versus MRP validation rules are defined.
- Price update permissions are identified.
- Price history and audit requirements are considered.
- Tax and discount integration with EPIC-10 and EPIC-13 is understood.
- Database decimal precision is selected.

## Definition of Done (DoD)

- Product or variant price management API is implemented.
- MRP and selling price validation is implemented.
- Currency and precision rules are enforced.
- Price information is persisted accurately.
- Unauthorized price changes are rejected.
- Price updates are audited where required.
- Historical order-item prices remain unchanged.
- Customer-facing price display uses the agreed pricing contract.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can create or update MRP and selling price.
2. Negative prices are rejected.
3. Price values must follow the configured decimal precision.
4. Selling price cannot exceed MRP if the business policy requires selling price to be less than or equal to MRP.
5. Zero-price products are accepted or rejected according to the approved pricing policy.
6. Price updates apply to the correct product or variant.
7. Customer-facing product details return the correct price information.
8. Price changes do not modify historical order-item price snapshots.
9. Unauthorized users cannot change product prices.
10. Invalid price updates do not partially modify records.
11. Tax and coupon calculations follow their respective Epic rules rather than being permanently embedded in the base product price.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Parent product identifier | Path parameter |
| variant_id | Variant whose price is managed | Path parameter or request |
| mrp | Maximum retail price | Request/database |
| selling_price | Current selling price | Request/database |
| currency_code | Currency identifier, such as INR | Request/database |
| price_effective_from | Price validity start time, if scheduled pricing is supported | Optional |
| price_effective_until | Price validity end time, if scheduled pricing is supported | Optional |
| updated_by | Administrator who changed the price | Authentication context |
| updated_at | Price update timestamp | Database |

**Suggested API:** `PATCH /api/v1/admin/products/{product_id}/variants/{variant_id}/price`

**Important design rule:** Use an appropriate fixed-precision decimal or numeric type for money. Do not use floating-point values for financial calculations.

---

# US-PROD-014 – Manage Product Status

## User Story

As an administrator, I want to manage product status so that products can be published or withdrawn.

## Definition of Ready (DoR)

- Product lifecycle states are documented.
- Draft, active and inactive status meanings are defined.
- Allowed status transitions are documented.
- Publishing validation requirements are identified.
- Product deletion relationship with status is clarified.
- Variant status and product status interaction is understood.
- Customer listing visibility rules are defined.
- Administrator permissions are documented.
- API request and response structure is agreed.

## Definition of Done (DoD)

- Product status management API is implemented.
- Supported statuses are validated.
- Allowed status transitions are enforced.
- Publishing rules are implemented.
- Only authorized users can change product status.
- Product visibility is updated correctly.
- Deleted products cannot be published through ordinary status changes.
- Status changes are recorded where required.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. An authorized administrator can change a product's status.
2. Supported states include DRAFT, ACTIVE and INACTIVE.
3. Invalid status values are rejected.
4. Only eligible products can be published.
5. Draft products are hidden from normal customer listings.
6. Inactive products are hidden from normal customer listings.
7. Active products are eligible for customer visibility subject to availability and other business rules.
8. Soft-deleted products cannot be made active through ordinary status updates.
9. Unauthorized users cannot change product status.
10. Status changes follow the configured transition rules.
11. Product status changes do not delete historical order information.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product being updated | Path parameter |
| product_status | New product lifecycle status | Request |
| previous_status | Previous lifecycle status | Internal |
| status_reason | Reason for status change | Optional request |
| changed_by | Administrator performing the action | Authentication context |
| published_at | Product publication timestamp | Database, conditional |
| unpublished_at | Product withdrawal timestamp | Database, conditional |
| updated_at | Last update timestamp | Database |

**Suggested API:** `PATCH /api/v1/admin/products/{product_id}/status`

---

# US-PROD-015 – View Product Availability

## User Story

As a customer, I want to see product availability so that I know whether an item can be purchased.

## Definition of Ready (DoR)

- Product availability requirements are documented.
- Product-level and variant-level availability behavior is clarified.
- Inventory integration with EPIC-05 is defined.
- Available-stock calculation is understood.
- Reserved-stock handling is documented.
- Out-of-stock and low-stock display behavior is agreed.
- Product status and variant status rules are considered.
- Availability API response structure is defined.
- Inventory synchronization and transaction consistency requirements are identified.

## Definition of Done (DoD)

- Product availability retrieval is implemented.
- Variant-level availability is integrated with EPIC-05.
- Availability follows the agreed inventory calculation.
- Draft, inactive and deleted products are not purchasable.
- Availability information is returned through the agreed customer API.
- Stock values are not exposed beyond the approved customer-facing information.
- Availability checks do not create inventory reservations.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

## Acceptance Criteria

1. Customers can view the availability of eligible products.
2. Availability is determined for each sellable variant.
3. Available quantity follows the inventory calculation: total stock minus reserved stock.
4. A variant with zero available quantity is displayed as out of stock.
5. A variant with positive available quantity can be displayed as in stock.
6. Inactive variants cannot be purchased.
7. Draft, inactive and deleted products cannot be purchased.
8. Product-level availability reflects the status of its eligible variants according to the agreed rule.
9. Availability retrieval does not reserve or reduce stock.
10. Checkout must revalidate inventory because availability displayed during browsing may change before purchase.
11. Inventory changes must be reflected according to the agreed consistency and caching policy.

## Required Field Names

| Field Name | Purpose | Type / Source |
|---|---|---|
| product_id | Product identifier | Path parameter |
| variant_id | Sellable variant identifier | Database |
| sku | Variant SKU | Database |
| inventory_quantity | Total physical or recorded stock | Inventory database |
| reserved_quantity | Quantity reserved for active orders | Inventory database |
| available_quantity | Stock available for purchase | Derived |
| availability_status | IN_STOCK, OUT_OF_STOCK or configured status | Derived |
| variant_status | Variant lifecycle status | Database |
| product_status | Product lifecycle status | Database |
| last_stock_updated_at | Latest inventory update timestamp | Inventory database |

**Suggested API:** `GET /api/v1/products/{product_id}/availability`

**Important business rule:** Product Management must not independently calculate or update inventory. EPIC-05 owns stock management and reservation logic. Product Management consumes availability information from the inventory module.

---

# EPIC-03 – Cross-Story Development Rules

These rules apply to all 15 Product Management User Stories.

## 1. Common Definition of Ready Checklist

A story is ready for development when:

- [ ] Business objective is understood.
- [ ] Acceptance criteria are clear and testable.
- [ ] Dependencies are identified.
- [ ] Business rules are documented.
- [ ] Required API behavior is understood.
- [ ] Database impact is identified where applicable.
- [ ] Required field names and validation rules are identified.
- [ ] Security and authorization scenarios are documented.
- [ ] Story is small enough to estimate and implement.

## 2. Common Definition of Done Checklist

A story is complete when:

- [ ] Implementation is finished.
- [ ] Code follows project conventions.
- [ ] Required validation is implemented.
- [ ] Unit and relevant integration tests pass.
- [ ] API documentation is updated.
- [ ] Code review is completed.
- [ ] No unresolved critical defects remain.
- [ ] Git changes are committed and pushed.
- [ ] Acceptance criteria are verified.

## 3. EPIC-03 – Story Dependencies

| Story ID | Dependencies / Related Stories | Reason |
|---|---|---|
| US-PROD-001 | EPIC-04, database foundation | Product creation requires valid category and database relationships |
| US-PROD-002 | US-PROD-001 | Product must exist before it can be updated |
| US-PROD-003 | US-PROD-001, EPIC-08 | Deletion must preserve historical order information |
| US-PROD-004 | US-PROD-001, US-PROD-011, US-PROD-010, EPIC-05 | Product details include variants, images and availability |
| US-PROD-005 | US-PROD-001, US-PROD-014, US-PROD-009 | Browsing requires eligible products and pagination |
| US-PROD-006 | US-PROD-001, US-PROD-012 | Search requires product and SKU data |
| US-PROD-007 | US-PROD-005, US-PROD-013, EPIC-04, EPIC-05 | Filtering uses category, price and inventory information |
| US-PROD-008 | US-PROD-005, US-PROD-013 | Sorting requires product and pricing information |
| US-PROD-009 | US-PROD-005 | Pagination applies to product listing and search results |
| US-PROD-010 | US-PROD-001, database/storage foundation | Images require an existing product and storage integration |
| US-PROD-011 | US-PROD-001, US-PROD-012 | Variants require parent product and SKU rules |
| US-PROD-012 | US-PROD-011, database foundation | SKU uniqueness is enforced for sellable variants |
| US-PROD-013 | US-PROD-011, EPIC-13 | Pricing is managed at the agreed product/variant level |
| US-PROD-014 | US-PROD-001 | Product lifecycle status requires an existing product |
| US-PROD-015 | US-PROD-011, EPIC-05 | Availability requires sellable variants and inventory data |

## 4. Important Business and Technical Rules

### A. Product and Variant Separation

- A product represents the catalog item.
- A variant represents a specific sellable configuration of that product.
- Example: A T-shirt may have size and color variants.
- Each sellable variant must have a unique SKU.
- Inventory must be tracked independently for each sellable variant.
- Product-level information should not be duplicated unnecessarily across variants.

### B. Product Lifecycle

Proposed product statuses:

| Status | Meaning | Customer Visibility |
|---|---|---|
| DRAFT | Product is being prepared | Hidden |
| ACTIVE | Product is published | Eligible for listing |
| INACTIVE | Product has been withdrawn | Hidden |
| Soft-deleted | Product removed from normal operations | Hidden |

Product visibility does not automatically mean purchasability. Inventory and variant status must also be checked.

### C. Pricing

- MRP and selling price must follow the approved pricing policy.
- Financial values must use fixed-precision numeric storage.
- Price changes must not rewrite historical order-item prices.
- Coupon discounts and tax calculations belong to their respective business modules.
- Product and variant pricing responsibilities must be finalized before schema implementation.

### D. Product Images

- Image binaries should be stored outside the primary relational product records.
- PostgreSQL should store image metadata and storage references.
- Image uploads must validate content type and size.
- A product can have multiple images.
- A primary image should be identifiable.
- Image ordering should be deterministic.

### E. Search, Filters and Sorting

- Search, filtering and sorting must return only customer-visible products.
- SKU search must resolve the correct sellable variant.
- Price filtering and sorting must define how products with multiple variants are evaluated.
- Pagination must work together with all supported query parameters.
- Query parameters must be validated and safely passed to the data-access layer.

### F. Inventory Ownership

- EPIC-05 owns stock quantities, reservations and stock movements.
- EPIC-03 consumes inventory availability information.
- Product APIs must not directly reduce stock.
- Product availability shown during browsing is informational.
- Checkout must revalidate stock before order placement.

### G. Historical Order Preservation

- Product deletion must not delete order history.
- Order-item records should preserve product name, SKU, variant description, price and other required purchase-time details.
- Product updates must not modify historical order snapshots.
- Product and variant records must not be physically deleted when doing so would break required historical references.

---

# 5. Suggested API Endpoint Summary

| Story ID | Method | Suggested Endpoint |
|---|---|---|
| US-PROD-001 | POST | `/api/v1/admin/products` |
| US-PROD-002 | PATCH | `/api/v1/admin/products/{product_id}` |
| US-PROD-003 | DELETE | `/api/v1/admin/products/{product_id}` |
| US-PROD-004 | GET | `/api/v1/products/{product_id}` |
| US-PROD-005 | GET | `/api/v1/products` |
| US-PROD-006 | GET | `/api/v1/products/search` |
| US-PROD-007 | GET | `/api/v1/products` with filter parameters |
| US-PROD-008 | GET | `/api/v1/products` with sort parameters |
| US-PROD-009 | GET | `/api/v1/products` with pagination parameters |
| US-PROD-010 | POST | `/api/v1/admin/products/{product_id}/images` |
| US-PROD-011 | POST | `/api/v1/admin/products/{product_id}/variants` |
| US-PROD-012 | Validation | Enforced during variant creation and update |
| US-PROD-013 | PATCH | `/api/v1/admin/products/{product_id}/variants/{variant_id}/price` |
| US-PROD-014 | PATCH | `/api/v1/admin/products/{product_id}/status` |
| US-PROD-015 | GET | `/api/v1/products/{product_id}/availability` |

These endpoints are proposed API contracts and may be refined during API design.

---

# 6. EPIC-03 – Review Status

| Item | Status |
|---|---|
| Epic ID | EPIC-03 |
| Epic Name | Product Management |
| Epic Priority | P0 – Critical |
| Total User Stories | 15 |
| Detailed Definition of Ready | Prepared |
| Detailed Definition of Done | Prepared |
| Acceptance Criteria | Prepared |
| Required Field Names | Proposed |
| API Endpoints | Proposed |
| Business Rules | Proposed |
| Implementation Status | Not Started |
| Review Status | Detailed Draft – Pending Review |

**Important:** The fields, endpoints, validation rules and technical decisions in this document are proposed backlog definitions. They become approved implementation requirements only after individual User Story review.

