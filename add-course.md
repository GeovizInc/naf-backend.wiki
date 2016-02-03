# Create course

`POST api/v1/course`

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
|`name`|`string`|Course name|
|`presenterId`|`string`|Presenter Id|
|`description`|`string`|Course description|
|`imageLink`|`string`|Course image link|

*Example:*
```json
{
    "name": "course name",
    "presenterId": "56b22a701e9093505c46981f",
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
