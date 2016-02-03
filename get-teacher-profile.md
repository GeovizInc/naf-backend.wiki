# Get Teacher Profile

`GET /api/v1/teacher/:teacher_id`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`teacher_id`|`string`|Teacher id|

### Body
*None*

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
    "name": "teacher name",
    "description": "teacher description",
    "imageLink": "teacher image link",
    "presenter": {
        "_id": "56b22a701e9018305c46981f",
        "name": "presenter name"
    }
}
```
