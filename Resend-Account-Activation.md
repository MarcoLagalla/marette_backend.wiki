| Name            | Resend Account activation                                    |
|-----------------|--------------------------------------------------------------|
| Description     |  Resends welcome email to user with activation token         |
| URL             |  _api/v1/account/activate/resend/`<int:id>`_                 |
| Allowed methods |  POST                                                        |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated |                             

## Params:
* `<int:id>` is the user's id as returned by [UserProfile]
(https://github.com/MarcoLagalla/marette_backend/wiki/UserProfile)


## POST
***
Provided user's authentication Token, resends welcome email.

