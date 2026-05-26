# Backend Guards Overview

This document describes all authentication, authorization, and cross-cutting concern guards used in the Notify backend API. Guards are NestJS middleware components that determine whether a request can proceed to its handler.

## Guard Architecture

The backend uses a layered guard approach:
1. **Authentication Guards** - Verify the request is from a valid principal (user, service client, or API key)
2. **Tenant Context Guards** - Extract and validate tenant information
3. **Authorization Guards** - Verify the principal has required permissions
4. **Feature Guards** - Enable/disable endpoints based on feature flags

## Quick Reference

| Guard | Location | Purpose | Auth Type | When to Use |
|-------|----------|---------|-----------|------------|
| `AuthGuard` | `common/guards/` | Validates JWT + extracts tenant context | Keycloak + tenant context | Most endpoints (JWT + multi-tenant) |
| `AuthJwtGuard` | `auth/guards/` | Validates Keycloak JWT only | Keycloak | Super-admin endpoints (JWT only) |
| `ApiKeyGuard` | `common/guards/` | Validates API Key format | API Key | Service-to-service requests |
| `SSORoleGuard` | `common/guards/` | SSO role validation (JWT role_names) | Keycloak JWT | Super-admin role checks |
| `CstarRoleGuard` | `common/guards/` | CSTAR-based role validation | CSTAR API | Tenant-specific role checks |
| `FeatureFlagGuard` | `common/guards/` | Tenant/global feature flags | Feature flag service | Conditional endpoint access |
| `SmsChannelFeatureFlagGuard` | `common/guards/` | SMS-specific feature flag | Feature flag service | SMS channel endpoints |

## Detailed Guard Descriptions

### AuthGuard

**Location:** `backend/src/common/guards/auth.guard.ts`

**Purpose:** Validates JWT token from Keycloak AND extracts/validates tenant context. This is the primary authentication guard for multi-tenant endpoints.

**How it works:**

1. **Kong Path (Service Clients):**
   - Detects Kong headers: `X-Consumer-Username`, `X-Consumer-ID`, `X-Credential-ID`
   - Resolves Kong consumer to client
   - Validates client has active `ClientTenantMapping`
   - Requires `X-Tenant-ID` header (explicit tenant selection)
   - Validates client has access to requested tenant

2. **JWT Path (Frontend Users & Service Clients):**
   - Extracts Bearer token from `Authorization` header
   - Validates JWT signature, issuer, and expiration
   - Extracts `sub` claim (user/client ID) and `azp` claim (authorized party for service clients)
   - If `X-Tenant-ID` present:
     - Looks up tenant by CSTAR external ID
     - If service client (azp === sub): Validates `ClientTenantMapping` is active
     - If regular user: Calls CSTAR API to verify user has access to tenant
   - If no `X-Tenant-ID` and `azp` present: Uses `ClientTenantMapping` to find accessible tenants
   - If no `X-Tenant-ID` and no `azp`: Looks up user by `sub` claim

**Attaches to Request:**
- `request.tenant` - The validated tenant entity
- `request.userGuid` - The authenticated user or client ID
- `request.accessibleTenants` - Array of accessible tenant IDs (if multiple)
- `request.clientId` - Kong client ID or JWT `azp` claim
- `request.kongUsername` - Kong `X-Consumer-Username` (if Kong authenticated)

**Security Features:**
- ✅ Validates JWT signature against Keycloak issuer
- ✅ Prevents X-Tenant-ID spoofing for frontend users (CSTAR API validation)
- ✅ Validates service client mappings
- ✅ Checks JWT expiration

**Usage Example:**
```typescript
@Get('api/messages')
@UseGuards(AuthGuard)
getMessages(@Req() request: Request) {
  const tenantId = request.tenant.id
}
```

---

### AuthJwtGuard

**Location:** `backend/src/auth/guards/auth.jwt-guard.ts`

**Purpose:** Validates JWT token from Keycloak only. **Used only for super-admin endpoints that don't need tenant context.**

**How it works:**
- Extends NestJS's `AuthGuard('jwt')`
- Extracts Bearer token from `Authorization` header
- Validates JWT signature and expiration using Keycloak issuer
- Throws `UnauthorizedException` if validation fails

**JWT Claims Available:**
- `sub` - User/client ID (IDIR user GUID for humans, client ID for service clients)
- `azp` - Authorized party (client_id for service clients)
- `idir_user_guid` - IDIR user identifier
- `idir_username` - IDIR username
- `role_names` - Array of role names (for legacy super-admin role check)

**Usage Example:**
```typescript
@Delete('api/admin/users/:id')
@UseGuards(AuthJwtGuard, RoleGuard)
@Role('SUPER_ADMIN')
deleteUser() { }
```

**When to Use:**
- Only for super-admin endpoints that don't require tenant context
- Always pair with `SSORoleGuard` to enforce super-admin requirement
- NOT for regular tenant-aware endpoints (use `AuthGuard` instead)

### ApiKeyGuard

**Location:** `backend/src/common/guards/api-key.guard.ts`

**Purpose:** Validates API Key format for service-to-service authentication.

**How it works:**
- Extracts `ApiKey-v1` header
- Validates format is present (validation logic delegates to auth middleware)
- Allows or rejects based on key validity

**Current Status:** Format validation only (actual key validation handled elsewhere)

**Usage Example:**
```typescript
@Post('api/send-notification')
@UseGuards(ApiKeyGuard)
sendNotification() { }
```

---

### SSORoleGuard

**Location:** `backend/src/common/guards/role.guard.ts`

**Purpose:** Validates super-admin roles from Keycloak JWT. Checks the `role_names` claim against required roles. **For super-admin users only, tenant-agnostic.**

**How it works:**
1. Extracts required roles from `@Roles()` decorator metadata
2. Checks JWT `role_names` claim for match
3. Throws `ForbiddenException` if user lacks required role

**JWT Claim:**
- `role_names[]` - Array of assigned roles from Keycloak (e.g., `["SUPER_ADMIN"]`)

**Important:** This is **separate from and independent of** `CstarRoleGuard`. Both systems exist:
- `SSORoleGuard` = JWT-based super-admin checks (tenant-agnostic, from Keycloak)
- `CstarRoleGuard` = New CSTAR-based tenant-specific role checks

**Usage Example:**
```typescript
@Delete('api/admin/users/:id')
@UseGuards(AuthJwtGuard, SSORoleGuard)
@Roles(Role.SUPER_ADMIN)
deleteUser(@Param('id') userId: string) { }
```

---

### CstarRoleGuard

**Location:** `backend/src/common/guards/cstar-role.guard.ts`

**Purpose:** Validates user has required CSTAR roles for tenant-specific authorization. **Always calls CSTAR API** to prevent token spoofing.

**How it works:**
1. Extracts required roles from `@CstarRole()` decorator metadata
2. Extracts user ID from JWT claims (checks multiple claim names: `sub`, `idir_user_guid`, `user_guid`, `id`)
3. Calls `CstarApiClient.getUserRoles(tenantId, userId)` to fetch authoritative roles
4. Verifies user has at least one required role
5. Returns `403 Forbidden` if user lacks role

**CSTAR API Integration:**
- Endpoint: `GET /api/v1/tenants/{tenantId}/ssousers/{userId}/roles`
- Response: `{ data: { roles: [{ id, name, description, ... }] } }`
- Extracts role names: `.map(role => role.name)`

**Security Model:**
- **Always re-validates** against CSTAR API (source of truth)
- Prevents attackers from using old/revoked JWT tokens
- Prevents frontend from claiming false roles

**Error Responses:**
- `401 Unauthorized` - User authentication failed or credentials invalid
- `403 Forbidden` - User lacks required roles for this tenant
- `404` - User not found in CSTAR
- `500` - CSTAR API error

**Usage Example:**
```typescript
@Put('api/messages/:id/status')
@UseGuards(AuthJwtGuard, TenantGuard, CstarRoleGuard)
@CstarRole('TMS.SERVICE_USER', 'TMS.ADMIN')
updateMessageStatus(@Param('id') messageId: string) { }
```

**Role Parameters:** Use multiple roles for OR logic (user needs any one)

---

### FeatureFlagGuard

**Location:** `backend/src/common/guards/feature-flag.guard.ts`

**Purpose:** Enables/disables endpoints based on feature flag configuration (tenant-specific or global).

**How it works:**
1. Extracts feature flag name from `@FeatureFlag()` decorator
2. Queries feature flag service for tenant (or global if no tenant)
3. Returns `403 Forbidden` if flag disabled

**Usage Example:**
```typescript
@Post('api/notifications/inline-attachments')
@UseGuards(AuthJwtGuard, TenantGuard, FeatureFlagGuard)
@FeatureFlag('INLINE_ATTACHMENTS')
sendWithAttachments() { }
```

---

### SmsChannelFeatureFlagGuard

**Location:** `backend/src/common/guards/sms-channel-feature-flag.guard.ts`

**Purpose:** Conditional feature flag check for SMS channel endpoints. Only validates flag if SMS channel is present in request payload.

**How it works:**
1. Checks if request includes SMS channel in payload
2. If SMS channel present, validates `SMS_CHANNEL` feature flag
3. If no SMS channel, allows request through (no SMS check needed)

**Usage Example:**
```typescript
@Post('api/send')
@UseGuards(AuthJwtGuard, TenantGuard, SmsChannelFeatureFlagGuard)
send(@Body() sendRequest: SendNotificationRequest) { }
```

---

## Common Guard Combinations

### Public Endpoints (No Auth)
```typescript
@Get('api/health')
health() { }
```

### Tenant-Aware User Endpoints
```typescript
@Get('api/messages')
@UseGuards(AuthGuard)
getMessages() { }
```

### Tenant-Aware + Role-Based
```typescript
@Put('api/messages/:id')
@UseGuards(AuthGuard, CstarRoleGuard)
@CstarRole('TMS.ADMIN')
updateMessage() { }
```

### Super-Admin Endpoints (Tenant-Agnostic)
```typescript
@Delete('api/admin/users/:id')
@UseGuards(AuthJwtGuard, SSORoleGuard)
@Roles(Role.SUPER_ADMIN)
deleteUser() { }
```

### Feature Flag Gated
```typescript
@Post('api/notifications/beta-feature')
@UseGuards(AuthGuard, FeatureFlagGuard)
@FeatureFlag('BETA_FEATURE')
betaFeature() { }
```

---

## Authorization Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ Incoming Request                                            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────┐
│ 1. AuthGuard (Combined)              │
│    ├─ Validate JWT or Kong headers   │
│    ├─ Extract tenant context         │
│    ├─ Validate user-tenant (CSTAR)   │
│    └─ Attach request.tenant          │
│    Throw 401 if auth fails           │
└──────────────────────┬───────────────┘
                       │
                       ▼
   ┌───────────────────────────────────────┐
   │ 2. Role-Based Guard (Choose One)      │
   │                                       │
   │ ├─ SSORoleGuard (JWT role_names)      │
   │ │  (Super-admin, tenant-agnostic)     │
   │ │  Throw 403 if unauthorized          │
   │ │                                     │
   │ └─ CstarRoleGuard (CSTAR API)         │
   │    (Tenant-specific)                  │
   │    (Always re-validates)              │
   │    Throw 403 if unauthorized          │
   └──────────────────────┬────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────┐
   │ 3. Feature Flag Guards               │
   │    (Optional, if decorated)          │
   │    Throw 403 if disabled             │
   └──────────────────────┬───────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────┐
   │ ✓ Request Handler                    │
   │   (All guards passed)                │
   └──────────────────────────────────────┘
```

---

## Testing Guards

### Unit Test Pattern

```typescript
describe('CstarRoleGuard', () => {
  let guard: CstarRoleGuard
  let cstarApiClient: CstarApiClient

  beforeEach(() => {
    // Mock CstarApiClient
    cstarApiClient = {
      getUserRoles: jest.fn(),
    } as any
    guard = new CstarRoleGuard(cstarApiClient, reflector)
  })

  it('should allow request if user has role', async () => {
    jest.spyOn(cstarApiClient, 'getUserRoles').mockResolvedValue(['TMS.ADMIN'])
    
    const result = await guard.canActivate(mockExecutionContext)
    expect(result).toBe(true)
  })

  it('should throw 403 if user lacks role', async () => {
    jest.spyOn(cstarApiClient, 'getUserRoles').mockResolvedValue(['TMS.USER'])
    
    expect(() => guard.canActivate(mockExecutionContext)).rejects
      .toThrow(ForbiddenException)
  })
})
```

---

## Security Best Practices

1. **Use AuthGuard for multi-tenant endpoints** - Validates JWT and extracts tenant context
2. **Use AuthJwtGuard + SSORoleGuard only for super-admin endpoints** - Tenant-agnostic super admin validation
3. **Use CstarRoleGuard for role-based endpoints** - Validates against CSTAR API, not just JWT
4. **Don't Trust X-Tenant-ID** - AuthGuard validates it against CSTAR for frontend users
5. **Test Guard Combinations** - Ensure guards work together in correct order
6. **Log Authorization Decisions** - All guards log access attempts for audit trails
