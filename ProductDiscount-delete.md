| Name            | ProductDiscount Delete                       |
|-----------------|------------------------------------------|
| Description     |  Display product information             |
| URL             |  _webapp/restaurant/`<int:id>`/products/discounts/`<int:d_id>`/delete_|
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)| IsAuthenticated, IsBusiness, IsOwner|

## POST

|Parameter | Type | Description |
|----------|------|-------------|
|`id`| int | valid restaurant id |
|`d_id`| int | valid discount id |

Remove the selected ProductDiscount from the database.
(Checks if the user that make the request is the owner and is authorized)

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | deleted  |
|`HTTP_404_NOT_FOUND`  | product or restaurant not found     |
|`HTTP_401_UNAUTHORIZED`  | action not authorized     |
