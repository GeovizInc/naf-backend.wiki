# Register

`POST /api/vi/auth/register`

## Request

### Header
*None*

### Query Parameters
*None*

### Body

|Name|Type|Description|
|----|----|-----------|
|`email`|`string`|Email address|
|`password`|`string`|Password|
|`userType`|`string`|User type|
**userType field must be one of following:**
* attendee
* presenter
* teacher

*Example:*
```json
{
    "email": "teacher@example.com",
    "password": "password",
    "userType": "teacher"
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
    "_id": "559c1312d3c42e680136e7c2",
    "email": "teacher@example.com",
    "userType": "teacher",
    "teacher": "56b22a701e9093505c46981f",
}
```