# Get Presenter Upcoming Lectures List

`GET api/v1/presenter/:presenter_id/lectures`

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
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-02-15 23:00 UTC",
        "course": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Course name"
        },
        "teacher": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Teacher name"
        }
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-02-15 23:00 UTC",
        "course": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Course name"
        },
        "teacher": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Teacher name"
        }
    },
    {
        "_id": "56b22a701e9093505c46981f",
        "name": "Lecture Name",
        "description": "Lecture Description",
        "time": "2016-02-15 23:00 UTC",
        "course": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Course name"
        },
        "teacher": {
            "_id": "559c1312d3c42e680136e7c2",
            "name": "Teacher name"
        }
    }
]
```
