




































































































EPIC-04: Category Management
Epic ID: EPIC-04
Epic Priority: P0 – Critical
Epic Name: Category Management
Business Objective: Organize products into a hierarchical catalog for better product discovery.
Primary Actors: Admin, Catalog Manager, Customer.
Total User Stories: 8
Related Epics: EPIC-03 Product Management, EPIC-05 Inventory Management.

Technology Context: Python, FastAPI, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, Psycopg 3, Django Admin.

Architecture: Category Management is implemented within Catalog Service; it is not a separate microservice. Django Admin uses protected APIs through the API Gateway.

Architecture Allocation and Boundaries
Owning component: Catalog Service (category capability).

Category Management is a capability inside Catalog Service; do not create a separate Category Service. Category records and product-category relationships are owned by Catalog Service. Product and category operations must not access Inventory or Pricing databases directly.

All service-to-service access must use authenticated APIs. A service must never read or write another service's database. IDs owned by another service are logical references validated through APIs; foreign keys are permitted only within the owning service database. For the local demo, multiple service-owned logical databases may run on one PostgreSQL server, but each service must retain separate database ownership, credentials and migrations.

US-CAT-001 – Create Categories
User Story
As an administrator, I want to create categories so that products can be organized.

Definition of Ready (DoR)
Category creation workflow is documented.
Mandatory and optional category fields are identified.
Category naming and slug rules are defined.
Category uniqueness rules are documented.
Parent-category relationship requirements are understood.
Root category creation behavior is defined.
Category status defaults are agreed.
Product-to-category relationship is understood.
Administrator and Catalog Manager permissions are identified.
Category database structure and constraints are designed.
Category creation API request and response structures are agreed.
Definition of Done (DoD)
Category creation API is implemented.
Pydantic request and response schemas are created.
Catalog Service category-capability and repository operations are implemented.
Mandatory field validations are implemented.
Duplicate category names or slugs are handled according to the uniqueness policy.
Parent category is validated when supplied.
Category records are persisted successfully in PostgreSQL.
Default category status is assigned according to the approved workflow.
Only authorized administrators or Catalog Managers can create categories.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator or Catalog Manager can create a category.
Category name is mandatory.
Category name must satisfy configured length and validation rules.
Category slug must follow the configured format.
Duplicate category identifiers are rejected according to the uniqueness policy.
A category can be created as a root category without a parent.
A child category can be created by specifying a valid parent category.
An invalid or unavailable parent category is rejected.
Category status must use a supported value.
Newly created categories receive a unique identifier.
Unauthorized users cannot create categories.
Successful creation returns the newly created category information.
Required Field Names
Field Name	Purpose	Type / Source
name	Category display name	Request
slug	URL-friendly category identifier	Request or generated
description	Category description	Optional request
parent_id	Parent category identifier	Optional request
category_status	Category lifecycle status	Request or default
display_order	Category display sequence	Optional request
id	Unique category identifier	Database-generated
created_by	Administrator who created category	Authentication context
created_at	Category creation timestamp	Database
updated_at	Last update timestamp	Database
Suggested API: POST /api/v1/admin/categories

Important rule: A root category has parent_id = NULL. A child category must reference an existing eligible parent category.

US-CAT-002 – Update Categories
User Story
As an administrator, I want to update categories so that catalog organization can change.

Definition of Ready (DoR)
Category update workflow is documented.
Editable and non-editable fields are identified.
Category name and slug validation rules are defined.
Parent-category update requirements are documented.
Category uniqueness rules are understood.
Product and child-category dependencies are considered.
Circular hierarchy prevention requirements are identified.
Partial update behavior is defined.
Category ownership and administrator permissions are understood.
API request and response structures are agreed.
Definition of Done (DoD)
Category update API is implemented.
Only permitted category fields can be updated.
Pydantic validation is implemented.
Category existence is checked before updating.
Duplicate names or slugs are handled correctly.
Parent-category relationships are validated.
Circular relationships are prevented.
Existing product-category associations remain valid.
Invalid updates do not partially modify category records.
Updated timestamps are maintained.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator can update an existing category.
Only permitted category fields can be updated.
Category name cannot be empty.
Category slug must satisfy the configured format and uniqueness rules.
A category can be moved under another valid parent if hierarchy rules permit it.
A category cannot be assigned itself as its parent.
A category cannot be assigned one of its descendants as its parent.
Invalid parent references are rejected.
Existing product associations are preserved during normal category updates.
The updated_at timestamp changes after a successful update.
Invalid requests do not partially update category information.
Unauthorized users cannot update categories.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Category being updated	Path parameter
name	Updated category name	Optional request
slug	Updated category slug	Optional request
description	Updated category description	Optional request
parent_id	New parent category identifier	Optional request
display_order	Updated display position	Optional request
category_status	Updated category status	Optional request
updated_by	Administrator performing update	Authentication context
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/admin/categories/{category_id}

US-CAT-003 – Delete Eligible Categories
User Story
As an administrator, I want to delete eligible categories so that unused categories can be removed.

Definition of Ready (DoR)
Category deletion workflow is documented.
Physical deletion versus soft deletion or archival policy is defined.
Product-to-category dependencies are identified.
Parent-child category dependencies are identified.
Category reassignment rules are documented.
Deletion behavior for categories with associated products is defined.
Deletion behavior for categories with child categories is defined.
Historical product and order references are considered.
Administrator permissions are identified.
Database foreign-key and referential-integrity requirements are understood.
Definition of Done (DoD)
Category deletion API is implemented.
Only authorized administrators can delete categories.
Eligibility checks are implemented.
Categories with dependencies cannot be deleted without the required reassignment or archival process.
Referential integrity is preserved.
Historical product and order information remains available.
Deletion or archival activity is recorded.
Repeated deletion requests are handled consistently.
Appropriate responses are returned for categories that cannot be deleted.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator can delete an eligible category.
A category with no product or child-category dependencies can be deleted or archived according to the approved policy.
A category containing associated products cannot be deleted without following the configured reassignment or archival policy.
A category containing child categories cannot be deleted until the child-category dependencies are handled.
Product records must not be deleted when a category is deleted.
Historical order information must remain unchanged.
Category deletion must not create orphaned product-category relationships.
The system must prevent deletion of categories that are still required by business operations.
Unauthorized users cannot delete categories.
Deletion or archival activity is recorded with actor and timestamp.
Repeated deletion requests return a consistent response.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Category being deleted	Path parameter
deletion_reason	Reason for deletion	Optional request
deletion_action	DELETE or ARCHIVE, according to approved policy	Request
reassignment_category_id	Category to which products may be reassigned	Conditional request
deleted_at	Deletion timestamp	Database
deleted_by	Administrator performing deletion	Authentication context
is_deleted	Soft deletion indicator, if used	Database
category_status	Category status	Database
Suggested API: DELETE /api/v1/admin/categories/{category_id}

Important business rule: Do not use cascading deletion to remove products when deleting a category. Category deletion must preserve product and historical order information.

US-CAT-004 – Browse Categories
User Story
As a customer, I want to browse categories so that I can discover products.

Definition of Ready (DoR)
Customer-facing category browsing requirements are documented.
Category visibility rules are defined.
Active and inactive category behavior is clarified.
Parent-child hierarchy display requirements are understood.
Category display ordering is defined.
Category response fields are identified.
Product count display requirements are clarified.
Empty-category behavior is documented.
Category API response structure is agreed.
Category hierarchy retrieval strategy is identified.
Definition of Done (DoD)
Customer-facing category listing API is implemented.
Only active and customer-visible categories are returned.
Parent-child relationships are returned correctly.
Category display order is applied.
Inactive and archived categories are excluded according to visibility rules.
Product count is included if required by the agreed response contract.
Empty category behavior is handled correctly.
API response avoids exposing internal administrative fields.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
Customers can browse active categories without administrative permissions.
Only active and customer-visible categories are returned.
Inactive categories are excluded from normal customer browsing.
Parent and child categories are represented correctly.
Categories follow the configured display order.
Root categories can be retrieved.
Child categories can be retrieved under their corresponding parents.
Categories without products are handled according to the approved visibility policy.
Deleted or archived categories are not displayed.
The API returns an appropriate empty result when no categories are available.
Administrative-only fields are not exposed.
Required Field Names
Field Name	Purpose	Type / Source
id	Category identifier	Database
name	Category display name	Database
slug	Category URL identifier	Database
description	Category description	Database
parent_id	Parent category identifier	Database
display_order	Display sequence	Database
category_status	Category status	Database
children	Nested child categories	Response
product_count	Number of eligible products, if supported	Derived
created_at	Creation timestamp	Database
Suggested API: GET /api/v1/categories

Design consideration: The response should support a nested hierarchy or a clearly defined flat response with parent identifiers. The final response contract should be selected during API design.

US-CAT-005 – Parent Categories
User Story
As an administrator, I want parent categories so that products can be organized hierarchically.

Definition of Ready (DoR)
Parent-category business rules are documented.
Root and parent category definitions are agreed.
Maximum hierarchy depth, if any, is defined.
Parent-category eligibility rules are documented.
Parent-child relationship structure is designed.
Circular hierarchy prevention is defined.
Category status interactions are documented.
Parent category update behavior is understood.
Database self-referencing relationship is designed.
Definition of Done (DoD)
Parent-category functionality is implemented.
Categories can be created without a parent.
Existing categories can be assigned a valid parent.
Parent-category existence is validated.
Circular relationships are prevented.
Hierarchy depth rules are enforced if configured.
Parent-child relationships are persisted correctly.
Category retrieval returns the correct hierarchy.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An administrator can create a root category without a parent.
An administrator can create a category under an existing valid parent.
The parent category must exist.
A category cannot be its own parent.
A category cannot be assigned one of its descendants as a parent.
Circular parent-child relationships are rejected.
A category can be moved under another eligible parent if the hierarchy rules permit it.
Parent relationships are persisted correctly.
Parent-category information can be retrieved through the category API.
Invalid parent assignments do not modify existing category relationships.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Category being created or updated	Path parameter, where applicable
name	Category name	Request
slug	Category slug	Request or generated
parent_id	Parent category identifier	Request
id	Category identifier	Database-generated
category_path	Optional hierarchical path representation	Derived/database, if selected
hierarchy_level	Hierarchy depth	Derived/database, if selected
created_at	Creation timestamp	Database
updated_at	Last update timestamp	Database
Suggested API: Parent functionality is supported through:

POST /api/v1/admin/categories
PATCH /api/v1/admin/categories/{category_id}
Database recommendation: A self-referencing foreign key from categories.parent_id to categories.id is sufficient for a basic hierarchy. More advanced tree-query structures can be considered if hierarchy requirements justify them.

US-CAT-006 – Child Categories
User Story
As an administrator, I want child categories so that product classification can be more specific.

Definition of Ready (DoR)
Child-category requirements are documented.
Parent-child relationship rules are defined.
Child-category creation workflow is understood.
Parent category eligibility is identified.
Multiple child categories per parent are supported.
Hierarchy depth and maximum nesting rules are agreed.
Category ordering within a parent is defined.
Parent deactivation and deletion impact on children is documented.
Database relationship and query strategy are identified.
Definition of Done (DoD)
Child-category creation and retrieval are implemented.
Child categories are associated with valid parents.
Multiple children can belong to one parent.
Child-category relationships are persisted correctly.
Circular relationships are prevented.
Hierarchy depth rules are enforced where configured.
Child categories are returned under the correct parent.
Parent-child status behavior is implemented according to policy.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An administrator can create multiple child categories under one parent.
Each child category must reference an existing valid parent.
A child category can have its own child categories if deeper nesting is supported.
Child categories must not create circular relationships.
Child categories are returned under their correct parent.
Child category ordering is maintained according to the configured display order.
Deleting or deactivating a parent category must follow the configured child-category dependency policy.
A child category cannot be assigned an invalid or deleted parent.
Parent and child category relationships remain consistent after updates.
Unauthorized users cannot create or modify child categories.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Child category identifier	Path parameter, where applicable
name	Child category name	Request
slug	Child category slug	Request or generated
parent_id	Parent category identifier	Request
display_order	Position among sibling categories	Request
id	Child category identifier	Database-generated
hierarchy_level	Nesting depth	Derived, if stored
category_status	Child category status	Database
created_at	Creation timestamp	Database
updated_at	Last update timestamp	Database
Suggested API: Child categories are managed through the standard category create/update APIs. A dedicated retrieval endpoint may be provided:

GET /api/v1/categories/{category_id}/children

US-CAT-007 – Retrieve Products by Category
User Story
As a customer, I want to retrieve products by category so that I can browse relevant items.

Definition of Ready (DoR)
Category-specific product browsing requirements are documented.
Category-to-product relationship is understood.
Active category validation is defined.
Product visibility rules from EPIC-03 are understood.
Child-category inclusion behavior is clarified.
Search, filtering, sorting and pagination interactions are documented.
Product availability integration with EPIC-05 is identified.
Category product API response structure is agreed.
Query performance and database indexing requirements are considered.
Definition of Done (DoD)
Category product retrieval API is implemented.
Category existence and status are validated.
Products are retrieved using the correct category relationship.
Only eligible products are returned.
Child-category inclusion follows the approved policy.
Search, filtering, sorting and pagination work according to the API contract.
Inventory availability is integrated where required.
Database queries are optimized appropriately.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
Customers can retrieve products associated with a selected category.
The category must exist and be customer-visible.
Only eligible products are returned.
Draft, inactive and soft-deleted products are excluded.
Product-category associations are respected.
The API returns an empty result when no eligible products exist.
The system follows the approved rule for including products from child categories.
Pagination is supported for large category product lists.
Sorting and filtering can be applied according to the product listing API contract.
Invalid category identifiers return an appropriate response.
Category product retrieval does not modify product or inventory records.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Category identifier	Path parameter
include_children	Whether child-category products should be included	Query parameter
page	Requested page number	Query parameter
page_size	Results per page	Query parameter
sort_by	Product sort field	Query parameter
sort_order	ASC or DESC	Query parameter
product_id	Product identifier	Database
name	Product name	Database
slug	Product slug	Database
category_id	Associated category	Database
product_status	Product status	Database
total_records	Total matching products	Response
total_pages	Total pages	Response
Suggested API: GET /api/v1/categories/{category_id}/products

Important design decision: Decide whether selecting a parent category should show products assigned directly to that parent only, or products from all descendants as well. This should be configurable or explicitly documented.

US-CAT-008 – Activate or Deactivate Categories
User Story
As an administrator, I want to activate or deactivate categories so that catalog visibility can be controlled.

Definition of Ready (DoR)
Category status values are documented.
Activation and deactivation workflows are defined.
Valid status transitions are identified.
Customer visibility behavior is documented.
Parent-child status interaction is clarified.
Product visibility behavior for inactive categories is defined.
Category deletion and status management are distinguished.
Administrator permissions are identified.
Status change audit requirements are documented.
API request and response structures are agreed.
Definition of Done (DoD)
Category status management API is implemented.
Supported status values are validated.
Only authorized administrators can change status.
Status transitions are enforced.
Customer visibility is updated according to the approved policy.
Parent-child status rules are implemented.
Product records are preserved when a category becomes inactive.
Status changes are audited where required.
Unit and integration tests pass.
API documentation is updated.
Code review is completed.
No unresolved critical defects remain.
Git changes are committed and pushed.
All acceptance criteria are verified.
Acceptance Criteria
An authorized administrator can activate an eligible category.
An authorized administrator can deactivate an eligible category.
Only supported status values are accepted.
Inactive categories are hidden from normal customer browsing.
Products associated with inactive categories follow the approved visibility and purchase policy.
Deactivating a category does not delete its products.
Parent and child category visibility follows the configured hierarchy policy.
Unauthorized users cannot change category status.
Status changes are recorded with administrator identity and timestamp.
Invalid status transitions are rejected.
Repeated status updates are handled consistently.
Required Field Names
Field Name	Purpose	Type / Source
category_id	Category whose status is being changed	Path parameter
category_status	New category status	Request
previous_status	Previous category status	Internal
status_reason	Reason for status change	Optional request
changed_by	Administrator performing action	Authentication context
changed_at	Status change timestamp	Database
updated_at	Last update timestamp	Database
Suggested API: PATCH /api/v1/admin/categories/{category_id}/status

EPIC-04 – Cross-Story Development Rules
These rules apply to all 8 Category Management User Stories.

1. Common Definition of Ready Checklist
A User Story is ready for development when:

Business objective is understood.
Acceptance criteria are clear and testable.
Dependencies are identified.
Business rules are documented.
Required API behavior is understood.
Database impact is identified where applicable.
Required field names and validation rules are identified.
Security and authorization scenarios are documented.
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
3. EPIC-04 – Story Dependencies
Story ID	Dependencies / Related Stories	Reason
US-CAT-001	Database foundation	Category creation requires database persistence
US-CAT-002	US-CAT-001	A category must exist before it can be updated
US-CAT-003	US-CAT-001, EPIC-03	Deletion requires category existence and product dependency checks
US-CAT-004	US-CAT-001, US-CAT-008	Customer browsing requires active categories
US-CAT-005	US-CAT-001	Parent categories require category creation and self-referencing relationships
US-CAT-006	US-CAT-005	Child categories require parent-category support
US-CAT-007	US-CAT-001, EPIC-03, US-CAT-008	Category product retrieval requires product relationships and visibility rules
US-CAT-008	US-CAT-001, EPIC-03	Category status changes affect product catalog visibility
4. Important Business and Technical Rules
A. Category hierarchy
A category can be a root category or a child category.
A root category has no parent.
A category can have multiple child categories.
A child category has one direct parent.
A category cannot be its own parent.
A category cannot be assigned one of its descendants as a parent.
Circular relationships must be prevented.
Maximum hierarchy depth should be configurable if the business requires it.
B. Category and Product Relationship
A category can contain multiple products.
Product-category assignment must reference a valid category.
Category deletion must not automatically delete associated products.
Product reassignment must be completed before deletion where required by policy.
Historical order records must remain unchanged.
C. Category Status
Proposed category statuses:

Status	Meaning	Customer Visibility
ACTIVE	Category is available for browsing	Visible
INACTIVE	Category is temporarily unavailable	Hidden
Archived/Deleted	Category removed from normal operations	Hidden
The final status model should be confirmed before implementation.

D. Parent and Child Visibility
Customer-facing browsing should not expose inactive or archived categories.
The behavior of active children under inactive parents must be explicitly defined.
Deactivating a parent should not silently corrupt child relationships.
Category hierarchy responses must follow the approved visibility policy.
E. Product Discovery
Category product retrieval must return only eligible products.
Search, sorting, filtering and pagination should reuse the product listing behavior from EPIC-03.
Child-category inclusion should follow the approved business rule.
Empty categories should be handled consistently.
F. Database Integrity
Use a self-referencing foreign key for parent_id.
Apply appropriate unique constraints for category slugs.
Validate category parent changes within transactions.
Prevent circular hierarchy relationships.
Preserve referential integrity between categories and products.
5. Suggested API Endpoint Summary
Story ID	Method	Suggested Endpoint
US-CAT-001	POST	/api/v1/admin/categories
US-CAT-002	PATCH	/api/v1/admin/categories/{category_id}
US-CAT-003	DELETE	/api/v1/admin/categories/{category_id}
US-CAT-004	GET	/api/v1/categories
US-CAT-005	POST / PATCH	/api/v1/admin/categories and /api/v1/admin/categories/{category_id}
US-CAT-006	GET	/api/v1/categories/{category_id}/children
US-CAT-007	GET	/api/v1/categories/{category_id}/products
US-CAT-008	PATCH	/api/v1/admin/categories/{category_id}/status
These are proposed API contracts and may be refined during API design.

6. EPIC-04 – Review Status
Item	Status
Epic ID	EPIC-04
Epic Name	Category Management
Epic Priority	P0 – Critical
Total User Stories	8
Detailed Definition of Ready	Prepared
Detailed Definition of Done	Prepared
Acceptance Criteria	Prepared
Required Field Names	Proposed
API Endpoints	Proposed
Business Rules	Proposed
Implementation Status	Not Started
Review Status	Approved User Story Baseline – Microservices Aligned
Baseline note: User-story IDs, intent and acceptance criteria are approved and locked. Suggested fields, endpoints and hierarchy implementation details are guidance and must follow Catalog Service ownership.




