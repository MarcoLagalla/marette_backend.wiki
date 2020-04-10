| Name            | Update Customer Profile                  |
|-----------------|------------------------------------------|
| Description     | allows updating profile information      |
| URL             |  _profile/<int:id>/customer/update_      |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated |


## POST
***
Performs an update of the updatable fields for customer's profile.
| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`phone`| numeric | yes| yes | valid phone number |

**Authorization token is needed**

If all parameters are valid, returns --> `HTTP_200_OK` or otherwise --> `HTTP_400_BAD_REQUEST`