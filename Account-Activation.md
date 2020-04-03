| Name            | Account activation                                           |
|-----------------|--------------------------------------------------------------|
| Description     |  Verify user's email sending a       token                   |
| URL             |  _api/v1/account/activate/`<int:id>`/`<str:token>`_          |
| Allowed methods |  GET                                                         |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  AllowAny |                             

## Params:
* `<int:id>` is the user's id as returned by [UserProfile]
(https://github.com/MarcoLagalla/marette_backend/wiki/UserProfile)
* `<str:token>` activation token to be compared with the db

## GET
***
Confirms user's email with the given token.
Set the flag `is_active=True` in user.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`id`| numeric| yes | yes| |
|`tokn`| string | yes | yes| |

## Return value

`HTTP_200_OK`
```json
{
    "activation": "email has been confirmed"
}
```

`HTTP_401_UNAUTHORIZED`, `HTTP_400_BAD_REQUEST`
If the Auth Token is invalid.
```json
{
    "activation": "invalid token"
}
```

`HTTP_204_NO_CONTENT`
If email has already been confirmed
```json
{
    "activation": "user has already confirmed the email"
}
```