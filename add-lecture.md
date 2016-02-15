# Add Lecture

`POST api/v1/lecture`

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
|`name`|`string`|Lecture name|
|`time`|`string`|Lecture time|
|`description`|`string`|Lecture description|
|`teacher`|`string`|Teacher Id|
|`course`|`string`|Course Id|
*Example*
```json
{
    "name": "lecture name",
    "time": "2016-02-03 11:30 UTC",
    "description": "lecture description",
    "teacher": "56b22a701e9093505c46981f",
    "course": "64b22a425e9093434c46923c"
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
    },
    "zoomLink": "http://zoom.us/1234"
}
```
