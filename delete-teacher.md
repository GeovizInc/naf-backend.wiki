# Update Teacher Profile

`DELETE /api/v1/teacher/`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
*None*

### Body
| Name | Type | Description |
|------|------|-------------|
|`_id`|`string`|Teacher id|

## Response
`Status: 200 OK`

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Body
```json
{
    "_id": "56b22a701e9093505c46981f",
}
```
