| Name            |  Activate Component                   |
|-----------------|------------------------------------------|
| Description     |  Activate the panel component for the restaurant    |
| URL             |  _restaurant/`<int:id>`/components/`<str:type>`/activate'_ |
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (IsBusiness, IsOwner)|

## POST
Activate the selected panel (set `show=True`) for the selected restaurant.
Only the logged owner can make this request.

### Params
| Name | Type | Description |
|----------|------------|----------------|
|`<int:id>`| integer | Target restaurant ID |
|`<str:type>` | [`RESTAURANT_COMPONENTS`](https://github.com/MarcoLagalla/marette_backend/wiki/RESTAURANT_COMPONENTS) | valid panel name |

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | panel activated  |
|`HTTP_404_NOT_FOUND`  | restaurant with this ID not found  |
|`HTTP_400_BAD_REQUEST` | wrong parameters |
|`HTTP_401_UNAUTHORIZED` |action not authorized |