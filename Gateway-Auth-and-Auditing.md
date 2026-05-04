# Authentication & Authorization

## Overview

Common Notify uses a multi-layered authentication approach supporting both service-to-service and user-facing authentication. This document explains the authentication architecture and how to properly extract and use user context.

## Authentication Architecture

### Kong API Gateway Layer

The Kong API Gateway acts as the first authentication point:

1. **Consumer Authentication** → Sets `x-consumer-username` header
2. **Route Policy Enforcement** → Different policies for different routes
3. **Header Injection** → Adds authenticated consumer info to headers

### Service Layer

NestJS guards validate and enforce authentication rules:

- **AuthJwtGuard** - Validates JWT tokens for service-to-service auth
- **TenantGuard** - Enforces tenant isolation using decorated decorators
- **JwtGuard** - Generic JWT validation

## Authentication Sources

### 1. Kong Consumer Header (Highest Priority)

Set by the API Gateway after successful authentication:

```
x-consumer-username: john.doe
```

**Use Case:** Service-to-service requests that have been authenticated by Kong

**How to Access:**
```typescript
const kongUsername = req.headers['x-consumer-username']
```

### 2. JWT Token Claims (Secondary)

From Bearer token in Authorization header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Extracted claims (in priority order):
1. `preferred_username` - Standard Keycloak claim
2. `email` - Email-based identifier
3. `name` - Full name if available
4. `sub` - Subject (ID), last resort

**Use Case:** Direct API calls from client applications

**How to Access:**
```typescript
const token = req.headers.authorization?.substring(7)
const payload = JSON.parse(Buffer.from(token.split('.')[1], 'base64').toString())
const user = payload.preferred_username || payload.email || payload.name
```

**Recommended:** Use `JwtUserExtractor.extractUser(req)` utility instead

### 3. Fallback (System User)

If neither Kong header nor JWT is available:

```
user = 'system'
```

**Use Case:** Administrative operations, batch jobs, internal service processes

## Guards and Decorators

### @UseGuards(AuthJwtGuard)

Validates JWT token format and expiration:

```typescript
@Controller('code-tables')
@UseGuards(AuthJwtGuard)
export class CodeTablesController {
  @Get()
  getAllCodeTables() { }
}
```

**What it checks:**
- Bearer token exists
- Token has valid signature
- Token is not expired

**What it doesn't check:**
- Which user made the request (see user extraction below)
- Tenant membership (see TenantGuard below)

### @UseGuards(TenantGuard)

Enforces tenant isolation:

```typescript
@Controller('templates')
@UseGuards(TenantGuard)
export class TemplatesController {
  @Get()
  findAll(@GetTenant() tenant: Tenant) { }
}
```

**What it checks:**
- JWT contains valid tenant claim
- Tenant exists in database
- User is permitted to access this tenant

**How to Access Tenant:**
```typescript
import { GetTenant } from '../../common/decorators/get-tenant.decorator'

@Get()
findAll(@GetTenant() tenant: Tenant) {
  // tenant.id is guaranteed to be valid
}
```

### @ApiBearerAuth()

API documentation decorator (OpenAPI/Swagger):

```typescript
@ApiBearerAuth()
export class MyController { }
```

**What it does:**
- Documents that the endpoint requires Bearer token authentication
- Enables testing in Swagger UI
- **Does NOT enforce authentication** (still need @UseGuards)

## User Context Extraction

### The Problem

User information lives in multiple places:
- Kong consumer header (service auth)
- JWT token claims (user auth)
- Need to track who initiated actions for auditing

### The Solution

Use the centralized `JwtUserExtractor` utility:

```typescript
import { JwtUserExtractor } from '../../common/utils/jwt-user-extractor'

@Post()
async createTemplate(
  @GetTenant() tenant: Tenant,
  @Body() createTemplateDto: CreateTemplateDto,
  @Req() req?: express.Request,
): Promise<TemplateResponseDto> {
  const user = JwtUserExtractor.extractUser(req)
  return this.templatesService.createTemplate(tenant.id, createTemplateDto, user)
}
```

### How User Extraction Works

```
Request comes in
    ↓
Check Kong header (x-consumer-username)
    ├─ Found? → Use it
    └─ Not found? ↓
Check Authorization header JWT token
    ├─ Valid JWT? Parse claims ↓
    │   Check preferred_username
    │       ├─ Found? → Use it
    │       └─ Not found? Check email, name, sub
    ├─ Invalid JWT or no header? ↓
    └─ Return 'system'
```

See [JWT User Extraction](./JWT-User-Extraction.md) for detailed documentation.

## Common Authentication Patterns

### Protecting a Service Route with Service Authentication

```typescript
import { AuthJwtGuard } from '../../auth/guards/auth.jwt-guard'

@Controller('internal-operations')
@UseGuards(AuthJwtGuard)
@ApiBearerAuth()
export class InternalController {
  @Post('/expensive-operation')
  async doExpensiveWork(
    @Req() req: express.Request
  ): Promise<any> {
    const user = JwtUserExtractor.extractUser(req)
    // Track which service triggered this operation
    this.logger.info(`Expensive operation triggered by ${user}`)
    return await this.service.doExpensiveWork()
  }
}
```

### Protecting a User-Facing Route with Tenant Isolation

```typescript
import { TenantGuard } from '../../common/guards/tenant.guard'
import { GetTenant } from '../../common/decorators/get-tenant.decorator'

@Controller('templates')
@UseGuards(TenantGuard)
@ApiBearerAuth()
export class TemplatesController {
  @Get()
  findAll(
    @GetTenant() tenant: Tenant,
    @Req() req?: express.Request,
  ): Promise<TemplateResponseDto[]> {
    const user = JwtUserExtractor.extractUser(req)
    // User is guaranteed to be from this tenant
    return this.templatesService.findAll(tenant.id, user)
  }
}
```

### Unprotected Route (Public API)

```typescript
@Controller('health')
export class HealthController {
  @Get()
  getHealth(): { status: string } {
    return { status: 'ok' }
  }
}
```

### Kong API Gateway Configuration

See `api-gateway/templates/routes.yaml` for:
- Consumer authentication policies
- Rate limiting per route
- Header injection rules
