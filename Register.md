#Register

```POST /api/v1/auth/register```

##URL Parameters
_None_

##Data Parameters
###Required
* `email`
* `password`
* `password_confirm`

_Example_

```json
{  
  "email": "user@example.com",  
  "password": "Some.Passw0rd;",  
  "password_confirm": "Some.Passw0rd;"
}
```

##Response
'Status: 200 OK`

