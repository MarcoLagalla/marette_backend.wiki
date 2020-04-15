| Name            | Password Change                              |
|-----------------|----------------------------------------------|
| Description     |  Change user's password and renew auth token |
| URL             |  _api/v1/account/password/`<int:id>`/change_ |
| Allowed methods |  PUT                                         |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated |                             

## Params:
* `<int:id>` is the user's id as returned by [UserProfile](https://github.com/MarcoLagalla/marette_backend/wiki/UserProfile)

## PUT
***
It allows an authenticated user to change his own password.
Destroys and renew the stored authentication token, this action has to be performed also by the client, updating the _auth_token_ cookie.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`old_password`| string | yes | no | |
|`new_password`| string | yes | no | |
|`new_password2`| string | yes | no | |

## Return value

`HTTP_200_OK`
```json
{
    "password": "password changed",
    "token": "f090e198ad841e72f2176d9be2645833034d597a"
}
```

`HTTP_403_FORBIDDEN`
If the Auth Token is missing.
```json
{
    "detail": "Authentication credentials were not provided."
}
```

`HTTP_400_BAD_REQUEST`
If `old_password` is wrong.
```json
{
    "old_password": "wrong password."
}
```