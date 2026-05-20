# Feature Flags

## Overview

Feature flags enable dynamic control of features without redeployment. This system allows administrators to enable/disable features globally or for specific tenants, providing a safe way to roll out new functionality.

### Key Capabilities

- **Global Toggles**: Enable/disable features for all tenants
- **Tenant Overrides**: Enable/disable features for specific tenants, overriding global settings
- **Tenant-Aware**: Automatically reads tenant ID from request headers
- **Safe Defaults**: Features default to disabled; errors also result in disabled state

## Architecture

### Components

#### 1. Feature Flag Enum (`src/enum/feature-flag-code.enum.ts`)

Defines all valid feature flag codes in the system:

```typescript
export enum FeatureFlagCode {
  SMS_NOTIFICATIONS = 'sms_notifications',
  SSE_NOTIFICATIONS = 'sse_notifications',
}
```

**When to update:** Add new codes here before using them in decorators.

#### 2. Feature Flag Guard (`src/common/guards/feature-flag.guard.ts`)

NestJS guard that enforces feature flag checks on protected endpoints:

- Reads metadata from `@FeatureFlag()` decorator
- Extracts tenant ID from `x-tenant-id` header or `request.tenant`
- Queries database via `FeatureFlagService.isEnabled()`
- Returns 403 Forbidden if feature is disabled
- Implements safe defaults (denies access on errors)

#### 3. Feature Flag Service (`src/api/feature-flag/feature-flag.service.ts`)

Business logic for feature flag resolution:

```typescript
/**
 * Resolution strategy:
 * 1. If tenantId provided: check tenant-specific override
 * 2. If override not found: check global flag (tenantId = NULL)
 * 3. If neither found: return false (default disabled)
 */
async isEnabled(code: string, tenantId?: string): Promise<boolean>
```

## Usage

### Basic Setup

#### 1. Import dependencies in your controller

```typescript
import { Controller, Post, UseGuards } from '@nestjs/common'
import { JwtAuthGuard } from '@/common/guards/jwt.guard'
import { TenantGuard } from '@/common/guards/tenant.guard'
import { FeatureFlagGuard } from '@/common/guards/feature-flag.guard'
import { FeatureFlag } from '@/common/decorators/feature-flag.decorator'
import { FeatureFlagCode } from '@/enum/feature-flag-code.enum'
import { GetTenant } from '@/common/decorators/get-tenant.decorator'
import { Tenant } from '@/api/admin/tenants/entities/tenant.entity'
```

#### 2. Apply guards to controller

```typescript
@Controller('notification')
@UseGuards(JwtAuthGuard, TenantGuard, FeatureFlagGuard)
export class NotificationController {
  // routes here
}
```

**Guard Order Matters:**
- `JwtAuthGuard` - Authenticates user/client
- `TenantGuard` - Resolves tenant information
- `FeatureFlagGuard` - Checks feature flags

#### 3. Apply decorator to routes

```typescript
@Post('send')
@FeatureFlag(FeatureFlagCode.SMS_NOTIFICATIONS)
async sendSms(@GetTenant() tenant: Tenant) {
  // This endpoint is only accessible if SMS_NOTIFICATIONS is enabled
  // for the tenant (or globally if no tenant override exists)
}
```

### How It Works

1. **Request arrives** with authentication headers and `x-tenant-id` header
2. **JwtAuthGuard** validates JWT token
3. **TenantGuard** extracts tenant ID from Kong headers or request headers
4. **FeatureFlagGuard** (if route has `@FeatureFlag()` decorator):
   - Reads feature flag code from decorator metadata
   - Gets tenant ID from request context
   - Calls `featureFlagService.isEnabled(code, tenantId)`
   - Returns 403 Forbidden if disabled
   - Allows request to proceed if enabled

### Feature Flag Resolution

The guard checks flags in this order:

```
┌─ Is tenantId provided?
│  ├─ YES → Check for tenant-specific override
│  │        ├─ Found → Return enabled status
│  │        └─ Not found → Continue
│  └─ NO → Continue
│
├─ Check global flag (tenantId = NULL)
│  ├─ Found → Return enabled status
│  └─ Not found → Default to false
```

**Example:**

```
Feature Code: SMS_NOTIFICATIONS
Tenant ID: acme-corp-uuid

Database State:
  • Global SMS_NOTIFICATIONS: disabled (false)
  • Tenant acme-corp SMS_NOTIFICATIONS: enabled (true)

Result: Feature is ENABLED (tenant override takes precedence)
```

## Admin Interface

### Managing Feature Flags

1. **Navigate to** Admin → Feature Flag Administration
2. **View all flags** - Global and tenant-specific overrides in one table
3. **Toggle status** - Use checkbox to enable/disable
4. **View tenant scope** - Click on "Tenant: abc123..." to see all overrides for that tenant
5. **Create new flag** - Add new global or tenant-specific overrides

### Creating a New Feature Flag

1. **Add to database** - Insert row in `feature_flag_code` table:
   ```sql
   INSERT INTO notify.feature_flag_code (code, display_name, description)
   VALUES ('new_feature', 'New Feature', 'Description of the feature');
   ```

2. **Add to enum** - Update `FeatureFlagCode` enum:
   ```typescript
   export enum FeatureFlagCode {
     NEW_FEATURE = 'new_feature',
     // ... other codes
   }
   ```

3. **Use in code** - Apply decorator to endpoints:
   ```typescript
   @Post('new-endpoint')
   @FeatureFlag(FeatureFlagCode.NEW_FEATURE)
   async newEndpoint(@GetTenant() tenant: Tenant) { ... }
   ```

4. **Create feature flag** - Use admin UI to create:
   - Global flag (leave tenant empty) - applies to all tenants by default
   - Tenant overrides - enable/disable for specific tenants

## Error Handling

### What happens if a feature is disabled?

**Client receives:**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "message": "Feature \"sms_notifications\" is not enabled for your tenant",
  "error": "Forbidden",
  "statusCode": 403
}
```

### What happens on database errors?

The guard implements safe defaults:
- Logs the error
- Denies access (returns 403 Forbidden)
- Returns generic "Unable to verify feature flag status" message

This prevents accidentally enabling features during outages.
