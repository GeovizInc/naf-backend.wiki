# Delete Course

`DELETE api/v1/course`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
*None*

### Body
|Name|Type|Description|
|----|----|-----------|
|`id`|`string`|Course Id|

*Example:*
```json
{
    "id": "56b22a701e9093505c46981f"
}
```

## Response
`Status: 200 OK`

### Header
*None*

### Body
```json
{
    "id": "56b22a701e9093505c46981f"
}
```
