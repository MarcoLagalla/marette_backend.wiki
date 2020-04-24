| Name            |  List Restaurant                         |
|-----------------|------------------------------------------|
| Description     |  List registered restaurant              |
| URL             |  _api/v1/webapp/restaurant/list_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AlloyAny)|

## GET
Returns the complete details list for the restaurant.
Anyone can retrieve the details.

```json
[
    {
        "id": 1,
        "slug": "bella-napoli",
        "url": "1/bella-napoli",
        "activity_name": "bella napoli",
        "activity_description": "pizzeria bella napoli",
        "city": "pavia",
        "address": "via scinni di ca sutta",
        "n_civ": 20,
        "cap": 21000
    }
]
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |
|`HTTP_404_NOT_FOUND`  | user not found       |