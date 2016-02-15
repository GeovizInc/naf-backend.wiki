# Register

`POST /api/v1/auth/register`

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
|`presenter`|`string`|(Optional)Presenter Id if userType is teacher|
**userType field must be one of following:**
* attendee
* presenter
* teacher

*Example:*
```json
{
    "email": "presenter@example.com",
    "password": "password",
    "userType": "presenter"
}
```

## Response
`Status: 200 OK`

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Body
*Presenter*
```json
{
    "_id": "559c1312d3c42e680136e7c2",
    "email": "presenter@example.com",
    "userType": "presenter"
}
```

*Attendee*
```json
{
    "_id": "559c1312d3c42e680136e7c2",
    "email": "attendee@example.com",
    "userType": "attendee"
}
```

*Teacher*
```json
{
    "_id": "559c1312d3c42e680136e7c2",
    "email": "teacher@example.com",
    "userType": "teacher"
}
```