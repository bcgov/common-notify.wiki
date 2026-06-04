This document describes all authentication and authorization guards used in the Notify backend API.

## Guard Overview

Guards enforce authentication and authorization at the request level. They are stacked on routes to create a validation pipeline:

- **Authentication Guards**: Validate JWT tokens and ensure valid credentials
- **Authorization Guards**: Validate user roles, permissions, and business logic constraints
- **Feature Flag Guards**: Control feature availability based on tenant or global settings

---

## Quick Reference

| Guard | Purpose | When to Use | Key Validation |
|-------|---------|------------|-----------------|
| **JwtGuard** | Prevent unprotected endpoints | Global guardrail (automatically applied) | Routes must be `@Public()` or have `@UseGuards()` |
| **NotifyFrontendRoleGuard** | Frontend user auth + RBAC | User-facing endpoints from web/mobile app | JWT signature + tenant access + CSTAR role |
| **NotifyServiceGuard** | Service-to-service auth | Backend service calls via Kong | JWT issuer + client authorization to tenant |
| **NotifyAdminGuard** | Admin-only operations | Tenant management, global config | JWT signature + SSO admin role |
| **FeatureFlagGuard** | Feature flag control | Endpoints with configurable features | Feature flag enabled for tenant/globally |
| **SmsChannelFeatureFlagGuard** | SMS availability | Multi-channel endpoints (email + SMS) | SMS feature flag enabled if SMS requested |
| **ApiKeyGuard** | External API credentials | Passthrough endpoints (GC Notify, etc.) | API key header present and formatted correctly |

---

## Global Guard

### JwtGuard

**Purpose**: Acts as a guardrail to prevent accidental unprotected endpoints.

**Key Features**:
- Does NOT validate JWT tokens (specific guards handle that)
- Enforces explicit authentication or authorization on all routes
- Routes must either be marked with `@Public()` decorator OR have custom guards applied via `@UseGuards()`

**Behavior**:
- Allows requests if route is marked `@Public()`
- Allows requests if route has custom guards applied (lets those guards handle auth)
- Rejects (401) if route is neither public nor guarded

**Why**: Prevents developers from accidentally creating unprotected endpoints that leak sensitive data or functionality.

---

## Frontend Authentication Guards

### NotifyFrontendRoleGuard

**Purpose**: Validates frontend user requests with multi-layer authentication and tenant-scoped role-based access control.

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
- 403: Client ID mismatch, issuer mismatch, user doesn't have access to tenant, or missing required CSTAR role

**Dependencies**: JWT strategy (Passport), TenantsService, CstarApiClient

---

## Service-to-Service Guard

### NotifyServiceGuard

**Purpose**: Validates backend service-to-service API calls from other government services.

**Applies to**: API endpoints called by backend services (Kong API gateway handles initial OAuth2 client credentials flow).

**Validation Flow**:
1. Requires `x-tenant-id` header (supplied by calling service)
2. Extracts JWT from Authorization Bearer header
3. Decodes JWT manually (no signature validation—Kong gateway already validated)
4. Validates issuer matches service realm (API gateway realm, NOT frontend)
5. Extracts client ID from JWT `azp` claim
6. Looks up tenant by external ID in database
7. Verifies client_id + tenant_id mapping exists in database (service is authorized to access this tenant)

**Error Responses**:
- 400: Missing `x-tenant-id` header or tenant doesn't exist
- 401: Missing/invalid authorization header, invalid issuer, or missing client ID
- 403: Client is not authorized to access the tenant

**Dependencies**: ConfigService, TenantsService, ClientTenantMappingService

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

**Applies to**: Endpoints decorated with `@FeatureFlag()` where feature availability is configurable per tenant or globally.

**Validation Flow**:
1. Extracts feature flag code from `@FeatureFlag()` decorator
2. Determines tenant ID (from `x-tenant-id` header, request.tenant, or query parameter)
3. Checks feature flag status with precedence: tenant-specific override → global flag → default (false)
4. Returns 403 if feature is disabled

**Error Responses**:
- 403: Feature is disabled for the tenant or globally

**Dependencies**: Reflector, FeatureFlagService, TenantsService

---

### SmsChannelFeatureFlagGuard

**Purpose**: Validates SMS channel availability on multi-channel endpoints.

**Applies to**: Endpoints that support multiple notification channels (email, SMS, etc.) where SMS availability is controlled by a feature flag.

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

**Purpose**: Validates API key credentials for passthrough endpoints to external APIs.

**Applies to**: Endpoints that forward requests to external services (e.g., GC Notify).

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

### Service-to-Service Endpoint
```
@UseGuards(NotifyServiceGuard)
async serviceNotification() { }
```
Validates: JWT (no signature check) → tenant authorization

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

## Authentication Token Flow

### Frontend Authentication (User Login)
1. User logs in via Keycloak FRONTEND_KEYCLOAK_ISSUER realm
2. Receives JWT with `iss`, `sub`, `azp`, `idir_user_guid` claims
3. Frontend includes JWT in Authorization Bearer header and `x-tenant-id` in header
4. NotifyFrontendRoleGuard validates JWT signature, tenant access, and CSTAR roles

### Service-to-Service Authentication (Kong Gateway)
1. Backend service requests token from Kong OAuth2 with client credentials
2. Kong contacts API_GATEWAY_KEYCLOAK_ISSUER realm
3. Kong receives JWT with `iss`, `azp` (client ID) claims
4. Kong adds JWT to Authorization Bearer header and `x-tenant-id` in header
5. NotifyServiceGuard validates JWT issuer and client authorization to tenant

---

## Configuration Requirements

Guards require the following environment variables:

- `AUTH_NOTIFY_CLIENT_ID`: Client ID for frontend Keycloak (used by NotifyFrontendRoleGuard)
- `AUTH_FRONTEND_KEYCLOAK_ISSUER`: Frontend realm issuer URL
- `AUTH_KEYCLOAK_CLIENT_ID`: Generic client ID (used by NotifyAdminGuard)
- `AUTH_JWT_ISSUER`: JWT issuer (validation in some guards)
- `AUTH_API_GATEWAY_KEYCLOAK_ISSUER`: API gateway realm issuer URL (used by NotifyServiceGuard)
- `AUTH_JWKS_URI`: JWKS endpoint for JWT signature validation

---

## Common Errors and Debugging

| Error | Cause | Solution |
|-------|-------|----------|
| 401 Unauthorized | Missing/invalid JWT | Check Authorization Bearer header has valid token from Keycloak |
| 403 Forbidden | Client ID mismatch | Verify `azp` claim in JWT matches configured NOTIFY_CLIENT_ID |
| 403 Forbidden | User not in CSTAR | Verify user is assigned to tenant in CSTAR system |
| 400 Bad Request | Missing x-tenant-id | Add `x-tenant-id` header to request |
| 403 Forbidden | Feature disabled | Enable feature flag in database for tenant or globally |

---

## Decorator Reference

- `@Public()`: Marks route as publicly accessible (no auth needed)
- `@UseGuards(Guard)`: Applies guard(s) to route
- `@Roles('ROLE_NAME')`: Specifies required role(s) for guard validation
- `@FeatureFlag('FLAG_NAME')`: Specifies feature flag to check with FeatureFlagGuard
