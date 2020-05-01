| Name            | Restaurant Registration                  |
|-----------------|------------------------------------------|
| Description     |  Allow registering a new Restaurant      |
| URL             |  _api/v1/webapp/restaurant/new_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsBusiness |


## POST
***
Allows registering a new business user.
| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`activity_name`| string | yes | no||
|`activity_description`| string | yes | no||
|`city`| string| yes | no ||
|`address`| string | yes | no ||
|`n_civ`| numeric | yes| yes |  |
|`cap`| numeric | yes | no | valid cap number|
|`restaurant_number`| numeric | yes | no| valid phone number|
|`p_iva`| numeric | yes | yes| valid P_iva number|



If all parameters are valid, returns --> `HTTP_201_CREATED` or otherwise --> `HTTP_400_BAD_REQUEST`
If not authorized, returns --> `HTTP_403_FORBIDDEN`

 
```json
{
    "response": "successfully registered a new restaurant",
    "id_restaurant": 2,
    "slug": "bella-napoli"
}
```