| Name            | Restaurant Show                          |
|-----------------|------------------------------------------|
| Description     |  Display Restaurant Information                   |
| URL             |  _api/v1/restaurant/<int:id>_     |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|


## GET

|Parameter | Type | Description |
|----------|------|-------------|
|`<int:id>`| integer | valid restaurant's ID |

Returns the complete details for the restaurant that matches this ID.
Anyone can retrieve the details.

```json
{
    "id": 1,
    "slug": "bella-napoli",
    "url": "1/bella-napoli",
    "activity_name": "bella napoli",
    "activity_description": "pizzeria bella napoli",
    "city": "pavia",
    "address": "via scinni di ca sutta",
    "n_civ": 20,
    "cap": 21000,
    "restaurant_number": "+390131887693",
    "p_iva": "11359591002",
    "components": {
        "home": {
            "id": 3,
            "show": false
        },
        "vetrina": {
            "id": 2,
            "show": false
        },
        "menu": {
            "id": 1,
            "show": false
        },
        "galleria": {
            "id": 1,
            "show": false
        },
        "eventi": {
            "id": 1,
            "show": false
        }
    }
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant  |
|`HTTP_404_NOT_FOUND`  | restaurant not found     |
