# Change Password

`PUT /api/v1/auth`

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
|`id`|`string`|Account id|
|`password`|`string`|Password|

*Example:*
```json
{
    "id": "56b22a701e9093505c46981f",
    "password": "password"
}
```

## Response
`Status: 200 OK`

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Body
*None*