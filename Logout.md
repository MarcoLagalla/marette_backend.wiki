| Name            | Users Logout                             |
|-----------------|------------------------------------------|
| Description     |  Performs logout and destroys Auth Token |
| URL             |  _api/account/logout_                    |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  unauthenticated |                             

## POST
***
Performs logout providing an authentication token.
Destroys the stored authentication token, this action has to be performed also by the client, deleting the _auth_token_ cookie.

| Field | Type | Required | Unique |
|-------|------|----------|--------|
|Authorization| Header str | yes | yes |

```
And returns --> `HTTP_200_OK`: 
```json
{
    "logout": "user successfully logged out"
}
```
Or, in case token is not provided (user not logged in) --> `HTTP_204_NO_CONTENT`
```json
{
    "detail": "Authentication credentials were not provided."
}
```