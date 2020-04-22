For Password Reset we have two endpoints

  * [AskPasswordReset](#AskPasswordReset)
  * [ConfirmPasswordReset](#ConfirmPasswordReset)

# AskPasswordReset                              

| Name            | AskPasswordReset                              |
|-----------------|-----------------------------------------------|
| Description     |  Ask for a password reset token               |
| URL             |  _api/v1/account/password/reset_              |
| Allowed methods |  POST                                         |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  AllowAny|                             


## POST
Generate a one-time token that is sent to the email address specified during registration.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`email`| string | yes | yes | |

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | reset email sent     |
|`HTTP_404_NOT_FOUND`  | not existing email   |
|`HTTP_400_BAD_REQUEST`| invalid parameters   |

# ConfirmPasswordReset                          

| Name            | ConfirmPasswordReset                          |
|-----------------|-----------------------------------------------|
| Description     |  Provided the right token, change password    |
| URL             |  _api/v1/account/password/reset/confirm_      |
| Allowed methods |  POST                                         |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  AllowAny|   

## POST
Provided the right reset token, allows setting a new password.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`token`| string | yes | yes | |
|`password`| string | yes | yes | |
|`password2`| string | yes | yes | must match `password`|
## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | password changed     |
|`HTTP_404_NOT_FOUND`  | invalid reset token  |
|`HTTP_400_BAD_REQUEST`| invalid parameters   |