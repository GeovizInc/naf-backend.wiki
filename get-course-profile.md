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
    "_id": "56b22a701e9093505c46981f",
    "name": "course name",
    "presenter": {
        "_id": "56b22a701e9093505c46981f",
        "name": "presenter name"
    },
    "description": "course description",
    "imageLink": "http://flickr.com/123"
}
```
