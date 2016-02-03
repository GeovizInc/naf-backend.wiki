# Get Presenter Upcoming Lectures List

`GET api/v1/presenter/:course_id/lectures`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`course_id`|`string`|Course id|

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
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-09-10 12:30 UTC",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-09-10 12:30 UTC",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-09-10 12:30 UTC",
        "imageLink": "http://flickr.com/123"
    }
]
```