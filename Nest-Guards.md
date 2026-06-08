# Authentication and Authorization Guards

This document describes all authentication and authorization guards used in the Notify backend API.

## Guard Overview

Guards enforce authentication and authorization at the request level. They are stacked on routes to
create a validation pipeline:

- **Authentication Guards**: Validate JWT tokens, API keys, and ensure valid credentials
- **Authorization Guards**: Validate user roles, permissions, and business logic constraints
- **Feature Flag Guards**: Control feature availability based on tenant or global settings

---

## Quick Reference

| Guard                          | Purpose                                   | When to Use                                | Key Validation                                             |
| ------------------------------ | ----------------------------------------- | ------------------------------------------ | ---------------------------------------------------------- |
| **JwtGuard**                   | Prevent unprotected endpoints             | Global guardrail (automatically applied)   | Routes must be `@Public()` or have `@UseGuards()`          |
| **NotifyFrontendRoleGuard**    | Frontend user auth + RBAC                 | User-facing endpoints from web/mobile app  | JWT signature + tenant access + CSTAR role                 |
| **NotifyServiceGuard**         | Service-to-service auth via API Key       | Backend service calls via Kong API Gateway | X-Consumer-ID header + API key not revoked + tenant active |
| **NotifyAdminGuard**           | Admin-only operations                     | Tenant management, global config           | JWT signature + SSO admin role                             |
| **FeatureFlagGuard**           | Feature flag control                      | Endpoints with configurable features       | Feature flag enabled for tenant/globally                   |
| **SmsChannelFeatureFlagGuard** | SMS availability                          | Multi-channel endpoints (email + SMS)      | SMS feature flag enabled if SMS requested                  |
| **ApiKeyGuard**                | External API credentials (GC Notify only) | Passthrough endpoints to external services | API key header present and formatted correctly             |

---

## Global Guard

### JwtGuard

**Purpose**: Acts as a guardrail to prevent accidental unprotected endpoints.

**Key Features**:

- Does NOT validate JWT tokens (specific guards handle that)
- Enforces explicit authentication or authorization on all routes
- Routes must either be marked with `@Public()` decorator OR have custom guards applied via
  `@UseGuards()`

**Behavior**:

- Allows requests if route is marked `@Public()`
- Allows requests if route has custom guards applied (lets those guards handle auth)
- Rejects (401) if route is neither public nor guarded

**Why**: Prevents developers from accidentally creating unprotected endpoints that leak sensitive
data or functionality.

---

## Frontend Authentication Guards

### NotifyFrontendRoleGuard

**Purpose**: Validates frontend user requests with multi-layer authentication and tenant-scoped
role-based access control.

**Applies to**: End-user facing frontend routes where users login via Keycloak and select a tenant.

**Validation Flow**:

1. Validates JWT signature via Keycloak JWKS
2. Validates client ID (`azp` claim) matches configured NOTIFY_CLIENT_ID
3. Validates JWT issuer matches FRONTEND_KEYCLOAK_ISSUER
4. Requires `x-tenant-id` header (user's selected tenant from frontend)
5. Validates tenant exists in database
6. Calls CSTAR API to verify user has access to the selected tenant
7. Validates user has required CSTAR role via `@Roles()` decorator

**Error Responses**:

- 400: Missing `x-tenant-id` header or tenant doesn't exist
- 401: Invalid/missing JWT token
- 403: Client ID mismatch, issuer mismatch, user doesn't have access to tenant, or missing required
  CSTAR role

**Dependencies**: JWT strategy (Passport), TenantsService, CstarApiClient

---

## API Key Authentication Guard

### NotifyServiceGuard

**Purpose**: Validates external service calls authenticated with API keys generated in Notify and
stored in Kong API Gateway.

**Applies to**: API endpoints called by external services (Kong API Gateway validates the API key
and adds X-Consumer-ID header).

**Authentication Flow**:

1. Upstream service calls Kong API Gateway with `x-api-key` header
2. Kong's key-auth plugin validates the API key against its consumer database
3. If valid, Kong adds `X-Consumer-ID` header (the consumer ID from Kong) and forwards to backend
4. If invalid, Kong rejects the request (401) before it reaches the backend

**Guard Validation Flow**:

1. Requires `X-Consumer-ID` header (added by Kong after validating the API key)
2. Extracts consumer ID from X-Consumer-ID header
3. Looks up tenant that owns this API key in database
4. Validates API key record exists and is not revoked
5. Validates tenant exists and is active

**Error Responses**:

- 400: Tenant doesn't exist
- 401: Missing X-Consumer-ID header (Kong did not validate the API key), or API key not found in
  database
- 403: API key is revoked or tenant is inactive

**Dependencies**: TenantsService, ApiKeyService

**Key Differences from Previous JWT Flow**:

- No longer validates JWT tokens (Kong handles API key validation)
- X-Consumer-ID header is the proof that Kong validated the API key
- No client credentials flow—API key is generated in Notify and stored in Kong
- Tenant is linked to the API key, not extracted from JWT claims

---

## Admin Guard

### NotifyAdminGuard

**Purpose**: Validates admin users for global (non-tenant-specific) administrative operations.

**Applies to**: Admin routes like tenant management and global feature flag configuration.

**Validation Flow**:

1. Validates JWT signature via Keycloak JWKS
2. Validates user has required SSO role (e.g., NOTIFY_ADMIN) via `@Roles()` decorator
3. Does NOT check CSTAR roles—only SSO roles from JWT `client_roles`
4. Does NOT require `x-tenant-id` header

**Error Responses**:

- 401: Invalid/missing JWT token
- 403: User doesn't have required admin role

**Dependencies**: JWT strategy (Passport), Reflector

---

## Feature Flag Guards

### FeatureFlagGuard

**Purpose**: Controls access to endpoints based on feature flag status.

**Applies to**: Endpoints decorated with `@FeatureFlag()` where feature availability is configurable
per tenant or globally.

**Validation Flow**:

1. Extracts feature flag code from `@FeatureFlag()` decorator
2. Determines tenant ID (from `x-tenant-id` header, request.tenant, or query parameter)
3. Checks feature flag status with precedence: tenant-specific override → global flag → default
   (false)
4. Returns 403 if feature is disabled

**Error Responses**:

- 403: Feature is disabled for the tenant or globally

**Dependencies**: Reflector, FeatureFlagService, TenantsService

---

### SmsChannelFeatureFlagGuard

**Purpose**: Validates SMS channel availability on multi-channel endpoints.

**Applies to**: Endpoints that support multiple notification channels (email, SMS, etc.) where SMS
availability is controlled by a feature flag.

**Validation Flow**:

1. Checks if request body includes an `sms` field
2. If SMS is requested, validates SMS_NOTIFICATIONS feature flag is enabled for the tenant
3. If SMS is not requested, allows request through without flag validation

**Error Responses**:

- 403: SMS feature is disabled for the tenant

**Dependencies**: FeatureFlagService, Tenant context (request.tenant)

---

## External API Credential Guards

### ApiKeyGuard

**Purpose**: Validates API key credentials for passthrough endpoints to external APIs (GC Notify
only).

**Applies to**: Endpoints that forward requests to external services. Currently only used for GC
Notify passthrough endpoints.

⚠️ **Note**: This is separate from the API Key workflow described under NotifyServiceGuard.
ApiKeyGuard is for external service credentials (e.g., GC Notify API keys), while NotifyServiceGuard
validates API keys generated in Notify for service-to-service calls to Notify itself.

**Validation Flow**:

1. Checks for Authorization header with `ApiKey-v1` scheme
2. Validates format: `Authorization: ApiKey-v1 {api-key}`
3. Validates API key is not empty
4. Does NOT validate the key value itself (delegated to downstream service)

**Error Responses**:

- 401: Missing Authorization header, invalid scheme, or empty API key

**Dependencies**: None

---

## Guard Stack Examples

### Frontend Role-Based Endpoint

```
@UseGuards(NotifyFrontendRoleGuard)
@Roles('NOTIFY_TEMPLATE_EDITOR')
async updateTemplate() { }
```

Validates: JWT → tenant access → CSTAR role

### Service-to-Service Endpoint (API Key)

```
@UseGuards(NotifyServiceGuard)
async sendNotification() { }
```

Validates: X-Consumer-ID header (proof of Kong API key validation) → API key not revoked → tenant
active

### Admin Global Operation

```
@UseGuards(NotifyAdminGuard)
@Roles('NOTIFY_ADMIN')
async createTenant() { }
```

Validates: JWT → SSO admin role

### Feature-Controlled Endpoint

```
@UseGuards(FeatureFlagGuard)
@FeatureFlag('ADVANCED_REPORTING')
async advancedReport() { }
```

Validates: Feature flag enabled for tenant

---

## Authentication Token Flows

### Frontend Authentication (User Login)

1. User logs in via Keycloak FRONTEND_KEYCLOAK_ISSUER realm
2. Receives JWT with `iss`, `sub`, `azp`, `idir_user_guid` claims
3. Frontend includes JWT in Authorization Bearer header and `x-tenant-id` in header
4. NotifyFrontendRoleGuard validates JWT signature, tenant access, and CSTAR roles

### Service-to-Service Authentication (API Key via Kong)

1. Upstream service wants to send a notification
2. User created an API Key in Notify, which called Kong Admin API
3. Kong generated and stored the API key, returned key value to Notify
4. Notify stored key metadata in database (consumer ID, key ID, status)
5. Upstream service calls Kong with `x-api-key` header and API key value
6. Kong's key-auth plugin validates the API key against its consumer database
7. Kong adds `X-Consumer-ID` header (proof of validation) and forwards to backend
8. NotifyServiceGuard validates X-Consumer-ID header and checks key status in Notify database

---

## Configuration Requirements

Guards require the following environment variables:

### Keycloak Configuration

- `AUTH_NOTIFY_CLIENT_ID`: Client ID for frontend Keycloak (used by NotifyFrontendRoleGuard)
- `AUTH_FRONTEND_KEYCLOAK_ISSUER`: Frontend realm issuer URL
- `AUTH_KEYCLOAK_CLIENT_ID`: Generic client ID (used by NotifyAdminGuard)
- `AUTH_JWT_ISSUER`: JWT issuer (validation in some guards)
- `AUTH_API_GATEWAY_KEYCLOAK_ISSUER`: API gateway realm issuer URL (no longer used - Kong handles
  this)
- `AUTH_JWKS_URI`: JWKS endpoint for JWT signature validation

### Kong Admin API Configuration (NEW)

- `KONG_ADMIN_URL`: Kong Admin API endpoint (e.g., `http://kong-admin:8001`)
- `KONG_ADMIN_TOKEN_ENDPOINT`: OAuth2 token endpoint for Kong Admin API authentication
- `KONG_ADMIN_CLIENT_ID`: Service account client ID for Kong Admin API
- `KONG_ADMIN_CLIENT_SECRET`: Service account client secret for Kong Admin API

See [KONG_ADMIN_API_CONFIG.md](./KONG_ADMIN_API_CONFIG.md) for detailed Kong configuration setup.

---

## Common Errors and Debugging

| Error                            | Cause                        | Solution                                                           |
| -------------------------------- | ---------------------------- | ------------------------------------------------------------------ |
| 401 Unauthorized                 | Missing/invalid JWT          | Check Authorization Bearer header has valid token from Keycloak    |
| 401 Unauthorized (API Key)       | Kong didn't validate key     | Check `x-api-key` header has valid key; Kong rejected it           |
| 401 Unauthorized (X-Consumer-ID) | Missing X-Consumer-ID header | Ensure request came through Kong gateway (not directly to backend) |
| 403 Forbidden                    | Client ID mismatch           | Verify `azp` claim in JWT matches configured NOTIFY_CLIENT_ID      |
| 403 Forbidden                    | User not in CSTAR            | Verify user is assigned to tenant in CSTAR system                  |
| 403 Forbidden                    | API key revoked              | Check if key was revoked in Notify; generate a new key             |
| 400 Bad Request                  | Missing x-tenant-id          | Add `x-tenant-id` header to request                                |
| 403 Forbidden                    | Feature disabled             | Enable feature flag in database for tenant or globally             |

---

## Decorator Reference

- `@Public()`: Marks route as publicly accessible (no auth needed)
- `@UseGuards(Guard)`: Applies guard(s) to route
- `@Roles('ROLE_NAME')`: Specifies required role(s) for guard validation
- `@FeatureFlag('FLAG_NAME')`: Specifies feature flag to check with FeatureFlagGuard
