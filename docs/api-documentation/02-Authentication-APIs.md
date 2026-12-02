# Authentication API Document

**Project:** E-Commerce Backend API – Online Shopping Management System  
**Document ID:** EC-AUTH-API-001  
**Version:** 1.0  
**Status:** Draft for Review

---

# 1. Introduction

## 1.1 Purpose

This document defines the proposed REST API contracts for customer authentication and authorization.

Authentication Service is responsible for verifying user credentials, issuing and refreshing tokens, managing logout and supporting account authentication workflows.

User profile information is owned by User Service. Authentication credentials and authentication-related records are owned by Authentication Service.

## 1.2 Technology

- FastAPI
- Pydantic v2
- JWT
- PostgreSQL
- SQLAlchemy 2.x
- Psycopg 3

# 2. Base URL

`/api/v1/auth`

# 3. Authentication API Endpoint Catalogue

| No. | Method | Endpoint | Purpose | Access |
|---:|---|---|---|---|
| 1 | POST | /api/v1/auth/register | Register customer credentials/account | Public |
| 2 | POST | /api/v1/auth/login | Authenticate customer | Public |
| 3 | POST | /api/v1/auth/refresh | Refresh access token | Refresh token |
| 4 | POST | /api/v1/auth/logout | Logout and revoke refresh token/session | Authenticated |
| 5 | POST | /api/v1/auth/forgot-password | Initiate password reset | Public |
| 6 | POST | /api/v1/auth/reset-password | Reset password using valid reset token | Reset token |
| 7 | POST | /api/v1/auth/verify-email | Verify email address | Verification token |
| 8 | POST | /api/v1/auth/resend-verification | Resend email verification | Public / policy-controlled |
| 9 | GET | /api/v1/auth/me | Retrieve authenticated identity information | Authenticated |

These endpoint paths are proposed contracts and must be mapped to the exact approved Authentication Epic story IDs before implementation.

# 4. Registration API

## Endpoint

`POST /api/v1/auth/register`

## Purpose

Register a new customer account.

## Request Body – Proposed

```json
{
  "first_name": "Rahul",
  "last_name": "Kumar",
  "email": "rahul@example.com",
  "phone_number": "9876543210",
  "password": "ExampleStrongPassword123"
}
```

## Validation

- Email must have a valid format.
- Email uniqueness must follow a consistent normalization policy.
- Password must satisfy the approved password policy.
- Required fields must not be empty.
- Phone number must follow the approved validation rules.

## Success Response – Proposed

HTTP 201

```json
{
  "success": true,
  "message": "Registration successful",
  "data": {
    "user_id": "user-uuid",
    "email": "rahul@example.com",
    "verification_required": true
  }
}
```

## Possible Errors

- 400 – Invalid registration request.
- 409 – Email already registered.
- 422 – Request validation failure.
- 500 – Unexpected registration failure.

# 5. Login API

## Endpoint

`POST /api/v1/auth/login`

## Purpose

Authenticate a customer using registered credentials.

## Request Body

```json
{
  "email": "rahul@example.com",
  "password": "ExampleStrongPassword123"
}
```

## Success Response – Proposed

HTTP 200

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "access_token": "<access-token>",
    "refresh_token": "<refresh-token>",
    "token_type": "Bearer",
    "expires_in": 900,
    "user": {
      "user_id": "user-uuid",
      "role": "CUSTOMER"
    }
  }
}
```

The token lifetime and token delivery/storage mechanism must be finalized in the authentication security design.

## Possible Errors

- 401 – Invalid credentials.
- 403 – Account is inactive or access is not permitted.
- 422 – Invalid request format.
- 429 – Rate limit exceeded.

Do not disclose whether a specific email address exists in a way that enables account enumeration.

# 6. Refresh Token API

## Endpoint

`POST /api/v1/auth/refresh`

## Purpose

Issue a new access token using a valid refresh token.

## Request Body – Proposed

```json
{
  "refresh_token": "<refresh-token>"
}
```

## Success Response – Proposed

```json
{
  "success": true,
  "message": "Token refreshed successfully",
  "data": {
    "access_token": "<new-access-token>",
    "refresh_token": "<new-refresh-token>",
    "token_type": "Bearer",
    "expires_in": 900
  }
}
```

Refresh token rotation and revocation behavior must be defined in the security implementation specification.

## Possible Errors

- 401 – Invalid or expired refresh token.
- 401 – Revoked refresh token.
- 403 – Account is inactive.

# 7. Logout API

## Endpoint

`POST /api/v1/auth/logout`

## Headers

`Authorization: Bearer <access-token>`

## Request Body – Proposed

```json
{
  "refresh_token": "<refresh-token>"
}
```

## Purpose

Revoke the relevant refresh token or authentication session.

## Success Response

HTTP 200 or 204, according to the final response convention.

The logout operation must be safe against repeated requests.

# 8. Forgot Password API

## Endpoint

`POST /api/v1/auth/forgot-password`

## Request Body

```json
{
  "email": "rahul@example.com"
}
```

## Purpose

Initiate the password recovery workflow.

## Response

The API should return a generic response that does not reveal whether the email is registered.

# 9. Reset Password API

## Endpoint

`POST /api/v1/auth/reset-password`

## Request Body – Proposed

```json
{
  "reset_token": "<reset-token>",
  "new_password": "NewStrongPassword123"
}
```

## Purpose

Reset a password using a valid, unexpired and unused reset token.

The token must be invalidated after successful use.

# 10. Email Verification APIs

## Verify Email

`POST /api/v1/auth/verify-email`

Proposed request:

```json
{
  "verification_token": "<verification-token>"
}
```

## Resend Verification

`POST /api/v1/auth/resend-verification`

Proposed request:

```json
{
  "email": "rahul@example.com"
}
```

Responses must avoid unnecessary account-existence disclosure.

# 11. Authenticated User API

## Endpoint

`GET /api/v1/auth/me`

## Purpose

Retrieve the identity and authorization information associated with the authenticated token.

## Headers

`Authorization: Bearer <access-token>`

## Response – Proposed

```json
{
  "success": true,
  "message": "Authenticated identity retrieved",
  "data": {
    "user_id": "user-uuid",
    "role": "CUSTOMER",
    "is_active": true
  }
}
```

This endpoint returns authentication identity information. Full profile details remain owned by User Service.

# 12. Authentication and Authorization Rules

1. Public registration and login endpoints do not require an access token.
2. Protected endpoints require a valid access token.
3. Customer operations must enforce account ownership.
4. Administrator operations must enforce the approved administrative roles.
5. Internal service calls must use authenticated service identity.
6. Passwords must be securely hashed before storage.
7. Raw passwords must never be logged.
8. Refresh tokens must be stored securely and revocable.
9. Access tokens must have a defined expiration.
10. Authentication failures must not expose secrets.

# 13. JWT Standards

JWT claims should include only the information required for authentication and authorization.

Proposed claims:

- `sub`: authenticated user identifier.
- `iss`: token issuer.
- `aud`: intended audience, where used.
- `iat`: issued time.
- `exp`: expiration time.
- `jti`: token identifier, where required.
- Role or permission claims, if approved by the authorization design.

Services must validate signature, expiration, issuer and audience according to the token validation policy.

# 14. Authentication Error Codes

| Error Code | Meaning |
|---|---|
| AUTH_INVALID_CREDENTIALS | Invalid login credentials |
| AUTH_TOKEN_EXPIRED | Access token expired |
| AUTH_TOKEN_INVALID | Invalid access token |
| AUTH_REFRESH_INVALID | Invalid refresh token |
| AUTH_ACCOUNT_INACTIVE | Account is inactive |
| AUTH_EMAIL_EXISTS | Email already registered |
| AUTH_EMAIL_NOT_VERIFIED | Email verification required |
| AUTH_PERMISSION_DENIED | Operation not permitted |
| AUTH_RATE_LIMITED | Rate limit exceeded |

# 15. API Testing Requirements

Test the following:

- Successful registration.
- Duplicate email registration.
- Invalid email format.
- Weak password.
- Successful login.
- Invalid password.
- Inactive account login.
- Access token expiration.
- Invalid token signature.
- Successful token refresh.
- Expired and revoked refresh tokens.
- Repeated logout.
- Password reset token expiration.
- Reuse of reset token.
- Email verification.
- Role-based authorization.
- Rate limiting.

# 16. Dependencies

- User Service for customer profile creation or lookup.
- Notification Service for verification and password recovery messages.
- API Gateway for external request routing and token enforcement.

The registration workflow must define how Authentication Service and User Service coordinate account creation and handle partial failure.

# 17. Conclusion

This document defines the proposed Authentication Service API contracts for customer registration, login, token management, password recovery, email verification and authenticated identity retrieval.

**Document Status:** Draft for Review  
**Approval:** Pending