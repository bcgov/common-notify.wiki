# Backend Guards Overview

This document describes all authentication, authorization, and cross-cutting concern guards used in
the Notify backend API. Guards are NestJS middleware components that determine whether a request can
proceed to its handler.

## Guard Architecture

The backend uses a layered guard approach:

1. **Authentication Guards** - Verify the request is from a valid principal (user, service client,
   or API key)
2. **Tenant Context Guards** - Extract and validate tenant information
3. **Authorization Guards** - Verify the principal has required permissions
4. **Feature Guards** - Enable/disable endpoints based on feature flags

## Quick Reference

| Guard                        | Location         | Purpose                                 | Auth Type       | When to Use                              |
| ---------------------------- | ---------------- | --------------------------------------- | --------------- | ---------------------------------------- |
| `AuthGuard`                  | `common/guards/` | Validates JWT + extracts tenant context | Keycloak JWT    | Frontend endpoints (multi-tenant)        |
| `SSORoleGuard`               | `common/guards/` | JWT validation + Keycloak role check    | Keycloak JWT    | Admin endpoints (SSO roles)              |
| `CstarRoleGuard`             | `common/guards/` | CSTAR API-based role validation         | CSTAR API       | Frontend/service endpoints (CSTAR roles) |
| `ApiKeyGuard`                | `common/guards/` | Validates API Key format                | API Key         | Service-to-service requests              |
| `FeatureFlagGuard`           | `common/guards/` | Tenant/global feature flags             | Feature flag DB | Conditional endpoint access              |
| `SmsChannelFeatureFlagGuard` | `common/guards/` | SMS-specific feature flag               | Feature flag DB | SMS channel endpoints                    |

## Detailed Guard Descriptions

### AuthGuard

**Location:** `backend/src/common/guards/auth.guard.ts`

**Purpose:** Validates JWT token from Keycloak AND extracts/validates tenant context. This is the
primary authentication guard for multi-tenant endpoints.

**How it works:**

1. **JWT Path (Frontend Users & Service Clients):**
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

### SuperAdminGuard

**Location:** `backend/src/common/guards/super-admin.guard.ts`

**Purpose:** Combined guard for super-admin endpoints. Validates JWT from Keycloak AND checks
required super-admin roles in a single guard. **Tenant-agnostic (doesn't check tenant context).**

**How it works:**

1. Extends `AuthJwtGuard` to validate JWT signature and expiration
2. Extracts `role_names` claim from JWT
3. Checks JWT `role_names` claim against required roles from `@Roles()` decorator
4. Throws `ForbiddenException` if user lacks required role

**JWT Claims Required:**

---

### SSORoleGuard

**Location:** `backend/src/common/guards/sso-role.guard.ts`

**Purpose:** Combined guard for admin endpoints. Validates JWT from Keycloak AND checks required
SSO/admin roles. **Tenant-agnostic (doesn't check tenant context).**

**How it works:**

1. Extends `AuthJwtGuard` to validate JWT signature and expiration
2. Extracts roles from JWT claims (`role_names`, `realm_access.roles`, or `client_roles`)
3. Checks JWT roles against required roles from `@Roles()` decorator
4. Throws `ForbiddenException` if user lacks required role

**Supported Enums:**

- `SsoRole.NOTIFY_ADMIN` - Admin role for notify service
- `SsoRole.NOTIFY_USER` - User role for notify service

**Security Features:**

- ✅ Validates JWT signature against Keycloak issuer
- ✅ Checks JWT expiration
- ✅ Enforces role-based access control
- ✅ Checks multiple JWT role claim types for flexibility

**Usage Example:**

```typescript
@Post('api/admin/tenants')
@UseGuards(SSORoleGuard)
@Roles(SsoRole.NOTIFY_ADMIN)
createTenant(@Body() dto: CreateTenantDto) { }
```

**When to Use:**

- Admin endpoints (creating tenants, managing users, etc.)
- Super-admin endpoints that require role validation
- Tenant-agnostic administrative operations
- Any endpoint that needs Keycloak role-based access control

**Important:** SSORoleGuard is **separate from and independent of** `CstarRoleGuard`:

- `SSORoleGuard` = JWT-based admin checks (tenant-agnostic, from Keycloak JWT)
- `CstarRoleGuard` = CSTAR API-based tenant-specific checks (service client roles)

---

### ApiKeyGuard

**Location:** `backend/src/common/guards/api-key.guard.ts`

**Purpose:** Validates API Key format for service-to-service authentication.

**How it works:**

- Extracts `ApiKey-v1` header
- Validates format is present
- Allows or rejects based on key validity

**Usage Example:**

```typescript
@Post('api/gcnotify/v2/send')
@UseGuards(ApiKeyGuard)
sendNotification() { }
```

---

### CstarRoleGuard

**Location:** `backend/src/common/guards/cstar-role.guard.ts`

**Purpose:** Validates user has required CSTAR roles for tenant-specific authorization. **Always
calls CSTAR API** to prevent token spoofing.

**How it works:**

1. Extracts required roles from `@Roles()` decorator metadata
2. Extracts user ID from JWT claims (checks: `sub`, `idir_user_guid`, `user_guid`, `id`)
3. Calls `CstarApiClient.getUserRoles(tenantId, userId)` to fetch authoritative roles
4. Verifies user has at least one required role
5. Returns `403 Forbidden` if user lacks role

**Supported Enums:**

- `CstarRole.SERVICE_USER` - Frontend service user role (TMS.SERVICE_USER)
- `CstarRole.TENANT_OWNER` - Frontend tenant owner role (TMS.TENANT_OWNER)
- `CstarRole.USER_ADMIN` - User admin role (TMS.USER_ADMIN)

**CSTAR API Integration:**

- Endpoint: `GET /api/v1/tenants/{tenantId}/ssousers/{userId}/roles`
- Response: `{ data: { roles: [{ id, name, description, ... }] } }`
- Extracts role names: `.map(role => role.name)`

**Security Model:**

- **Always re-validates** against CSTAR API (source of truth)
- Prevents attackers from using old/revoked JWT tokens
- Prevents frontend from claiming false roles
- Requires AuthGuard to be applied first (to populate request.tenant)

**Error Responses:**

- `401 Unauthorized` - User authentication failed or credentials invalid
- `403 Forbidden` - User lacks required roles for this tenant
- `404` - User not found in CSTAR
- `500` - CSTAR API error

**Usage Example (Frontend):**

```typescript
@Patch('api/v1/frontend/notifysimple/:notificationId')
@UseGuards(AuthGuard, CstarRoleGuard)
@Roles(CstarRole.TENANT_OWNER)
async cancelOrRescheduleNotification(
  @Req() req: Request,
  @Param('notificationId') id: string,
) {
  const tenant = (req as any).tenant // Attached by AuthGuard
  return this.service.cancel(tenant.id, id)
}
```

**Usage Example (Service Client):**

```typescript
@Post('api/v1/notifysimple')
@UseGuards(AuthGuard, CstarRoleGuard)
@Roles(CstarRole.SERVICE_USER)
async simpleSend(
  @Req() req: Request,
  @Body() request: NotifySimpleRequest,
) {
  const tenant = (req as any).tenant // Attached by AuthGuard
  return this.service.send(tenant.id, request)
}
```

**When to Use:**

- Frontend endpoints (with @Roles(CstarRole.SERVICE_USER) or @Roles(CstarRole.TENANT_OWNER))
- Service client endpoints that need CSTAR role validation
- Any endpoint that needs tenant-specific role checks

**Important:** CstarRoleGuard is **separate from and independent of** `SSORoleGuard`:

- `CstarRoleGuard` = CSTAR API-based checks (tenant-specific, service/frontend clients)
- `SSORoleGuard` = JWT-based admin checks (tenant-agnostic, Keycloak roles)

---

### FeatureFlagGuard

**Location:** `backend/src/common/guards/feature-flag.guard.ts`

**Purpose:** Enables/disables endpoints based on feature flag configuration (tenant-specific or
global).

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

**Purpose:** Conditional feature flag check for SMS channel endpoints. Only validates flag if SMS
channel is present in request payload.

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

### Tenant Context Access

When using `AuthGuard`, the validated tenant entity is automatically attached to the request object
by the guard:

```typescript
const tenant = (req as any).tenant as Tenant
```

This contains the full `Tenant` entity with all properties (id, externalId, name, etc.) that was
looked up and validated by `AuthGuard`. Controllers should access the tenant directly from the
request rather than using parameter decorators.

### Tenant-Aware + CSTAR Role-Based (Frontend/Service Clients)

```typescript
@Put('api/v1/frontend/templates/:id')
@UseGuards(AuthGuard, CstarRoleGuard)
@Roles(CstarRole.SERVICE_USER)
updateTemplate() { }
```

### Super-Admin Endpoints (Tenant-Agnostic, Keycloak Roles)

```typescript
@Post('api/v1/admin/tenants')
@UseGuards(SSORoleGuard)
@Roles(SsoRole.NOTIFY_ADMIN)
createTenant() { }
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
│ 1. Choose Auth Guard                 │
│    ├─ SSORoleGuard (JWT + role)      │
│    │  (Admin, tenant-agnostic)       │
│    │  Validates JWT & Keycloak roles │
│    │                                  │
│    └─ AuthGuard (JWT + tenant)       │
│       (Frontend/Service)             │
│       Validates JWT & tenant access  │
│    Throw 401 if auth fails           │
└──────────────────────┬───────────────┘
                       │
                       ▼
   ┌───────────────────────────────────────┐
   │ 2. Role-Based Guard (Optional)        │
   │    (if tenant-specific roles needed)  │
   │                                       │
   │    └─ CstarRoleGuard (CSTAR API)      │
   │       (Frontend/Service clients)      │
   │       (Always re-validates via API)   │
   │       Throw 403 if unauthorized       │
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

    expect(() => guard.canActivate(mockExecutionContext)).rejects.toThrow(ForbiddenException)
  })
})
```

---

## Security Best Practices

1. **Use AuthGuard for multi-tenant endpoints** - Validates JWT and extracts tenant context
2. **Use SSORoleGuard for super-admin endpoints** - Combined JWT + role validation in single guard
3. **Use CstarRoleGuard for tenant-specific role checks** - Validates against CSTAR API, not just
   JWT
4. **Don't Trust X-Tenant-ID** - AuthGuard validates it against CSTAR for frontend users
5. **Test Guard Combinations** - Ensure guards work together in correct order
6. **Log Authorization Decisions** - All guards log access attempts for audit trails

---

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

**Issue: AuthGuard not attaching tenant**

- Verify endpoint uses `@UseGuards(AuthGuard)`
- Check `X-Tenant-ID` header format (should be CSTAR tenant GUID)
- Confirm tenant exists in database and has correct `external_id`
- Verify Kong headers are properly formatted (if Kong authenticated)

**Issue: CstarRoleGuard always returns 403**

- Verify CSTAR API URL is correct (check environment: dev/test/prod)
- Confirm user exists in CSTAR for this tenant
- Check CSTAR API authentication (Bearer token)
- Verify role names match exactly (case-sensitive)
