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
{
    "url": "bella-napoli",
    "activity_name": "bella napoli",
    "activity_description": "La migliore pizzeria di Pavia",
    "city": "Pavia",
    "address": "P.zza della Vittoria",
    "n_civ":"10",
    "cap": "27100"
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |
|`HTTP_404_NOT_FOUND`  | user not found       |