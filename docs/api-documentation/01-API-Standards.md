# API Standards and Guidelines

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-API-STD-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the common API design standards and guidelines for the E-Commerce Backend API.

All customer-facing, administrative and internal service APIs must follow these standards to maintain consistency, security, readability and maintainability.

## 1.2 Technology Stack

| Component | Technology |
|---|---|
| Backend framework | FastAPI |
| Data validation | Pydantic v2 |
| API style | REST |
| Data format | JSON |
| Authentication | JWT |
| Database ORM | SQLAlchemy 2.x |
| Database driver | Psycopg 3 |
| API documentation | OpenAPI / Swagger UI |
| API version prefix | /api/v1/ |

# 2. API Architecture

The application follows a microservices architecture.

The FastAPI API Gateway receives external requests and routes them to the appropriate backend service.

Each service owns its business logic and data. Internal services communicate through authenticated synchronous HTTP APIs.

**Request flow:**

Client → API Gateway → Backend Service → Service Layer → Repository Layer → Database

The API Gateway must not contain core business logic or directly access service-owned databases.

# 3. API Base URL and Versioning

## 3.1 Base URL

Proposed local development base URL:

`http://localhost:8000/api/v1`

The port is a proposed local configuration and must be confirmed in the deployment configuration.

## 3.2 Versioning

All public API endpoints must include a version prefix.

Example:

`/api/v1/products`

Versioning rules:

1. Use URL-based versioning.
2. Do not introduce breaking changes silently.
3. Maintain backward compatibility within an existing API version wherever practical.
4. Introduce a new API version when a breaking contract change is required.
5. Document deprecated endpoints and their replacement.

# 4. URL Naming Conventions

1. Use lowercase letters.
2. Use plural nouns for collection resources.
3. Use hyphens only when needed for readability; prefer consistent resource naming.
4. Use path parameters for individual resource identifiers.
5. Use query parameters for filtering, sorting and pagination.
6. Avoid verbs in resource paths where HTTP methods already express the action.

Examples:

| Operation | Method | Endpoint |
|---|---|---|
| List products | GET | /api/v1/products |
| Get product | GET | /api/v1/products/{product_id} |
| Create product | POST | /api/v1/products |
| Update product | PATCH | /api/v1/products/{product_id} |
| Delete/deactivate product | DELETE or PATCH | /api/v1/products/{product_id} |

The final delete behavior must follow the approved Product Management requirements and retention policy.

# 5. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create a resource or initiate an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete or remove a resource where permitted |

GET requests must not change business state.

Operations that create orders, initiate payments or perform other state changes must use appropriate non-GET methods.

# 6. Request Standards

Requests must use JSON unless an endpoint specifically requires another content type.

Standard headers:

| Header | Purpose |
|---|---|
| Content-Type | Request body format |
| Accept | Expected response format |
| Authorization | Bearer access token |
| Idempotency-Key | Duplicate-operation protection where required |
| X-Request-ID | Request correlation identifier |

Example:

```http
POST /api/v1/cart/items
Content-Type: application/json
Authorization: Bearer <access_token>
```

Request bodies and query parameters must be validated using Pydantic v2.

# 7. Response Standards

Successful API responses should follow a consistent structure.

Example:

```json
{
  "success": true,
  "message": "Product retrieved successfully",
  "data": {
    "id": "product-uuid",
    "name": "Example Product"
  },
  "meta": null
}
```

For paginated responses:

```json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": [],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total_items": 100,
    "total_pages": 5
  }
}
```

The exact envelope must be used consistently across services. The examples are proposed contract formats.

# 8. HTTP Status Codes

| Status Code | Meaning | Typical Usage |
|---|---|---|
| 200 | OK | Successful retrieval or update |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted for processing |
| 204 | No Content | Successful operation with no response body |
| 400 | Bad Request | Invalid request or business input |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Duplicate or conflicting operation |
| 422 | Unprocessable Entity | Request validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream timeout |

Use the status code that accurately represents the result. Do not return HTTP 200 for failed operations.

# 9. Error Response Standards

Proposed error response:

```json
{
  "success": false,
  "message": "Request validation failed",
  "error": {
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "quantity",
        "message": "Quantity must be greater than zero"
      }
    ]
  },
  "request_id": "request-uuid"
}
```

Rules:

1. Use stable application error codes.
2. Do not expose stack traces to clients.
3. Do not expose database credentials or internal service secrets.
4. Return field-level validation details when safe.
5. Include a request identifier for troubleshooting.
6. Log technical details internally without exposing sensitive information.

# 10. Pagination, Filtering and Sorting

Collection endpoints should support pagination where the result set can grow.

Proposed query parameters:

| Parameter | Purpose | Example |
|---|---|---|
| page | Page number | page=1 |
| page_size | Records per page | page_size=20 |
| sort_by | Sort field | sort_by=created_at |
| sort_order | Sort direction | sort_order=desc |
| search | Search term | search=phone |
| category_id | Category filter | category_id=UUID |
| status | Status filter | status=ACTIVE |

Rules:

- Validate page and page size.
- Apply a configurable maximum page size.
- Whitelist sortable fields.
- Use parameterized queries.
- Return pagination metadata.
- Avoid accepting raw SQL expressions through query parameters.

The exact pagination model may be adjusted for high-volume endpoints.

# 11. Authentication and Authorization

Protected APIs must use:

`Authorization: Bearer <access_token>`

Rules:

1. Validate JWT signatures and expiration.
2. Enforce role-based permissions.
3. Enforce resource ownership.
4. Do not trust customer or administrator identifiers supplied by clients without authorization checks.
5. Protect internal service APIs with service authentication.
6. Public endpoints must be explicitly identified.

# 12. API Idempotency

Idempotency must be used for operations where duplicate requests could create duplicate business effects.

Examples:

- Payment initiation.
- Refund initiation.
- Checkout/order creation where retry safety is required.
- Webhook event processing.

Proposed header:

`Idempotency-Key: <unique-key>`

The service must define key scope, request fingerprinting, retention and behavior when the same key is reused with a different request.

# 13. API Security Standards

1. Use HTTPS outside local development.
2. Validate input using Pydantic.
3. Apply authentication and authorization.
4. Configure CORS explicitly.
5. Apply rate limiting to sensitive endpoints.
6. Restrict request sizes.
7. Avoid exposing internal exception details.
8. Store secrets outside source code.
9. Never log passwords, access tokens or payment credentials.
10. Validate external webhook signatures using the provider's required method.

# 14. API Documentation

FastAPI OpenAPI documentation must describe:

- Endpoint path and HTTP method.
- Purpose and operation description.
- Authentication requirements.
- Path and query parameters.
- Request schema.
- Success response schema.
- Error responses.
- Example requests and responses.
- Relevant authorization requirements.

# 15. API Testing Standards

Every API must be considered for:

- Successful requests.
- Invalid input.
- Missing required fields.
- Unauthorized access.
- Forbidden access.
- Missing resources.
- Duplicate requests.
- Boundary values.
- Database failures.
- Internal service timeouts.
- Concurrent requests where relevant.

# 16. Conclusion

This document establishes the common REST API standards for the E-Commerce Backend API.

All service-specific API documents must follow these standards unless a documented endpoint-specific requirement justifies an exception.

**Document Status:** Draft for Review  
**Approval:** Pending