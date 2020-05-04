| Name            |  List Menus                         |
|-----------------|------------------------------------------|
| Description     |  List all menus for a given restaurant   |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/menus_   |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AlloyAny)|

## GET
Return all available Menus for the given restaurant.

## Params
| Name | Type | Description |
|---------|-----------|-----------|
|`<int:id>`| integer | Restaurant ID |

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | ok  |
|`HTTP_404_NOT_FOUND` | Restaurant not found |