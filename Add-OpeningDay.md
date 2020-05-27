| Name            | Add OpeningDay |
|-----------------|------------------------------------------|
| Description     |  Create an opening day      |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/opening/day/add_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsBusiness |

## Params:
| Name | type | Description |
|-----------|-------|----------|
|`<int:id>`| integer | Restaurant ID |

## POST
***
Create an opening day object for the restaurant.

| Name | type | required | unique |Description |
|-----------|-------|----------| --------| ---------|
|`restaurant`| integer | yes | yes | Restaurant ID |
|`day`| string | yes | yes | [DAYS](https://github.com/MarcoLagalla/marette_backend/wiki/DAYS)|


## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_201_CREATED`         | created  |
|`HTTP_204_NO_CONTENT`         | dayalready exists |
|`HTTP_404_NOT_FOUND`  | restaurant or token not found     |
|`HTTP_401_UNAUTHORIZED`  | wrong token     |