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
| `AuthJwtGuard` | `auth/guards/` | Validates Keycloak JWT | Keycloak | Endpoints requiring JWT authentication |
| `ApiKeyGuard` | `common/guards/` | Validates API Key format | API Key | Service-to-service requests |
| `TenantGuard` | `common/guards/` | Extracts/validates tenant context | Both | Most endpoints (multi-tenant) |
| `RoleGuard` | `auth/guards/` | Legacy super-admin role check | JWT role_names claim | Super-admin only endpoints |
| `CstarRoleGuard` | `common/guards/` | CSTAR-based role validation | CSTAR API | Tenant-specific role checks |
| `FeatureFlagGuard` | `common/guards/` | Tenant/global feature flags | Feature flag service | Conditional endpoint access |
| `SmsChannelFeatureFlagGuard` | `common/guards/` | SMS-specific feature flag | Feature flag service | SMS channel endpoints |

## Detailed Guard Descriptions

### AuthJwtGuard

**Purpose:** Validates that requests include a valid JWT token from Keycloak.

**How it works:**
- Extracts Bearer token from `Authorization` header
- Validates JWT signature and expiration
- Throws `UnauthorizedException` if validation fails

**JWT Claims Available:**
- `sub` - User/client ID (IDIR user GUID for humans, client ID for service clients)
- `azp` - Authorized party (client_id for service clients)
- `idir_user_guid` - IDIR user identifier
- `idir_username` - IDIR username
- `role_names` - Array of role names (for legacy super-admin role check)

**Usage Example:**
```typescript
@Controller('api/notifications')
@UseGuards(AuthJwtGuard)
export class NotificationController {
  @Get()
  getNotifications() { }
}
```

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

### TenantGuard

**Location:** `backend/src/common/guards/tenant.guard.ts`

**Purpose:** Extracts and validates tenant context from request headers. Supports two authentication paths: Kong (service clients) and JWT (frontend users).

**How it works:**

**Kong Path (Service Clients):**
1. Detects Kong headers: `X-Consumer-Username`, `X-Consumer-ID`, `X-Credential-ID`
2. Resolves Kong consumer to service client
3. Looks up client's accessible tenants via `ClientTenantMappingService`
4. Uses `X-Tenant-ID` header if present, otherwise first accessible tenant
5. Verifies mapping is active

**JWT Path (Frontend Users):**
1. Detects `Authorization: Bearer <JWT>` header
2. Extracts user GUID from JWT `sub` claim
3. If `X-Tenant-ID` present:
   - Looks up tenant by CSTAR external ID
   - **If service client (azp === sub):** Verifies `ClientTenantMapping` is active
   - **If regular user (azp !== sub):** Calls CSTAR API to verify user has access to tenant (prevents X-Tenant-ID spoofing)
4. If no `X-Tenant-ID`, uses `azp` (client credentials flow) for `ClientTenantMapping` lookup

**Attaches to Request:**
- `request.tenant` - The validated tenant entity
- `request.userGuid` - The authenticated user or client ID
- `request.accessibleTenants` - Array of accessible tenant IDs

**Security Notes:**
- Frontend users **cannot spoof** tenant access via X-Tenant-ID (validated against CSTAR)
- Service clients require active `ClientTenantMapping`
- All requests result in a tenant context (no multi-tenant ambiguity)

**Usage Example:**
```typescript
@Get('api/messages')
@UseGuards(AuthJwtGuard, TenantGuard)
getMessages(@Req() request: Request) {
  const tenantId = request.tenant.id
}
```

### RoleGuard

**Location:** `backend/src/auth/guards/role.guard.ts`

**Purpose:** Legacy super-admin authorization check based on JWT `role_names` claim. **For super-admin users only, tenant-agnostic.**

**How it works:**
1. Extracts required roles from `@Role()` decorator metadata
2. Checks JWT `role_names` claim for match
3. Throws `ForbiddenException` if user lacks required role

**JWT Claim:**
- `role_names[]` - Array of assigned roles (e.g., `["SUPER_ADMIN"]`)

**Important:** This is **separate from and independent of** `CstarRoleGuard`. Both systems exist:
- `RoleGuard` = Legacy JWT-based super-admin checks (tenant-agnostic)
- `CstarRoleGuard` = New CSTAR-based tenant-specific role checks

**Usage Example:**
```typescript
@Delete('api/admin/users/:id')
@UseGuards(AuthJwtGuard, RoleGuard)
@Role('SUPER_ADMIN')
deleteUser(@Param('id') userId: string) { }
```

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

## Common Guard Combinations

### Public Endpoints (No Auth)
```typescript
@Get('api/health')
health() { }
```

### Tenant-Aware User Endpoints
```typescript
@Get('api/messages')
@UseGuards(AuthJwtGuard, TenantGuard)
getMessages() { }
```

### Tenant-Aware + Role-Based
```typescript
@Put('api/messages/:id')
@UseGuards(AuthJwtGuard, TenantGuard, CstarRoleGuard)
@CstarRole('TMS.ADMIN')
updateMessage() { }
```

### Super-Admin Endpoints (Tenant-Agnostic)
```typescript
@Delete('api/admin/users/:id')
@UseGuards(AuthJwtGuard, RoleGuard)
@Role('SUPER_ADMIN')
deleteUser() { }
```

### Feature Flag Gated
```typescript
@Post('api/notifications/beta-feature')
@UseGuards(AuthJwtGuard, TenantGuard, FeatureFlagGuard)
@FeatureFlag('BETA_FEATURE')
betaFeature() { }
```

## Authorization Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ Incoming Request                                            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ 1. AuthJwtGuard              │
          │    Validate JWT signature    │
          │    Throw 401 if invalid      │
          └──────────────┬───────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ 2. TenantGuard               │
          │    Extract tenant context    │
          │    Validate user-tenant      │
          │    Attach request.tenant     │
          │    Throw 401 if spoofing     │
          └──────────────┬───────────────┘
                         │
                         ▼
       ┌─────────────────────────────────┐
       │ 3. Role-Based Guard (Choose One)│
       │                                 │
       │ ├─ RoleGuard (JWT role_names)   │
       │ │  (Super-admin, tenant-agnostic)
       │ │                               │
       │ └─ CstarRoleGuard (CSTAR API)   │
       │    (Tenant-specific)            │
       │    (Always re-validates)        │
       │    Throw 403 if unauthorized    │
       └──────────────┬────────────────────┘
                      │
                      ▼
       ┌──────────────────────────────┐
       │ 4. Feature Flag Guards       │
       │    (Optional, if decorated)  │
       │    Throw 403 if disabled     │
       └──────────────┬───────────────┘
                      │
                      ▼
       ┌──────────────────────────────┐
       │ ✓ Request Handler            │
       │   (All guards passed)        │
       └──────────────────────────────┘
```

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

## Security Best Practices

1. **Always Use TenantGuard** for multi-tenant endpoints - prevents cross-tenant data access
2. **Use CstarRoleGuard** for role-based endpoints - validates against CSTAR API, not just JWT
3. **Don't Trust X-Tenant-ID** - TenantGuard validates it against CSTAR for frontend users
4. **Both Role Systems Needed** - Keep both `RoleGuard` (super-admins) and `CstarRoleGuard` (tenant users)
5. **Test Guard Combinations** - Ensure guards work together in correct order
6. **Log Authorization Decisions** - All guards log access attempts for audit trails

## Troubleshooting

**Issue: "401 Unauthorized" on valid JWT**
- Verify JWT signature is valid
- Check JWT expiration time
- Confirm Keycloak issuer URL matches configuration

**Issue: "403 Forbidden" but user should have access**
- Verify user has role in CSTAR for selected tenant
- Check CSTAR API endpoint is accessible
- Confirm `X-Tenant-ID` header matches user's tenant access
- Check network/firewall rules for CSTAR connectivity

**Issue: TenantGuard not attaching tenant**
- Verify endpoint uses `@UseGuards(TenantGuard)`
- Check `X-Tenant-ID` header format (should be CSTAR tenant GUID)
- Confirm tenant exists in database and has correct `external_id`

**Issue: CstarRoleGuard always returns 403**
- Verify CSTAR API URL is correct (check environment: dev/test/prod)
- Confirm user exists in CSTAR for this tenant
- Check CSTAR API authentication (Bearer token)
- Verify role names match exactly (case-sensitive)
