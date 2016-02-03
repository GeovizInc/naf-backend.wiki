# Get Presenter Upcoming Lectures List

`GET api/v1/presenter/:teacher_id/lectures`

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
[
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "time": "2016-03-04 12:30 UTC",
        "description": "Lecture Description",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "time": "2016-03-04 12:30 UTC",
        "description": "Lecture Description",
        "imageLink": "http://flickr.com/123"
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "time": "2016-03-04 12:30 UTC",
        "description": "Lecture Description",
        "imageLink": "http://flickr.com/123"
    },
]
```
