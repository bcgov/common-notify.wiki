# Notification Request Sorting and Filtering

This article explains how list queries work for notification requests in common-notify, using the
frontend endpoint as the primary example.

## Endpoint

`GET /api/v1/frontend/notification_request`

Required and optional query parameters:

- `tenantId` - required tenant external ID
- `page` - optional, 1-indexed, defaults to `1`
- `limit` - optional, defaults to `10`, maximum `100`
- `sort` - optional, comma-separated sort fields
- `filter` - optional, repeatable filter tokens in `field:operator:value` format

## Sorting

Sorting uses a comma-separated list of fields.

- `createdAt` sorts ascending
- `-createdAt` sorts descending
- `-createdAt,status` sorts by newest first, then by status

If no `sort` parameter is provided, the API applies the default sort:

- `createdAt DESC`

### Sortable fields for notification requests

- `createdAt`
- `updatedAt`
- `status`
- `channelCode`

### Sort examples

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=createdAt
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt,status
```

## Filtering

Filters are passed as repeatable query parameters.

Each filter must follow this structure:

```text
field:operator:value
```

Example:

```text
status:eq:QUEUED
```

This article uses the frontend notification request endpoint, which supports the following
filterable fields.

### Filterable fields and operators

| Field         | Type   | Supported operators    |
| ------------- | ------ | ---------------------- |
| `status`      | string | `eq`, `ne`, `in`       |
| `channelCode` | string | `eq`, `in`, `isnull`   |
| `createdAt`   | date   | `gte`, `lte`           |
| `createdBy`   | string | `eq`, `like`, `isnull` |

## Operator examples

### `eq`

Matches an exact value.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=status:eq:QUEUED
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=channelCode:eq:EMAIL
```

### `ne`

Matches values that are not equal to the provided value.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=status:ne:COMPLETED
```

### `in`

Matches any value in a pipe-delimited list.

Use `|` between values, not commas.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=status:in:QUEUED|PROCESSING|FAILED
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=channelCode:in:EMAIL|SMS
```

### `like`

Performs a case-insensitive partial match.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=createdBy:like:smith
```

This matches values containing `smith` anywhere in the field.

### `gte`

Matches values greater than or equal to the provided date.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=createdAt:gte:2026-01-01T00:00:00.000Z
```

### `lte`

Matches values less than or equal to the provided date.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=createdAt:lte:2026-01-31T23:59:59.999Z
```

### `isnull`

Matches rows where the field is null.

No value is needed after the operator.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=channelCode:isnull
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&filter=createdBy:isnull
```

## Combining filters

You can repeat `filter` multiple times to narrow the result set.

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt&filter=status:eq:QUEUED&filter=channelCode:in:EMAIL|SMS
```

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt,status&filter=createdAt:gte:2026-01-01T00:00:00.000Z&filter=createdAt:lte:2026-01-31T23:59:59.999Z&filter=createdBy:like:smith
```

## Validation rules

The API returns a `400 Bad Request` when a query token is invalid.

Common validation failures:

- Unsupported filter field
- Unsupported filter operator for that field
- Missing filter value
- Invalid date value
- Unsupported sort field
- Invalid `in` list with no values

## Practical examples

### Oldest queued requests first

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=createdAt&filter=status:eq:QUEUED
```

### Most recent email or SMS requests that are still queued

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt&filter=status:eq:QUEUED&filter=channelCode:in:EMAIL|SMS
```

### Requests created by someone matching a name fragment in January

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt&filter=createdBy:like:smith&filter=createdAt:gte:2026-01-01T00:00:00.000Z&filter=createdAt:lte:2026-01-31T23:59:59.999Z
```

### Requests without a channel code

```text
/api/v1/frontend/notification_request?tenantId={{tenant-1}}&sort=-createdAt&filter=channelCode:isnull
```

## Notes for Postman

- Use one `filter` entry per token.
- Leave `sort` blank to use the default `createdAt DESC` ordering.
- Keep `tenantId` set to a valid tenant external ID, such as `{{tenant-1}}` in the dev collection.
