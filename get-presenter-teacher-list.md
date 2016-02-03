# Get Presenter Teachers List

`GET api/v1/presenter/:presenter_id/teachers`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`presenter_id`|`string`|Presenter id|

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
[
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Teacher Name",
        "description": "Teacher Description",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Course Name",
        "description": "Course Description",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Course Name",
        "description": "Course Description",
        "imageLink": "http://flickr.com/123"
    }
]
```
