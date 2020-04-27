| Name            | Product Detail                           |
|-----------------|------------------------------------------|
| Description     |  Delete this product from db             |
| URL             |  _api/v1/webapp/restaurant/<int:id>/products/<int:p_id>/delete|
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)| IsAuthenticated, IsBusiness, IsOwner|

## POST

|Parameter | Type | Description |
|----------|------|-------------|
|`id`| int | valid restaurant id |
|`p_id`| int | valid product id |

Remove the selected product from the database.

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | deleted  |
|`HTTP_404_NOT_FOUND`  | product or restaurant not found     |
|`HTTP_401_UNAUTHORIZED`  | action not authorized     |
