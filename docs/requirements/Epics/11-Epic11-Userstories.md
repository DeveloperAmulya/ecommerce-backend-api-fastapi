# EPIC-11: Product Reviews and Ratings

**Document ID:** EC-REV-001  
**Version:** 1.0  
**Status:** Detailed Draft – Pending Review  
**Project:** Single-Vendor E-Commerce Backend API

## 1. Epic Overview

**Business Objective:** Enable customers to provide feedback and support informed purchasing decisions.

**Primary Actors:** Customer, Administrator.

**Epic Description:**

The Product Reviews and Ratings module allows eligible customers to submit feedback about purchased products. Customers can manage their own reviews, provide ratings from 1 to 5, and view approved reviews from other customers.

Administrators can moderate submitted reviews to control inappropriate content. The system must identify verified purchases using order history and display average product ratings accurately.

## 2. Business Rules

| Rule ID | Business Rule |
|---|---|
| BR-REV-001 | Only authenticated customers can submit reviews. |
| BR-REV-002 | A customer must satisfy the configured purchase eligibility rules before submitting a review. |
| BR-REV-003 | Ratings must be integers from 1 to 5. |
| BR-REV-004 | A customer can update only their own review. |
| BR-REV-005 | A customer can delete only their own review. |
| BR-REV-006 | A customer cannot create duplicate reviews for the same product if the one-review-per-customer policy is adopted. |
| BR-REV-007 | Verified-purchase eligibility must be derived from backend order history. |
| BR-REV-008 | Customers cannot mark their own reviews as verified purchases. |
| BR-REV-009 | Only approved reviews are publicly visible. |
| BR-REV-010 | Administrators can moderate reviews only with appropriate permissions. |
| BR-REV-011 | Moderation actions must be recorded in an audit history. |
| BR-REV-012 | Average ratings must be calculated using the approved reviews included in the rating policy. |
| BR-REV-013 | Deleted, rejected or otherwise excluded reviews must not incorrectly affect public rating calculations. |
| BR-REV-014 | Product review history must remain associated with the correct product. |
| BR-REV-015 | Review operations must not modify order or payment records. |

## 3. Detailed User Stories

### US-REV-001: Submit Product Reviews

**User Story:**

As a customer, I want to submit a product review so that I can share my experience.

**Definition of Ready (DoR):**
- Customer authentication is implemented.
- Product identification is available.
- Order history can be checked.
- Review eligibility rules are documented.
- Review content fields and validation rules are agreed.
- Duplicate review policy is defined.
- Review moderation workflow is documented.

**Definition of Done (DoD):**
- Eligible customers can submit reviews.
- Review content is validated.
- Purchase eligibility is checked by the backend.
- Review records are stored in PostgreSQL.
- New reviews receive the configured initial moderation status.
- Unauthorized and ineligible submissions are rejected.
- Unit and API tests cover valid and invalid review submissions.
- API documentation is updated.

**Acceptance Criteria:**
1. Authenticated customers can submit a review for an eligible product.
2. Product must exist and be eligible for reviews.
3. Customer must satisfy the purchase eligibility policy.
4. Review rating must be between 1 and 5.
5. Review title and description must follow configured validation rules.
6. Customer cannot submit duplicate reviews if the one-review policy is enabled.
7. Review must be associated with the authenticated customer.
8. Customer cannot submit another customer's identity as the review owner.
9. New reviews must enter the configured moderation status.
10. Successful submission returns the created review details.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product being reviewed |
| customer_id | UUID | Authenticated review owner |
| order_id | UUID | Eligible purchase reference, if required |
| rating | Integer | Rating from 1 to 5 |
| review_title | String | Review heading |
| review_text | Text | Customer feedback |
| is_verified_purchase | Boolean | Backend-derived purchase indicator |
| moderation_status | Enum | PENDING, APPROVED, REJECTED |
| created_at | DateTime | Review submission timestamp |
| updated_at | DateTime | Last update timestamp |

**Suggested API:**
- `POST /api/v1/products/{product_id}/reviews`

**Dependencies:** EPIC-01, EPIC-03, EPIC-08.

---

### US-REV-002: Update Product Reviews

**User Story:**

As a customer, I want to update my review so that I can correct my feedback.

**Definition of Ready (DoR):**
- Review ownership rules are defined.
- Editable fields are identified.
- Review moderation behavior after an update is agreed.
- Review status transitions are documented.
- Customer authentication and authorization are available.

**Definition of Done (DoD):**
- Customers can update their own reviews.
- Ownership is checked by the backend.
- Invalid updates are rejected.
- Updated reviews follow the agreed moderation policy.
- Review update timestamps are maintained.
- Tests cover owner and non-owner access.

**Acceptance Criteria:**
1. Customer can retrieve their own review.
2. Customer can update permitted review fields.
3. Only the review owner can update the review.
4. A different customer cannot update the review.
5. Rating must remain within 1–5.
6. Updated text must satisfy validation rules.
7. The system must apply the configured moderation policy after an update.
8. The updated timestamp must be recorded.
9. Historical moderation actions must remain auditable.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| review_id | UUID | Review identifier |
| customer_id | UUID | Authenticated customer |
| rating | Integer | Updated rating |
| review_title | String | Updated review title |
| review_text | Text | Updated review content |
| moderation_status | Enum | Current moderation status |
| updated_at | DateTime | Update timestamp |

**Suggested API:**
- `PATCH /api/v1/reviews/{review_id}`
- `GET /api/v1/reviews/{review_id}`

**Dependencies:** US-REV-001, EPIC-01.

---

### US-REV-003: Delete Product Reviews

**User Story:**

As a customer, I want to delete my review so that I can remove my feedback.

**Definition of Ready (DoR):**
- Review ownership rules are established.
- Delete behavior is defined as soft delete or hard delete.
- Rating recalculation behavior is documented.
- Moderation and audit-history retention requirements are agreed.

**Definition of Done (DoD):**
- Customers can delete their own reviews.
- Review ownership is validated.
- Deleted reviews are excluded from public visibility.
- Rating calculations are updated according to the approved policy.
- Audit records are preserved where required.
- Tests cover owner, non-owner and already-deleted scenarios.

**Acceptance Criteria:**
1. Customer can request deletion of their own review.
2. Only the review owner can delete the review.
3. A different customer cannot delete the review.
4. Deleted reviews must not appear in public review listings.
5. Deleted reviews must not contribute to the public average rating.
6. Repeated deletion requests must be handled consistently.
7. Review deletion must not delete the associated product or order.
8. Required moderation and audit history must be retained.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| review_id | UUID | Review identifier |
| customer_id | UUID | Authenticated review owner |
| is_deleted | Boolean | Deletion indicator |
| deleted_at | DateTime | Deletion timestamp |
| deletion_reason | String | Optional deletion reason |
| updated_at | DateTime | Last modification timestamp |

**Suggested API:**
- `DELETE /api/v1/reviews/{review_id}`

**Dependencies:** US-REV-001, EPIC-01.

---

### US-REV-004: Product Ratings from 1 to 5

**User Story:**

As a customer, I want to rate products from 1 to 5 so that I can express satisfaction.

**Definition of Ready (DoR):**
- Rating scale is confirmed.
- Rating data type is defined.
- Rating validation rules are documented.
- Rating eligibility and moderation policies are established.
- Product rating aggregation requirements are defined.

**Definition of Done (DoD):**
- Customers can submit ratings from 1 to 5.
- Invalid ratings are rejected.
- Ratings are associated with the correct product and customer review.
- Ratings follow review moderation rules.
- Unit tests cover all valid and invalid rating values.

**Acceptance Criteria:**
1. Rating must be an integer.
2. Minimum permitted rating is 1.
3. Maximum permitted rating is 5.
4. Ratings below 1 are rejected.
5. Ratings above 5 are rejected.
6. Decimal ratings are rejected unless a different scale is explicitly approved.
7. Rating must be associated with a review.
8. Public rating aggregation follows the approved-review policy.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| review_id | UUID | Associated review |
| product_id | UUID | Rated product |
| customer_id | UUID | Rating owner |
| rating | SmallInteger | Integer from 1 to 5 |
| moderation_status | Enum | Review moderation status |
| created_at | DateTime | Rating submission time |
| updated_at | DateTime | Last update time |

**Suggested API:**
- `POST /api/v1/products/{product_id}/reviews`
- `PATCH /api/v1/reviews/{review_id}`

**Dependencies:** US-REV-001, US-REV-002, US-REV-005.

---

### US-REV-005: Average Product Ratings

**User Story:**

As a customer, I want to see average product ratings so that I can compare products.

**Definition of Ready (DoR):**
- Rating aggregation rules are documented.
- The reviews included in the average are identified.
- Deleted and rejected review handling is defined.
- Product listing and product detail integration requirements are documented.
- Rating precision and rounding rules are agreed.

**Definition of Done (DoD):**
- System calculates the average rating correctly.
- Only eligible reviews are included.
- Review count is returned with the average.
- Product detail and listing APIs can expose rating summaries.
- Rating values are recalculated or maintained consistently after review changes.
- Tests cover empty reviews, single reviews and multiple ratings.

**Acceptance Criteria:**
1. Average rating is calculated from eligible reviews.
2. Only approved and non-deleted reviews are included, subject to the final policy.
3. Average rating must be between 1 and 5 when reviews exist.
4. System returns the number of eligible reviews.
5. Products without eligible reviews must return an agreed empty-rating representation.
6. Updating or deleting an eligible review must be reflected in the rating summary.
7. Rating calculations must not include rejected reviews.
8. The result must follow the agreed decimal precision and rounding policy.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product identifier |
| average_rating | Decimal | Calculated average |
| total_reviews | Integer | Number of included reviews |
| total_rating_points | Integer | Sum of included ratings, if maintained |
| calculated_at | DateTime | Aggregation timestamp |

**Suggested API:**
- `GET /api/v1/products/{product_id}/rating`
- `GET /api/v1/products/{product_id}`

**Dependencies:** US-REV-001, US-REV-003, US-REV-004, US-REV-006, US-REV-008.

---

### US-REV-006: Moderate Product Reviews

**User Story:**

As an administrator, I want to moderate reviews so that inappropriate content can be controlled.

**Definition of Ready (DoR):**
- Administrator roles and permissions are defined.
- Moderation statuses are agreed.
- Allowed moderation actions are documented.
- Rejection reasons and moderation notes are defined.
- Audit requirements are established.
- Public visibility rules are documented.

**Definition of Done (DoD):**
- Authorized administrators can view pending reviews.
- Administrators can approve or reject reviews.
- Unauthorized administrators cannot perform moderation actions.
- Moderation actions are recorded in an audit history.
- Public visibility follows moderation status.
- Tests cover permissions, status transitions and audit creation.

**Acceptance Criteria:**
1. Authorized administrators can view reviews requiring moderation.
2. Administrator can approve an eligible review.
3. Administrator can reject an inappropriate review.
4. Unauthorized users cannot perform moderation actions.
5. Moderation status changes must be validated.
6. Rejected reviews must not appear publicly.
7. Moderation action must record the administrator identity.
8. Moderation action must record the action and timestamp.
9. Rejection reason must be stored when required by policy.
10. Moderation history must be auditable.
11. Moderation must not alter the original order or payment records.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| review_id | UUID | Review being moderated |
| admin_id | UUID | Administrator performing action |
| moderation_status | Enum | PENDING, APPROVED, REJECTED |
| moderation_action | Enum | APPROVE, REJECT |
| moderation_reason | String | Reason for rejection or action |
| moderation_notes | Text | Internal moderation notes |
| moderated_at | DateTime | Moderation timestamp |
| created_at | DateTime | Audit record timestamp |

**Suggested API:**
- `GET /api/v1/admin/reviews`
- `GET /api/v1/admin/reviews/{review_id}`
- `PATCH /api/v1/admin/reviews/{review_id}/moderation`

**Dependencies:** EPIC-01, US-REV-001, US-REV-005, US-REV-008.

---

### US-REV-007: Verified-Purchase Indicators

**User Story:**

As a customer, I want verified-purchase indicators so that I can identify reviews from eligible buyers.

**Definition of Ready (DoR):**
- Purchase eligibility policy is documented.
- Order history access is available.
- Eligible order statuses are identified.
- Product and order-item relationships are defined.
- Rules for cancelled, refunded and returned purchases are agreed.

**Definition of Done (DoD):**
- Backend checks purchase history before assigning verified status.
- Verified-purchase status is derived from eligible order records.
- Customers cannot manually set the indicator.
- The review response exposes the verified-purchase indicator.
- Tests cover eligible and ineligible order histories.

**Acceptance Criteria:**
1. System checks the customer's order history.
2. Purchase eligibility is checked against the reviewed product.
3. Eligibility must be derived from backend order records.
4. Customers cannot manually assign verified-purchase status.
5. Cancelled or otherwise ineligible orders must not qualify.
6. The verified indicator must follow the agreed return/refund policy.
7. Eligible reviews must display the verified-purchase indicator.
8. The system must not expose unrelated private order information.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| review_id | UUID | Review identifier |
| customer_id | UUID | Review owner |
| product_id | UUID | Reviewed product |
| order_id | UUID | Qualifying order reference |
| order_item_id | UUID | Qualifying purchased product line |
| is_verified_purchase | Boolean | Backend-derived indicator |
| purchase_verified_at | DateTime | Verification timestamp |

**Suggested API:**
- `POST /api/v1/products/{product_id}/reviews`
- `GET /api/v1/products/{product_id}/reviews`

**Dependencies:** EPIC-08, US-REV-001, US-REV-008.

---

### US-REV-008: View Approved Product Reviews

**User Story:**

As a customer, I want to see approved reviews so that I can evaluate products.

**Definition of Ready (DoR):**
- Public review visibility rules are defined.
- Approved-review status is established.
- Review response fields are identified.
- Pagination and sorting requirements are documented.
- Privacy restrictions for reviewer information are defined.

**Definition of Done (DoD):**
- Customers can view approved product reviews.
- Pending and rejected reviews are excluded from public results.
- Deleted reviews are excluded.
- Review listings support pagination.
- Public response fields follow privacy requirements.
- Tests cover visibility, sorting, pagination and access control.

**Acceptance Criteria:**
1. Customer can retrieve reviews for a product.
2. Only approved and non-deleted reviews are publicly visible.
3. Pending reviews are not publicly visible.
4. Rejected reviews are not publicly visible.
5. Review owner information is limited to approved public fields.
6. Verified-purchase indicators are displayed when applicable.
7. Review listings support pagination.
8. Review listings support agreed sorting options.
9. Products without approved reviews return an empty collection.
10. Review visibility must not expose private customer or order data.

**Required Fields:**

| Field | Type | Purpose |
|---|---|---|
| product_id | UUID | Product identifier |
| review_id | UUID | Review identifier |
| customer_display_name | String | Public reviewer display name |
| rating | Integer | Rating from 1 to 5 |
| review_title | String | Review title |
| review_text | Text | Review content |
| is_verified_purchase | Boolean | Verified-purchase indicator |
| created_at | DateTime | Review date |
| page | Integer | Pagination page |
| page_size | Integer | Records per page |
| sort_by | String | Sorting field |
| sort_order | String | ASC or DESC |

**Suggested API:**
- `GET /api/v1/products/{product_id}/reviews`

**Dependencies:** US-REV-001, US-REV-004, US-REV-005, US-REV-006, US-REV-007.

## 4. Proposed Database Design

### Table: product_reviews

| Column | Suggested Type | Constraints / Purpose |
|---|---|---|
| id | UUID | Primary key |
| product_id | UUID | Foreign key to products |
| customer_id | UUID | Foreign key to customers |
| order_id | UUID | Optional qualifying order reference |
| order_item_id | UUID | Optional qualifying order-item reference |
| rating | SMALLINT | Check constraint: 1–5 |
| review_title | VARCHAR(200) | Optional or required per policy |
| review_text | TEXT | Customer feedback |
| is_verified_purchase | BOOLEAN | Backend-derived value |
| moderation_status | VARCHAR(20) | PENDING / APPROVED / REJECTED |
| is_deleted | BOOLEAN | Soft-delete indicator |
| created_at | TIMESTAMPTZ | Submission timestamp |
| updated_at | TIMESTAMPTZ | Update timestamp |
| deleted_at | TIMESTAMPTZ | Deletion timestamp |

### Table: review_moderation_history

| Column | Suggested Type | Constraints / Purpose |
|---|---|---|
| id | UUID | Primary key |
| review_id | UUID | Foreign key to product_reviews |
| admin_id | UUID | Administrator reference |
| previous_status | VARCHAR(20) | Previous moderation status |
| new_status | VARCHAR(20) | New moderation status |
| action | VARCHAR(20) | APPROVE / REJECT |
| reason | TEXT | Moderation reason |
| notes | TEXT | Internal notes |
| created_at | TIMESTAMPTZ | Action timestamp |

### Optional Table: product_rating_summaries

This table is optional. It can be introduced if product listing performance requires precomputed rating summaries.

| Column | Suggested Type | Constraints / Purpose |
|---|---|---|
| product_id | UUID | Primary key and product reference |
| average_rating | NUMERIC(3,2) | Average eligible rating |
| total_reviews | INTEGER | Count of eligible reviews |
| updated_at | TIMESTAMPTZ | Last recalculation |

**Recommended constraints and indexes:**
- Check constraint: `rating BETWEEN 1 AND 5`.
- Index on `product_id`.
- Index on `customer_id`.
- Index on `moderation_status`.
- Index on `created_at`.
- Consider a unique constraint on `(product_id, customer_id)` if the one-review-per-customer policy is approved.
- Preserve review moderation history.
- Avoid cascading deletion of historical reviews when products or customers are deactivated.
- Ensure public rating calculations exclude deleted and rejected reviews.

## 5. Review Lifecycle

Proposed workflow:

1. Customer opens a product page.
2. Customer submits a rating and review.
3. Backend authenticates the customer.
4. Backend validates product eligibility.
5. Backend checks purchase history.
6. Backend validates rating and review content.
7. Backend checks duplicate-review policy.
8. Review is stored with its initial moderation status.
9. Administrator reviews pending content.
10. Administrator approves or rejects the review.
11. Approved review becomes publicly visible.
12. Product rating summary is updated.
13. Customer can update or delete their own review under the configured rules.

**Important:** Review submission, moderation and public visibility are separate lifecycle steps. A newly submitted review must not automatically become publicly visible unless an explicit auto-approval policy is adopted.

## 6. Cross-Epic Dependencies

| Related Epic | Dependency |
|---|---|
| EPIC-01 | Customer authentication and administrator permissions |
| EPIC-02 | Customer profile and public display information |
| EPIC-03 | Product records and product details |
| EPIC-08 | Order and order-item history for purchase verification |
| EPIC-12 | Review moderation and product rating reports |

## 7. Common Definition of Ready

Before any story enters development:
- Business objective and user story are understood.
- Acceptance criteria are reviewed and approved.
- Required fields and data types are agreed.
- Business rules and edge cases are documented.
- Dependencies are identified.
- API request and response behavior is defined.
- Database impact is understood.
- Security and authorization requirements are clear.
- Relevant test scenarios can be identified.

## 8. Common Definition of Done

A story is complete only when:
- Implementation follows the agreed architecture.
- Pydantic request and response schemas are implemented.
- Business logic is placed in the service layer.
- Data access is implemented using SQLAlchemy.
- PostgreSQL constraints and migrations are included where required.
- Authentication and authorization are enforced.
- Unit and integration tests pass.
- API documentation is updated.
- Error handling and logging are implemented.
- Code review is completed.
- No critical or high-severity defects remain.
- Git changes are committed and pushed.
- Acceptance criteria are demonstrated.

## 9. Review Status

**EPIC-11: Pending User Review**

All 8 stories, field definitions, endpoints and database structures are detailed proposals. Business decisions and policies must be reviewed before approval and implementation.

No story points, sprint assignments or implementation tasks are finalized in this document.