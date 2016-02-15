# Update Presenter Profile

`PUT /api/v1/presenter/`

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
|`_id`|`string`|Presenter id|
|`name`|`string`|Presenter name|
|`description`|`string`|Presenter description|
|`imageLink`|`string`|Presenter image link|
*Example:*
```json
{
    "_id": "56b22a701e9093505c46981f",
    "name": "presenter name",
    "description": "presenter description",
    "imageLink": "presenter image link"
}
```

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
    "name": "presenter name",
    "description": "presenter description",
    "imageLink": "presenter image link"
}
```
