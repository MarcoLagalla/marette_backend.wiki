| Name            | Customer Registration                    |
|-----------------|------------------------------------------|
| Description     |  Allow registering a new business user   |
| URL             |  _api/v1/account/business_               |
| Allowed methods |  GET - POST                              |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (IsAdmin) - POST (AllowAny)         |

## GET
***
Needs HTTP GET (admin) Authorization Header, like:

`Authorization: Token 44d18cb0c6568336ba2dab512f5abfed319a1ef1`

Return the complete list of all registered users, with all details except the password.
```json
{
    {
        "user": 9,
        "username": "bouvette_pv",
        "email": "bouvette@pavia.it",
        "first_name": "Francesco",
        "last_name": "Bouvette",
        "url": "la bouvette",
        "activity_name": "La Bouvette Dell'Ingegnere",
        "activity_description": "Ristorante pavia bla bla blaclkdkd",
        "city": "Pavia",
        "address": "Via Ferrata 1",
        "cap": 15057,
        "business_number": "+393288367550",
        "is_superuser": false
    },
    {
        "user": 14,
        "username": "pizza_mania",
        "email": "pizzamania@pizza.it",
        "first_name": "Arturo",
        "last_name": "PizzaBoy",
        "url": "pizza-mania",
        "activity_name": "Pizza mania",
        "activity_description": "Pizzeria da asporto e al trancio",
        "city": "Tortona",
        "address": "Via Carducci 4",
        "cap": 15057,
        "business_number": "+393288363760",
        "is_superuser": false
    }
}
```

Is performed by an admin, returns --> `HTTP_200_OK`, otherwise returns --> `HTTP_403_FORBIDDEN`

## POST
***
Allows registering a new business user.
| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`username`| string | yes | yes ||
|`email`| string | yes | yes | used for login|
|`password`| string | yes | yes | equals to `password2`|
|`password2`| string | yes | yes |  equals to `password`|
|`first_name`| string | no | no ||
|`last_name`| string | no | no ||
|`url`| date_string | yes | yes |slug for activity|
|`activity_name`| string | yes | no | |
|`activity_description`| string | no | no ||
|`city`| string| yes | no ||
|`address`| string| yes | no ||
|`cap`| numeric | yes | no ||
|`business_number`| numeric | yes| yes | valid phone number |


If all parameters are valid, returns --> `HTTP_201_CREATED` or otherwise --> `HTTP_400_BAD_REQUEST`

Also returns the Authentication Token:
```json
{
    "response": "successfully registered a new business user",
    "username": "pippo34",
    "email": "prova@last.it",
    "token": "3fdf5d982f82549023bce35c751920bb6a36174e"
}
```