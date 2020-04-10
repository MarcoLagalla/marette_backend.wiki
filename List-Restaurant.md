| Name            |  List Restaurant                         |
|-----------------|------------------------------------------|
| Description     |  List registered restaurant              |
| URL             |  _api/v1/webapp/restaurant/list_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AlloyAny)|

## GET
Returns the complete details list for the restaurant.
Anyone can retrieve the details.

```json
{
    "user": 77,
    "username": "user1",
    "email": "marcolagalla@yahoo.it",
    "first_name": "",
    "last_name": "",
    "birth_date": "",
    "cellphone_number": "+393457623743",
    "is_superuser": false
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return user profile  |
|`HTTP_404_NOT_FOUND`  | user not found       |
|`HTTP_401_UNAUTHORIZED`| user not authorized |