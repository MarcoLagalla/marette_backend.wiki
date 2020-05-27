| Name            | Add TimeTable                |
|-----------------|------------------------------------------|
| Description     |  Create a timetable for opening days      |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/opening/add_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsBusiness |

## Params:
| Name | type | Description |
|-----------|-------|----------|
|`<int:id>`| integer | Restaurant ID |

## POST
***
Create a timetable object for the restaurant. No additional parameters needed.


## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_201_CREATED`         | created  |
|`HTTP_204_NO_CONTENT`         | timetable already exists |
|`HTTP_404_NOT_FOUND`  | restaurant or token not found     |
|`HTTP_401_UNAUTHORIZED`  | wrong token     |