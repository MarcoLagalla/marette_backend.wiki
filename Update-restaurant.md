| Name            | Update Restaurant        |
|-----------------|------------------------------------------|
| Description     | allows updating restaurant information      |
| URL             |  _restaurant/<int:id>/<slug:slug>/update-     |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness |




## Params

|Parameter | Type    | Description                 |
|----------|---------|---------------------------- |
|`<int:id>`| integer | user's ID (business id) |

## POST
***
Performs an update of the updatable fields for the business's profile.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`city`| string | yes| yes |  |
|`address`| string | yes| yes |  |
|`cap`| string | yes| yes | valid cap (5 digits) |
|`phone`| numeric | yes| yes | valid phone number |

**Authorization token is needed**

If all parameters are valid, returns --> `HTTP_200_OK` or otherwise --> `HTTP_400_BAD_REQUEST`