# API Gateway Dual Routing Architecture

## Overview

The system uses separate API routes for service-to-service communication and frontend applications. This allows the API Gateway to apply different authentication rules and rate limiting policies based on the client type.

## Route Separation Pattern

### Service Routes (Internal APIs)
**Pattern:** `/api/v1/{resource}`

Examples:
- `GET /api/v1/code-tables` - Implemented by `CodeTablesController`
- `GET /api/v1/notification_request` - Implemented by `NotificationController`

**Authentication:** Service-to-service auth via `AuthJwtGuard`
**Typical Client:** Backend services, microservices, internal tooling

### Frontend Routes (Public APIs)
**Pattern:** `/api/v1/frontend/{resource}`

Examples:
- `GET /api/v1/frontend/code-tables` - Implemented by `CodeTablesFrontendController`
- `GET /api/v1/frontend/notification_request` - Implemented by `NotificationFrontendController`

**Authentication:** Frontend app auth (typically different JWT realm/configuration)
**Typical Client:** Web frontend, mobile apps, external applications

## Why Separate Controllers?

The NestJS framework requires separate `@Controller` classes to handle different routes. While the business logic is identical, the route paths differ, necessitating distinct controllers:

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway                               │
├──────────────────────┬──────────────────────────────────────────┤
│ Route: /code-tables  │  Route: /frontend/code-tables            │
│ Guard: AuthJwtGuard  │  Guard: @ApiBearerAuth() (frontend auth) │
│ Policy: Service Rate │  Policy: Public Rate Limit               │
└──────────────────────┼──────────────────────────────────────────┘
         │                           │
         ▼                           ▼
┌──────────────────────┐  ┌──────────────────────────────────────┐
│ CodeTablesController │  │CodeTablesFrontendController          │
│ ├─ getAllCodeTables()│  │├─ getAllCodeTables()                 │
│ ├─ getStatuses()     │  │├─ getStatuses()                      │
│ ├─ getChannels()     │  │├─ getChannels()                      │
│ └─ getEventTypes()   │  │└─ getEventTypes()                    │
└──────────────┬───────┘  └──────────────┬─────────────────────┘
               │                        │
               └────────────┬───────────┘
                            ▼
                  ┌──────────────────────┐
                  │ CodeTablesService    │
                  └──────────────────────┘

## Gateway Configuration Reference

See `api-gateway/templates/routes.yaml` for how the gateway routes these endpoints with different authentication policies.


