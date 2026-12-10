API Design Rules for Our Project
These will be our proposed common standards across all 13 microservices.
1. REST API conventions
We will follow RESTful API design.
Rule	Standard	Example
Resource names	Use plural nouns	/products
Naming	Use lowercase	/categories
Multiple words	Use kebab-case	/stock-reservations
Resource identification	Use path parameters	/products/{product_id}
Filtering	Use query parameters	/products?category_id=123
No verbs in resource URLs	Use HTTP methods	POST /orders

Avoid URLs such as /getProducts, /createOrder, and /deleteProduct.
2. HTTP methods
Method	Usage	Example
GET	Retrieve information	Get products
POST	Create a resource or trigger an operation	Create order
PUT	Completely replace a resource	Replace address
PATCH	Partially update a resource	Update product
DELETE	Delete a resource	Delete wishlist

Use POST for business operations such as payment verification, reservation, and cancellation when appropriate.
3. API versioning
All public APIs will use URL-based versioning.
/api/v1/products
/api/v1/categories
/api/v1/orders
/api/v1/payments


- v1 is our initial API version.
- Introduce v2 when a breaking contract change is necessary.
- Avoid changing existing API behavior unexpectedly.
4. Common API URL structure
Our proposed standard:
/api/v1/{resource}
/api/v1/{resource}/{resource_id}
/api/v1/{resource}/{resource_id}/{sub_resource}


Examples:
/api/v1/products
/api/v1/products/{product_id}
/api/v1/products/{product_id}/images

/api/v1/orders
/api/v1/orders/{order_id}
/api/v1/orders/{order_id}/status-history


5. HTTP status codes
All services should use appropriate HTTP status codes.
Status	Meaning	Example
200	OK	Data retrieved
201	Created	Product created
202	Accepted	Asynchronous operation accepted
204	No Content	Resource deleted
400	Bad Request	Invalid business request
401	Unauthorized	Invalid or missing token
403	Forbidden	Insufficient permissions
404	Not Found	Product not found
409	Conflict	Duplicate SKU
422	Unprocessable Content	Request validation failed
429	Too Many Requests	Rate limit exceeded
500	Internal Server Error	Unexpected error
503	Service Unavailable	Service temporarily unavailable

6. Request and response standards
- Use JSON for normal request and response bodies.
- Use Pydantic v2 for validation.
- Use consistent field naming: snake_case.
- Validate incoming data before business processing.
- Do not expose internal database details.
Proposed successful response format:
{
  "success": true,
  "message": "Product retrieved successfully",
  "data": {
    "product_id": "uuid",
    "product_name": "Laptop"
  }
}


Proposed error response format:
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Product does not exist"
  }
}


Use the same error structure across services, while allowing appropriate HTTP status codes.
7. Pagination, filtering and sorting
List APIs should support pagination and relevant filters.

Example:
GET /api/v1/products?page=1&page_size=20
GET /api/v1/products?category_id=123
GET /api/v1/products?sort_by=created_at&sort_order=desc


Proposed rules:
- Default page size: 20.
- Maximum page size: 100.
- Validate pagination parameters.
- Allow only supported filter and sorting fields.
- Return pagination metadata.
8. Authentication and authorization
Our API security rules:
1. Use JWT-based access tokens.
2. Use refresh tokens to obtain new access tokens.
3. Protect customer-specific endpoints.
4. Apply role-based access control (RBAC).
5. Verify resource ownership.
6. Restrict admin APIs to authorized administrators.
7. Never trust a client-supplied user_id to determine the authenticated customer.
Example:
GET /api/v1/orders

Authorization: Bearer <access_token>


The authenticated identity determines which customer's orders are returned.
9. API Gateway rules
All external client requests should enter through the API Gateway.








designgurus.substack.com


The Gateway will handle:
- Routing.
- Token validation.
- Rate limiting.
- Correlation ID propagation.
- Request logging.
- Basic request-level security.
Business validation and authorization must also be enforced by the responsible service. Internal service APIs must not be exposed as public customer APIs.
10. Microservice communication rules
Our initial implementation will use synchronous REST communication.
Rule	Standard
HTTP client	HTTPX
Communication	REST
Timeout	Required for every internal request
Retry	Only safe, appropriate transient failures
Authentication	Authenticated internal requests
Database access	Own database only
Correlation ID	Propagate across services
Message broker	Not mandatory initially

Never access another microservice's database directly.
11. API security rules
- Hash passwords securely.
- Never store raw card numbers, CVV, PIN or OTP.
- Verify payment provider webhook signatures.
- Use HTTPS in production.
- Validate all incoming data.
- Protect against SQL injection using parameterized ORM queries.
- Apply rate limits to sensitive endpoints.
- Avoid logging passwords, access tokens, or sensitive payment data.
- Use secure secret management.
12. Idempotency rules
Idempotency prevents duplicate business operations when clients retry requests.

Particularly important for:
- Order creation.
- Payment initiation.
- Payment processing.
- Refund initiation.
- Inventory reservations.
- Coupon usage.
For example:
POST /api/v1/orders

Idempotency-Key: unique-request-key


A repeated request with the same key should not create duplicate orders.
13. API documentation and testing rules
Tool	Responsibility
FastAPI	API implementation
Pydantic	Request/response validation
OpenAPI	API specification
Swagger UI	Interactive documentation
Postman	Manual API testing
Pytest	Automated testing
HTTPX	Internal calls and API tests

Each service should maintain its own API documentation and tests.

14. Overall API architecture rules
Our common API standards
API style

RESTful APIs

Versioning

URL-based /api/v1

Data format

JSON

Validation

Pydantic v2

Framework

FastAPI

Communication

HTTP REST + HTTPX

Security

JWT + RBAC

Testing

Pytest + Postman



Our API design rules are now established as a proposed baseline. They should be checked against the approved requirements before being frozen.

After this, we'll prepare the API catalogue service by service, showing:
1. Total number of APIs.
2. HTTP method and endpoint.
3. Purpose of each API.
4. Customer, admin or internal access.
5. API interaction diagram.