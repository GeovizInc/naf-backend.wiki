# Get Lecture Profile

`GET api/v1/lecture/:lecture_id`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters
| Name | Type | Description |
|------|------|-------------|
|`lecture_id`|`string`|Lecture Id|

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
    "name": "lecture name",
    "time": "2016-02-03 11:30 UTC",
    "description": "lecture description",
    "presenter": {
        "_id": "56b22a701e9093505c46981f",
        "name": "presenter name"
    },
    "teacher": {
        "_id": "56b22a701e9093505c46981f",
        "name": "teacher name"
    } 
}
```
