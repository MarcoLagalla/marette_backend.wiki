| Name            | Update Product                           |
|-----------------|------------------------------------------|
| Description     | allows updating profile information      |
| URL             |  _restaurant/`<int:id>`/products/`<int:p_id>`/update_      |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness, IsOwner |

## Params

|Parameter | Type    | Description                 |
|----------|---------|---------------------------- |
|`<int:id>`| integer | user's ID (not business id) |
|`<int:p_id>`| integer |product ID|

## POST
***
Performs an update of the updatable fields for the business's profile.

Accepts the same fields as for [Add Product](https://github.com/MarcoLagalla/marette_backend/wiki/Add-Product).

**Authorization token is needed**

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | deleted  |
|`HTTP_400_BAD_REQUEST`  | wrong parameters    |
|`HTTP_404_NOT_FOUND`  | product or restaurant not found     |
|`HTTP_401_UNAUTHORIZED`  | action unauthorized     |