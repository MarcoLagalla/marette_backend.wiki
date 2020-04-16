| Name            | Product Detail                           |
|-----------------|------------------------------------------|
| Description     |  Display product information             |
| URL             |  _api/v1/webapp/restaurant/<int:id>/products/<int:p_id>/details_|
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET AllowAny|

## GET

|Parameter | Type | Description |
|----------|------|-------------|
|`id`| int | valid restaurant id |
|`p_id`| int | valid product id |

Returns the complete details list for the given product of the specified restaurant.

```json
{
    "user": 77,
    "username": "user1",
    "email": "marcolagalla@yahoo.it",
    "first_name": "",
    "last_name": "",
    "birth_date": "",
    "phone": "+393457623743",
    "is_superuser": false,
    "email_activated" : true
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return user profile  |
|`HTTP_404_NOT_FOUND`  | user not found       |
|`HTTP_401_UNAUTHORIZED`| user not authorized |