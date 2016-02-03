# Get Course Pofile

`GET api/v1/course/:course_id`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`course_id`|`string`|Course Id|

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
    "key": "value"
}
```
