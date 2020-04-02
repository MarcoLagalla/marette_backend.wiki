| Name            | Customer Registration                    |
|-----------------|------------------------------------------|
| Description     |  Allow registering a new customer user   |
| URL             |  _api/account/_                          |
| Allowed methods |  GET - POST                              |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (IsAdmin) - POST (AllowAny)         |

## GET
***
Needs HTTP GET (admin) Authorization Header, like:

`Authorization: Token 44d18cb0c6568336ba2dab512f5abfed319a1ef1`

Return the complete list of all registered users, with all details except the password.
```json
[
    {
        "id": 1,
        "username": "dami95",
        "email": "damiano@blackpaul.it",
        "first_name": "Damiano",
        "last_name": "Davico",
        "birth_date": "2020-03-21",
        "cellphone_number": "+393458926912"
        "is_superuser": false
    },
    {
        "id": 2,
        "username": "marco",
        "email": "marco@gmail.com",
        "first_name": "Marco",
        "last_name": "Lagalla",
        "birth_date": "2020-04-20",
        "cellphone_number": "+393458926930"
        "is_superuser": true
    }
]
```

Is performed by an admin, returns --> `HTTP_200_OK`, otherwise returns --> `HTTP_403_FORBIDDEN`

## POST
***
Allows registering a new user.
| Field | Type | Required | Unique |
|-------|------|----------|--------|
|username| str | yes | yes |
|email| str | yes | yes |
|first_name| str | no | no |
|last_name| str | no | no |
|birth_date| date | no | no |
|cellphone_number| numeric | no | yes |

```json
{
        "username": "user",
        "email": "prova@gmail.com",
        "first_name": "Tonio",
        "last_name": "Cartonio",
        "birth_date": "1995-04-20",
        "cellphone_number": "+393458924567"
}
```

If all parameters are valid, returns --> `HTTP_201_CREATED` or otherwise --> `HTTP_400_BAD_REQUEST`
