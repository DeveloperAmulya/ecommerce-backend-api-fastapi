# EPIC-01: Authentication and Authorization

**Epic ID:** EPIC-01  
**Epic Priority:** P0 – Critical  
**Epic Name:** Authentication and Authorization  
**Business Objective:** Provide secure authentication and role-based access to customers, staff and administrators.  
**Primary Actors:** Customer, Admin, Staff, System.

**Technology Context:** Python, FastAPI, Pydantic v2, PostgreSQL, SQLAlchemy 2.x, Psycopg 3, JWT authentication and Django Admin integration.

---

## US-AUTH-001 – Customer Registration

**User Story**

As a customer, I want to register an account so that I can use the shopping platform.

**Definition of Ready (DoR)**

- Registration workflow and customer account creation process are understood.
- Required and optional registration fields are identified.
- Customer role assignment rules are defined.
- Email format, password strength and input validation rules are documented.
- Duplicate email handling is identified and linked to US-AUTH-002.
- User table and account creation database impact are understood.
- Registration API request and response structure is agreed.
- Password hashing requirements are documented.
- Story dependencies and test scenarios are identified.

**Definition of Done (DoD)**

- Customer registration API is implemented.
- Pydantic request and response schemas are created.
- Registration service and repository operations are implemented.
- Input validation and appropriate error handling are implemented.
- Customer records are stored successfully in PostgreSQL.
- Password is stored only as a secure hash.
- Customer role is assigned by the system, never trusted from user input.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A customer can register using all mandatory valid fields.
2. A successful registration creates a customer account.
3. The system assigns the default CUSTOMER role automatically.
4. A customer cannot assign ADMIN or STAFF privileges during registration.
5. Invalid email formats are rejected.
6. Missing mandatory fields are rejected.
7. Passwords that do not satisfy configured password rules are rejected.
8. Password confirmation must match the password if confirmation is included in the request.
9. Duplicate email handling follows US-AUTH-002.
10. Successful registration returns an appropriate success response without exposing the password or password hash.
11. Database failures do not leave partially created customer records.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| first_name | Customer's first name | Yes |
| last_name | Customer's last name | Yes |
| email | Customer email address | Yes |
| password | Password supplied during registration | Yes |
| confirm_password | Password confirmation | If included in API contract |
| phone_number | Customer contact number | Optional |
| id | Unique user identifier | Database-generated |
| password_hash | Securely hashed password | Database-generated |
| role | Customer authorization role | System-generated |
| account_status | Current account status | System-generated |
| created_at | Account creation timestamp | System-generated |
| updated_at | Last update timestamp | System-generated |

---

## US-AUTH-002 – Unique Email Address

**User Story**

As a customer, I want to use a unique email address so that my account can be identified correctly.

**Definition of Ready (DoR)**

- Email uniqueness rules are defined.
- Email normalization rules are documented.
- Case-insensitive duplicate handling is agreed.
- Existing customer records and database constraints are considered.
- Registration and email-update workflows that use this validation are identified.
- API validation and database uniqueness responsibilities are understood.
- Concurrent registration scenarios are identified.

**Definition of Done (DoD)**

- Email normalization logic is implemented.
- Duplicate email validation is implemented at the application level.
- Database-level uniqueness is enforced.
- Case-insensitive email uniqueness is handled consistently.
- Appropriate conflict responses are returned.
- Concurrent registration tests are implemented.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A customer can register using an email address that is not already registered.
2. Duplicate normalized email addresses are rejected.
3. Email comparison is case-insensitive.
4. Leading and trailing whitespace is removed before comparison.
5. Email normalization is applied consistently during registration and relevant email updates.
6. Database constraints prevent duplicate accounts even when concurrent requests occur.
7. Duplicate email attempts return an appropriate validation or conflict response.
8. Existing accounts are not overwritten when a duplicate registration is attempted.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| email | Email supplied by the customer | Yes |
| normalized_email | Normalized email used for uniqueness checks | Yes |
| id | User identifier | Database-generated |
| created_at | Record creation timestamp | System-generated |
| updated_at | Last update timestamp | System-generated |

**Database consideration:** A unique constraint or unique index must enforce normalized email uniqueness. The exact normalization strategy must be consistent across the application.

---

## US-AUTH-003 – Secure Password Hashing

**User Story**

As a system, I want passwords securely hashed so that customer credentials are protected.

**Definition of Ready (DoR)**

- Password hashing requirements are documented.
- A secure password hashing algorithm and configuration are selected.
- Password storage and verification workflows are understood.
- Password strength rules are defined.
- Registration, password reset and password change flows are identified.
- Secure handling of passwords in logs, API responses and database operations is defined.
- Existing password storage requirements are reviewed.

**Definition of Done (DoD)**

- Password hashing utility is implemented.
- Password verification utility is implemented.
- Password hashes are stored instead of plaintext passwords.
- Password hashes are never returned through APIs.
- Passwords are not written to application logs.
- Hashing configuration is stored and managed securely.
- Registration and password reset workflows use the same approved hashing mechanism.
- Unit tests verify hashing and password verification.
- Security-related tests pass.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. Plaintext passwords are never stored in PostgreSQL.
2. Passwords are hashed before database persistence.
3. The system can verify a submitted password against its stored hash.
4. The same password does not need to produce the same hash each time.
5. Password hashes are never included in API responses.
6. Passwords and password hashes are not exposed in logs.
7. Password reset and password change workflows update the stored hash securely.
8. A failed password verification does not authenticate the user.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| password | Plaintext password received temporarily through a secure request | Request only |
| confirm_password | Password confirmation, if required by the workflow | Request only |
| password_hash | Hashed password stored in the database | Yes |
| password_changed_at | Timestamp of the latest password change | Recommended |
| created_at | Record creation timestamp | System-generated |
| updated_at | Last update timestamp | System-generated |

**Security recommendation:** Use a modern password hashing algorithm such as Argon2id, with appropriately configured parameters. Do not use ordinary SHA-256 or reversible encryption as a password storage mechanism.

---

## US-AUTH-004 – Customer Login

**User Story**

As a customer, I want to log in so that I can access my account.

**Definition of Ready (DoR)**

- Login workflow is documented.
- Accepted login identifier is defined.
- Password verification process is understood.
- Account status validation is identified.
- Authentication response structure is agreed.
- Invalid credential handling is documented.
- Login failure tracking and rate-limiting dependencies are identified.
- Required database fields and indexes are identified.

**Definition of Done (DoD)**

- Login API is implemented.
- Login request and response schemas are created.
- User lookup and password verification are implemented.
- Account status is checked before authentication succeeds.
- Successful authentication returns the agreed authentication response.
- Invalid credentials return an appropriate response without revealing whether an email exists.
- Sensitive information is excluded from logs and responses.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A registered customer can log in using valid credentials.
2. A valid login results in successful authentication.
3. Invalid email or password combinations are rejected.
4. Error responses do not disclose whether a particular email address is registered.
5. Blocked or inactive accounts cannot authenticate.
6. Incorrect credentials do not result in token generation.
7. Successful authentication follows the configured token-generation workflow.
8. Login attempts are recorded where required for security monitoring.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| email | Customer login identifier | Yes |
| password | Customer password | Yes |
| access_token | Authentication access token | Response |
| refresh_token | Session renewal token | Response, if returned through this channel |
| token_type | Token type, normally Bearer | Response |
| expires_in | Access token lifetime in seconds | Response |
| id | User identifier | Database |
| password_hash | Stored password hash used for verification | Database |
| account_status | Account status | Database |
| last_login_at | Latest successful login timestamp | Recommended |

---

## US-AUTH-005 – Access and Refresh Tokens

**User Story**

As an authenticated user, I want access and refresh tokens so that I can securely use protected APIs.

**Definition of Ready (DoR)**

- Access-token and refresh-token responsibilities are documented.
- Token expiration policies are defined.
- JWT signing algorithm and key-management approach are selected.
- Required token claims are identified.
- Token delivery and storage strategy is agreed.
- Refresh-token persistence and revocation requirements are identified.
- Authentication response structure is finalized.
- Security requirements for token leakage and replay are documented.

**Definition of Done (DoD)**

- Access-token generation is implemented.
- Refresh-token generation is implemented.
- Token expiry is configured.
- Required JWT claims are included.
- Signing and verification use approved cryptographic configuration.
- Refresh-token persistence or session management is implemented as designed.
- Tokens are returned or delivered according to the agreed security strategy.
- Token values and signing secrets are not logged.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. Successful authentication generates an access token.
2. A refresh token is generated according to the configured session policy.
3. Tokens contain the required claims.
4. Tokens have configured expiration times.
5. Tokens are signed using the approved signing algorithm.
6. The system does not expose signing secrets.
7. A token cannot be modified without invalidating its signature.
8. Token generation follows the configured user and account-status rules.
9. Sensitive token values are not written to logs.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| access_token | Short-lived token for protected API access | Response |
| refresh_token | Credential used to renew access | Response or secure cookie |
| token_type | Token scheme | Response |
| expires_in | Access-token expiry duration | Response |
| sub | JWT subject containing user identifier | Token claim |
| jti | Unique token identifier | Token claim, recommended |
| iat | Token issued-at timestamp | Token claim |
| exp | Token expiration timestamp | Token claim |
| iss | Token issuer | Token claim, if configured |
| aud | Intended token audience | Token claim, if configured |
| role | User role or authorization context | Token claim, if used |
| token_hash | Stored refresh-token hash, if persistence is used | Database |
| expires_at | Refresh-token expiry | Database |
| revoked_at | Revocation timestamp | Database, nullable |

---

## US-AUTH-006 – JWT Token Validation

**User Story**

As a system, I want to validate JWT tokens so that unauthorized requests are rejected.

**Definition of Ready (DoR)**

- JWT validation rules are documented.
- Approved signing algorithms and verification keys are configured.
- Token expiration and claim validation requirements are defined.
- Required claims are identified.
- Authentication dependency or middleware responsibilities are agreed.
- Invalid, expired and malformed token scenarios are identified.
- Token revocation requirements are understood.
- Expected authentication error responses are documented.

**Definition of Done (DoD)**

- JWT validation logic is implemented.
- Signature verification is implemented.
- Expiration and required claim validation are implemented.
- Malformed and unsupported tokens are rejected.
- Authentication dependencies are integrated with protected endpoints.
- Token validation failures return appropriate authentication errors.
- Unit and integration tests cover valid and invalid tokens.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A correctly signed, valid and unexpired token is accepted.
2. Expired tokens are rejected.
3. Tokens with invalid signatures are rejected.
4. Malformed tokens are rejected.
5. Tokens using unapproved signing algorithms are rejected.
6. Tokens missing required claims are rejected.
7. Tokens with invalid issuer or audience are rejected when those claims are configured as mandatory.
8. Unauthenticated requests to protected endpoints receive HTTP 401.
9. Invalid tokens never grant access to protected resources.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| Authorization | HTTP authorization header | Yes |
| token | JWT supplied by the client | Yes |
| sub | User identifier claim | Yes |
| exp | Token expiration claim | Yes |
| iat | Issued-at claim | As configured |
| iss | Issuer claim | If configured |
| aud | Audience claim | If configured |
| jti | Token identifier | If used |
| role | Authorization context | If included |
| token_status | Valid, expired or revoked validation result | Internal |

---

## US-AUTH-007 – Refresh Access Token

**User Story**

As a customer, I want to refresh my access token so that I can continue my session securely.

**Definition of Ready (DoR)**

- Refresh-token workflow is documented.
- Refresh-token expiry policy is defined.
- Refresh-token validation requirements are documented.
- Token rotation policy is decided.
- Revocation and reuse-detection dependencies are identified.
- User account status must be checked before issuing a new access token.
- Refresh API request and response structures are defined.

**Definition of Done (DoD)**

- Refresh-token API is implemented.
- Refresh-token signature or credential validation is implemented.
- Expiry and revocation checks are implemented.
- User account status is checked.
- New access-token generation is implemented.
- Refresh-token rotation is implemented if enabled by the selected policy.
- Reuse and invalid-token scenarios are handled.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A customer with a valid refresh credential can request a new access token.
2. An expired refresh credential is rejected.
3. A revoked refresh credential is rejected.
4. A malformed or incorrectly signed refresh token is rejected.
5. The system verifies that the associated user account is still eligible to authenticate.
6. A new access token is generated only after successful validation.
7. If refresh-token rotation is enabled, the old refresh token cannot be reused after successful rotation.
8. Failed refresh requests do not generate valid access tokens.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| refresh_token | Existing refresh credential | Yes |
| access_token | Newly generated access token | Response |
| new_refresh_token | Rotated refresh credential, if rotation is enabled | Conditional response |
| token_type | Token scheme | Response |
| expires_in | New access-token lifetime | Response |
| user_id | Associated user identifier | Database/internal |
| token_hash | Stored refresh-token hash | Database, if persisted |
| expires_at | Refresh-token expiry | Database |
| revoked_at | Revocation timestamp | Database, nullable |
| replaced_by_token_id | New token reference during rotation | Database, if rotation is enabled |

---

## US-AUTH-008 – Customer Logout

**User Story**

As a customer, I want to log out so that my active refresh session is revoked.

**Definition of Ready (DoR)**

- Logout workflow is documented.
- Session and refresh-token storage strategy is finalized.
- Token revocation mechanism is defined.
- Logout behavior for one session versus all sessions is clarified.
- Expired and already-revoked token behavior is documented.
- Client-side token cleanup responsibilities are identified.
- API request and response structure is agreed.

**Definition of Done (DoD)**

- Logout API is implemented.
- Refresh-session revocation is implemented.
- Revoked credentials cannot be used to refresh tokens.
- Repeated logout requests are handled safely.
- Appropriate response is returned after logout.
- Client-side logout behavior is documented.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. An authenticated customer can request logout.
2. The customer's active refresh session is revoked.
3. A revoked refresh token cannot generate new access tokens.
4. Repeated logout requests do not create inconsistent session states.
5. Logout does not revoke unrelated sessions unless the selected policy explicitly requires it.
6. The API returns an appropriate response after successful logout.
7. The client removes locally stored authentication credentials according to the chosen storage strategy.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| refresh_token | Session credential to revoke, if supplied in request | As designed |
| Authorization | Current access-token header | If required by endpoint |
| token_id | Identifier of session or refresh token | Internal |
| user_id | User associated with session | Database |
| revoked_at | Revocation timestamp | Database |
| expires_at | Session/token expiry | Database |
| revocation_reason | Reason for revocation, if tracked | Recommended |

---

## US-AUTH-009 – Request Password Recovery

**User Story**

As a customer, I want to request password recovery so that I can regain access to my account.

**Definition of Ready (DoR)**

- Forgot-password workflow is documented.
- Email-based account recovery process is agreed.
- Password reset token generation requirements are defined.
- Token expiry and single-use rules are documented.
- Email delivery integration is identified.
- Account enumeration protection is considered.
- Rate-limiting and abuse prevention dependencies are identified.
- Reset link and response behavior are agreed.

**Definition of Done (DoD)**

- Password recovery request API is implemented.
- Secure reset-token generation is implemented.
- Reset token is stored securely, preferably as a hash.
- Token expiry is enforced.
- Email notification is integrated with the selected email provider or development email service.
- Responses do not reveal whether an email is registered.
- Rate limiting is applied according to configured policy.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A customer can submit an email address to request password recovery.
2. The system initiates the recovery workflow for an eligible registered account.
3. A secure, time-limited recovery token is generated.
4. The reset link or token is delivered through the configured recovery channel.
5. Unknown email addresses receive a response that does not reveal account existence.
6. Expired or invalid recovery tokens cannot be used.
7. Repeated recovery requests are controlled by configured rate limits.
8. Recovery tokens are not exposed in application logs.
9. The request does not change the customer's existing password.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| email | Email submitted for recovery | Yes |
| reset_token | Temporary password recovery credential | Generated |
| token_hash | Secure hash of recovery token | Database |
| user_id | Associated user identifier | Database |
| expires_at | Recovery token expiry | Database |
| used_at | Time token was consumed | Database, nullable |
| created_at | Token creation timestamp | Database |
| delivery_status | Recovery email delivery result, if tracked | Recommended |

---

## US-AUTH-010 – Reset Password

**User Story**

As a customer, I want to reset my password so that I can regain access securely.

**Definition of Ready (DoR)**

- Password reset workflow is documented.
- Recovery-token validation rules are finalized.
- Token expiry and single-use policies are defined.
- Password strength and confirmation rules are agreed.
- Password hashing utility from US-AUTH-003 is available.
- Existing refresh-session handling after password reset is defined.
- API request and response structures are agreed.

**Definition of Done (DoD)**

- Password reset API is implemented.
- Recovery-token validation is implemented.
- Expired, invalid and previously used tokens are rejected.
- New passwords are validated and securely hashed.
- Password hash is updated successfully.
- Recovery token is marked as used.
- Existing sessions are revoked according to the approved security policy.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. A customer can reset a password using a valid recovery token.
2. The new password must satisfy configured password rules.
3. Password confirmation must match if confirmation is part of the request.
4. Expired reset tokens are rejected.
5. Invalid reset tokens are rejected.
6. Previously used reset tokens cannot be reused.
7. The new password is securely hashed before storage.
8. The previous password no longer authenticates the user.
9. Existing sessions are revoked according to the configured reset policy.
10. The system confirms successful password reset without returning sensitive credentials.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| reset_token | Password recovery credential | Yes |
| new_password | New password | Yes |
| confirm_password | Password confirmation | If included in API contract |
| user_id | Associated user identifier | Internal |
| password_hash | Updated password hash | Database |
| password_changed_at | Password change timestamp | Database |
| used_at | Token consumption timestamp | Database |
| revoked_at | Session revocation timestamp | Database, if applicable |
| updated_at | User record update timestamp | Database |

---

## US-AUTH-011 – Manage User Roles

**User Story**

As an administrator, I want to manage user roles so that access is controlled.

**Definition of Ready (DoR)**

- Supported user roles are documented.
- Role responsibilities and permissions are defined.
- Administrator authorization requirements are documented.
- Customer self-role assignment restrictions are defined.
- Role-change workflow is agreed.
- Audit logging requirements are identified.
- Database relationship between users and roles is understood.
- API request and response structures are agreed.

**Definition of Done (DoD)**

- Authorized role-management API is implemented.
- Role validation is implemented.
- Only authorized administrators can modify privileged roles.
- Customers cannot grant themselves elevated permissions.
- Role changes are persisted successfully.
- Role-change audit records are created.
- Invalid role assignments are rejected.
- Relevant authorization tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. An authorized administrator can assign or update user roles.
2. Only roles defined by the system can be assigned.
3. A customer cannot assign ADMIN or STAFF roles to themselves.
4. Unauthorized users cannot access role-management operations.
5. Invalid role values are rejected.
6. Role changes are recorded with the administrator and timestamp.
7. Role changes take effect according to the configured token/permission refresh policy.
8. The system prevents unauthorized privilege escalation.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| user_id | User whose role is being changed | Yes |
| role | New role identifier or role name | Yes |
| previous_role | Previous role for audit history | Internal |
| changed_by | Administrator performing the change | Internal |
| change_reason | Explanation for role modification | Recommended |
| changed_at | Role-change timestamp | Database |
| id | Role identifier | Database |
| name | Role name | Database |
| description | Role description | Recommended |

**Suggested roles for the initial platform:** CUSTOMER, ADMIN, STAFF. More granular staff roles can be introduced through the admin permission model.

---

## US-AUTH-012 – Manage Account Status

**User Story**

As an administrator, I want to manage account status so that inactive or blocked accounts cannot access protected operations.

**Definition of Ready (DoR)**

- Supported account statuses are documented.
- Account status transition rules are defined.
- Administrator permissions for account management are documented.
- Login and protected API status-check requirements are identified.
- Effects on existing sessions are agreed.
- Account status change audit requirements are identified.
- API and database impact are understood.

**Definition of Done (DoD)**

- Account status management API is implemented.
- Valid status transitions are enforced.
- Only authorized administrators can change account status.
- Login checks account status.
- Protected API authorization checks account status according to the security policy.
- Existing sessions are handled according to the selected blocking policy.
- Status changes are recorded in audit history.
- Unit and integration tests pass.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. An authorized administrator can activate, deactivate or block an account according to permitted transitions.
2. Invalid status values are rejected.
3. Inactive or blocked users cannot authenticate.
4. Existing sessions are invalidated or denied access according to the configured policy.
5. A blocked account cannot access protected operations.
6. Unauthorized users cannot change another user's account status.
7. Account status changes are recorded with actor and timestamp.
8. Account history and related order records are not deleted when an account is deactivated.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| user_id | Account being managed | Yes |
| account_status | Current account status | Yes |
| previous_status | Previous status | Internal |
| status_reason | Reason for status change | Recommended |
| changed_by | Administrator performing the change | Internal |
| changed_at | Status change timestamp | Database |
| blocked_at | Time account was blocked | Conditional |
| deactivated_at | Time account was deactivated | Conditional |
| updated_at | Last update timestamp | Database |

**Suggested initial statuses:** ACTIVE, INACTIVE, BLOCKED. Final transition rules should be confirmed before implementation.

---

## US-AUTH-013 – Enforce Permissions

**User Story**

As a system, I want to enforce permissions so that users can access only authorized operations.

**Definition of Ready (DoR)**

- Role-based access-control model is documented.
- Roles and their permissions are identified.
- Protected API endpoints are mapped to required permissions.
- Authorization and authentication responsibilities are separated.
- Ownership checks for customer-specific resources are identified.
- Expected HTTP 401 and HTTP 403 behavior is documented.
- Permission enforcement approach in FastAPI is agreed.
- Admin and staff permission requirements are understood.

**Definition of Done (DoD)**

- Reusable authorization dependencies or permission checks are implemented.
- Protected endpoints enforce required permissions.
- Role and permission validation is implemented.
- Resource ownership checks are implemented where applicable.
- Unauthorized access returns appropriate HTTP responses.
- Authorization is enforced on the server, not just in the frontend.
- Unit and integration tests cover allowed and denied access.
- API documentation describes access requirements.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. Unauthenticated users cannot access protected endpoints.
2. Authenticated users can access only endpoints permitted by their roles and permissions.
3. Customers cannot access administrator-only operations.
4. Staff members can access only operations granted to their permissions.
5. Users cannot access another customer's private resources without authorization.
6. Unauthorized roles receive HTTP 403 responses.
7. Missing or invalid authentication receives HTTP 401 responses.
8. Authorization checks are enforced on every relevant server-side endpoint.
9. Modifying frontend requests cannot bypass backend authorization.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| user_id | Authenticated user identifier | Internal |
| role_id | Associated role identifier | Internal |
| role_name | Role name | Internal |
| permission_id | Permission identifier | Internal |
| permission_code | Permission key, such as order.read | Internal |
| resource | Protected resource type | Internal |
| action | Requested operation | Internal |
| owner_id | Resource owner identifier for ownership checks | Conditional |
| Authorization | Authentication header | Request |
| decision | Authorization result: allow or deny | Internal |

**Suggested permission examples:**

- `product.read`
- `product.create`
- `product.update`
- `inventory.manage`
- `order.read`
- `order.update`
- `user.manage`
- `role.manage`

---

## US-AUTH-014 – Protect Login Against Repeated Failed Attempts

**User Story**

As a system, I want to protect login endpoints from repeated failed attempts so that account abuse is reduced.

**Definition of Ready (DoR)**

- Login abuse scenarios are identified.
- Rate-limiting strategy is selected.
- Rate-limit thresholds and time windows are configurable.
- IP-based and account-based tracking requirements are considered.
- Failed-login tracking requirements are documented.
- Lockout or temporary restriction policy is defined.
- Response behavior for rate-limited requests is agreed.
- Monitoring and audit requirements are identified.
- Distributed deployment implications are considered.

**Definition of Done (DoD)**

- Login rate-limiting mechanism is implemented.
- Failed login attempts are tracked according to the selected policy.
- Configured limits are enforced.
- Temporary restrictions are applied when thresholds are exceeded.
- Rate-limit state is managed safely across application instances if deployed in a distributed environment.
- Appropriate HTTP 429 responses are returned when rate limits are exceeded.
- Security events are logged without recording passwords or tokens.
- Unit and integration tests cover repeated failed attempts.
- API documentation is updated.
- Code review is completed.
- No unresolved critical defects remain.
- Git changes are committed and pushed.
- All acceptance criteria are verified.

**Acceptance Criteria**

1. The login endpoint enforces configured request limits.
2. Repeated failed login attempts are tracked.
3. Requests exceeding configured limits are temporarily restricted.
4. Rate-limited requests receive HTTP 429.
5. Rate-limit restrictions are lifted according to the configured policy.
6. Valid customers are not permanently blocked solely because of a temporary rate limit.
7. Security controls consider both account-based and IP-based abuse where configured.
8. Sensitive credentials are never included in security logs.
9. Rate-limiting works consistently across application instances when the production architecture requires shared state.

**Required Field Names**

| Field | Purpose | Required |
|---|---|---|
| email | Login identifier used for account-level tracking | Yes |
| ip_address | Client IP used for abuse monitoring | Yes |
| failed_attempt_count | Number of failed attempts | Internal |
| last_failed_at | Latest failed attempt timestamp | Internal |
| locked_until | Temporary restriction expiry | Conditional |
| rate_limit_key | Identifier used by rate limiter | Internal |
| request_count | Requests in the configured time window | Internal |
| window_started_at | Start of rate-limit window | Internal |
| created_at | Tracking record creation timestamp | System-generated |
| updated_at | Tracking record update timestamp | System-generated |

---

# EPIC-01 – Cross-Story Development Rules

These rules apply to all 14 Authentication and Authorization stories.

## 1. Common Definition of Ready checklist

A story must satisfy the following before development starts:

- [ ] Business objective is understood.
- [ ] Acceptance criteria are clear and testable.
- [ ] Dependencies are identified.
- [ ] Relevant business and security rules are documented.
- [ ] Required API behavior is understood.
- [ ] Database impact is identified where applicable.
- [ ] Required fields and validation rules are identified.
- [ ] Error responses are understood.
- [ ] Story is small enough to estimate and implement.

## 2. Common Definition of Done checklist

A story is complete only when:

- [ ] Implementation is finished.
- [ ] Code follows project conventions.
- [ ] Required validation is implemented.
- [ ] Unit and relevant integration tests pass.
- [ ] API documentation is updated.
- [ ] Code review is completed.
- [ ] No unresolved critical defects remain.
- [ ] Git changes are committed and pushed.
- [ ] Acceptance criteria are verified.

## 3. EPIC-01 Dependencies

| Story ID      | Depends on / Related to |             Reason |
|---|---|---|
| US-AUTH-001 | US-AUTH-002, US-AUTH-003 | Registration requires email uniqueness and password hashing |
| US-AUTH-002 | Database foundation | Email uniqueness must be enforced in PostgreSQL |
| US-AUTH-003 | None | Password hashing utility is a foundational security capability |
| US-AUTH-004 | US-AUTH-003, US-AUTH-012 | Login requires password verification and account-status checks |
| US-AUTH-005 | US-AUTH-003 | Token generation follows successful authentication |
| US-AUTH-006 | US-AUTH-005 | JWT validation requires the agreed token structure and signing configuration |
| US-AUTH-007 | US-AUTH-005, US-AUTH-006 | Refresh requires valid refresh credentials and token validation |
| US-AUTH-008 | US-AUTH-005 | Logout requires a refresh-session or token-revocation mechanism |
| US-AUTH-009 | US-AUTH-003, email integration | Recovery requires secure token storage and delivery |
| US-AUTH-010 | US-AUTH-003, US-AUTH-009 | Reset requires password hashing and a valid recovery token |
| US-AUTH-011 | Database foundation | Role assignment requires role and user persistence |
| US-AUTH-012 | US-AUTH-004, US-AUTH-006 | Account status must affect authentication and protected access |
| US-AUTH-013 | US-AUTH-005, US-AUTH-006, US-AUTH-011 | Authorization requires authenticated identity, role and permission rules |
| US-AUTH-014 | US-AUTH-004 | Rate limiting protects the login workflow |

## 4. Important implementation boundaries

- FastAPI will own authentication and authorization business logic.
- Django Admin will use protected backend capabilities rather than independently implementing a second authentication business layer.
- PostgreSQL will enforce important data integrity constraints.
- Passwords, refresh tokens and reset tokens must be handled securely.
- JWT authentication and role-based authorization are separate responsibilities.
- Customer, staff and administrator privileges must never be trusted from client-submitted data.
- Authentication and authorization must be tested at API level, not only through frontend behavior.

## 5. Epic Review Status

**Epic:** EPIC-01 – Authentication and Authorization  
**Total User Stories:** 14  
**Priority:** P0 – Critical  
**Review Status:** Detailed draft – Pending review  
**Implementation Status:** Not Started

The stories and field names in this document are proposed backlog definitions. They become approved implementation requirements only after review.

