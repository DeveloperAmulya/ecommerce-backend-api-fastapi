# Product APIs Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-PROD-API-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the proposed REST API contracts for Product and Category Management.

Catalog Service owns product and category information. Product images and product metadata are also managed through Catalog Service.

Pricing and stock availability remain owned by their respective services.

## 1.2 Technology

- FastAPI
- Pydantic v2
- SQLAlchemy 2.x
- Psycopg 3
- PostgreSQL

# 2. Base URL

`/api/v1`

Product resource:

`/api/v1/products`

Category resource:

`/api/v1/categories`

# 3. Product API Endpoint Catalogue

| No. | Method | Endpoint | Purpose | Access |
|---:|---|---|---|---|
| 1 | POST | /api/v1/products | Create product | Admin |
| 2 | GET | /api/v1/products | List products | Public |
| 3 | GET | /api/v1/products/{product_id} | Get product details | Public |
| 4 | PATCH | /api/v1/products/{product_id} | Update product | Admin |
| 5 | DELETE | /api/v1/products/{product_id} | Deactivate or remove product | Admin |
| 6 | PATCH | /api/v1/products/{product_id}/status | Change product status | Admin |
| 7 | POST | /api/v1/products/{product_id}/images | Add product image | Admin |
| 8 | GET | /api/v1/products/{product_id}/images | List product images | Public |
| 9 | DELETE | /api/v1/products/{product_id}/images/{image_id} | Remove product image | Admin |

# 4. Create Product API

## Endpoint

`POST /api/v1/products`

## Purpose

Create a product in the catalog.

## Request Body – Proposed

```json
{
  "category_id": "category-uuid",
  "sku": "SKU-1001",
  "name": "Wireless Headphones",
  "slug": "wireless-headphones",
  "description": "Wireless Bluetooth headphones",
  "brand": "Example Brand"
}
```

The price field is intentionally excluded from this example because authoritative price ownership must be finalized between Catalog Service and Pricing Service.

## Validation

- Category identifier must be valid.
- SKU must be unique.
- Product name must not be empty.
- Slug must follow the agreed format.
- Required product fields must be validated.
- Administrator permission is required.

## Success Response – Proposed

HTTP 201

```json
{
  "success": true,
  "message": "Product created successfully",
  "data": {
    "id": "product-uuid",
    "sku": "SKU-1001",
    "name": "Wireless Headphones",
    "slug": "wireless-headphones",
    "is_active": true
  }
}
```

# 5. List Products API

## Endpoint

`GET /api/v1/products`

## Purpose

Retrieve products with pagination, search, filtering and sorting.

## Proposed Query Parameters

| Parameter | Purpose | Example |
|---|---|---|
| page | Page number | 1 |
| page_size | Page size | 20 |
| search | Search by supported product fields | headphones |
| category_id | Filter by category | category-uuid |
| brand | Filter by brand | Example Brand |
| is_active | Filter by status where permitted | true |
| sort_by | Sort field | created_at |
| sort_order | Sort direction | desc |

Only approved and supported filters should be exposed.

## Example

`GET /api/v1/products?page=1&page_size=20&category_id=category-uuid&sort_by=created_at&sort_order=desc`

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": [
    {
      "id": "product-uuid",
      "sku": "SKU-1001",
      "name": "Wireless Headphones",
      "slug": "wireless-headphones",
      "category_id": "category-uuid",
      "is_active": true
    }
  ],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total_items": 1,
    "total_pages": 1
  }
}
```

# 6. Get Product Details API

## Endpoint

`GET /api/v1/products/{product_id}`

## Purpose

Retrieve detailed information for one product.

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Product retrieved successfully",
  "data": {
    "id": "product-uuid",
    "sku": "SKU-1001",
    "name": "Wireless Headphones",
    "slug": "wireless-headphones",
    "description": "Wireless Bluetooth headphones",
    "brand": "Example Brand",
    "category_id": "category-uuid",
    "images": [],
    "is_active": true
  }
}
```

Price and stock availability may be included through authorized Pricing and Inventory API integration. The response must clearly define their source and behavior when an upstream service is unavailable.

# 7. Update Product API

## Endpoint

`PATCH /api/v1/products/{product_id}`

## Purpose

Partially update an existing product.

## Request Body – Proposed

```json
{
  "name": "Wireless Headphones Pro",
  "description": "Updated product description",
  "brand": "Example Brand"
}
```

Rules:

- Only permitted fields may be updated.
- SKU and slug changes must follow uniqueness rules.
- Product must exist.
- Administrator permission is required.
- Update must preserve data integrity.

# 8. Delete or Deactivate Product API

## Endpoint

`DELETE /api/v1/products/{product_id}`

## Purpose

Remove or deactivate a product according to the approved product lifecycle and retention rules.

Historical order item snapshots must remain available even if a product is deactivated.

The final API behavior must be aligned with the approved Product Management stories.

# 9. Product Status API

## Endpoint

`PATCH /api/v1/products/{product_id}/status`

## Request Body – Proposed

```json
{
  "is_active": false
}
```

Only authorized administrators can change product status.

# 10. Category APIs

## Endpoint Catalogue

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | /api/v1/categories | Create category | Admin |
| GET | /api/v1/categories | List categories | Public |
| GET | /api/v1/categories/{category_id} | Get category details | Public |
| PATCH | /api/v1/categories/{category_id} | Update category | Admin |
| DELETE | /api/v1/categories/{category_id} | Deactivate/remove category | Admin |

## Create Category Request – Proposed

```json
{
  "name": "Electronics",
  "slug": "electronics",
  "description": "Electronic products",
  "parent_category_id": null
}
```

## Category Response – Proposed

```json
{
  "success": true,
  "message": "Category created successfully",
  "data": {
    "id": "category-uuid",
    "name": "Electronics",
    "slug": "electronics",
    "parent_category_id": null,
    "is_active": true
  }
}
```

# 11. Product Image APIs

## Add Image

`POST /api/v1/products/{product_id}/images`

The request may use multipart/form-data or a controlled storage-upload workflow. The final upload approach must be selected in the integration design.

Proposed metadata:

- Image URL or storage reference.
- Alternative text.
- Display order.
- Primary image indicator.

## List Images

`GET /api/v1/products/{product_id}/images`

## Delete Image

`DELETE /api/v1/products/{product_id}/images/{image_id}`

The service must verify product and image ownership before deletion.

# 12. Authorization Rules

| Operation | Customer | Administrator |
|---|---|---|
| List active products | Allowed | Allowed |
| View active product | Allowed | Allowed |
| Create product | Denied | Allowed |
| Update product | Denied | Allowed |
| Deactivate product | Denied | Allowed |
| Manage categories | Denied | Allowed |
| Manage product images | Denied | Allowed |

Exact administrator roles and public visibility rules must match the approved authorization requirements.

# 13. Validation and Error Handling

Possible errors:

| HTTP Status | Scenario |
|---|---|
| 400 | Invalid product operation |
| 401 | Authentication required |
| 403 | Administrator permission missing |
| 404 | Product or category not found |
| 409 | Duplicate SKU or slug |
| 422 | Request validation failure |
| 500 | Unexpected service error |
| 503 | Required upstream service unavailable |

# 14. API Dependencies

- Authentication Service for administrator identity and permissions.
- Pricing Service for authoritative price information.
- Inventory Service for stock availability.
- Image/file storage integration for product images.

Catalog Service must not directly access Pricing or Inventory databases.

# 15. API Testing Requirements

- Create valid product.
- Create product with duplicate SKU.
- Create product with invalid category.
- Retrieve product list.
- Search and filter products.
- Test pagination.
- Retrieve non-existent product.
- Update permitted fields.
- Reject unauthorized product updates.
- Deactivate product.
- Test category hierarchy.
- Upload and remove product images.
- Test Pricing and Inventory integration failures.

# 16. Conclusion

This document defines the proposed Catalog Service API contracts for product, category and product image management.

**Document Status:** Draft for Review  
**Approval:** Pending