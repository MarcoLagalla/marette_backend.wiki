| Name            | Update Restaurant        |
|-----------------|------------------------------------------|
| Description     | allows updating restaurant information      |
| URL             |  _restaurant/<int:id>/<slug:slug>/update-     |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness |




## Params

|Parameter | Type    | Description                 |
|----------|---------|---------------------------- |
|`<int:id>`| integer | restaurant's ID  |
|`<slug:slug>`| integer | restaurant's name  |

## POST
***
Performs an update of the updatable fields for the restaurant.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`activity_name`| string | yes | no||
|`activity_description`| string | yes | no||
|`city`| string | yes| yes |  |
|`address`| string | yes| yes |  |
|`n_civ`| numeric | yes| yes |  |
|`cap`| string | yes| yes | valid cap (5 digits) |
|`restaurant_number`| numeric | yes | no| valid phone number|
|`p_iva`| numeric | yes | yes| valid P_iva number|


**Authorization token is needed**

If all parameters are valid, returns --> `HTTP_200_OK` or otherwise --> `HTTP_400_BAD_REQUEST`
If not authorized --> 'HTTP_401_UNAUTHORIZED'