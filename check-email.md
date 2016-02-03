# Check Email Registered
`GET /api/v1/auth/email/:email`

## Request

### Header
*None*

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`email`|`string`|email address|

### Body
*None*

## Response
`Status: 200 OK`

### Header
*None*

### Body
Email is registered
```json
{
    "status": "true"
}

```

Email is not registered
```json
{
    "status": "false"
}

```