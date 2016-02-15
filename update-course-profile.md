# Update course profile

`PUT api/v1/course`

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
|`_id`|`string`|Course Id|
|`name`|`string`|Course name|
|`description`|`string`|Course description|
|`imageLink`|`string`|Course image link|

*Example:*
```json
{
    "_id": "559c1312d3c42e680136e7c2",
    "name": "course name",
    "description": "course description",
    "imageLink": "http://flickr.com/123"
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
    "name": "course name",
    "presenter": {
        "_id": "56b22a701e9093505c46981f",
        "name": "presenter name"
    },
    "description": "course description",
    "imageLink": "http://flickr.com/123"
}
```
