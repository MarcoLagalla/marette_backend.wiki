| Name            | Add TimeInterval |
|-----------------|------------------------------------------|
| Description     |  Create a time interval for an opening day      |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/opening/day/`<int:d_id>`/interval/add_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsBusiness |

## Params:
| Name | type | Description |
|-----------|-------|----------|
|`<int:id>`| integer | Restaurant ID |
|`<int:d_id>`| integer | Day ID |

## POST
***
Create an interval time for this day.

| Name | type | required | unique |Description |
|-----------|-------|----------| --------| ---------|
|`restaurant`| integer | yes | yes | Restaurant ID |
|`start`| string | yes | yes | [HOURS](https://github.com/MarcoLagalla/marette_backend/wiki/HOURS)|
|`end`| string | yes | yes | [HOURS](https://github.com/MarcoLagalla/marette_backend/wiki/HOURS)|


## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_201_CREATED`         | created  |
|`HTTP_204_NO_CONTENT`         | interval already exists |
|`HTTP_404_NOT_FOUND`  | restaurant or token not found     |
|`HTTP_401_UNAUTHORIZED`  | wrong token     |