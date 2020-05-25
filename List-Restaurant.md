| Name            |  List Restaurant                         |
|-----------------|------------------------------------------|
| Description     |  List registered restaurant              |
| URL             |  _api/v1/webapp/restaurant/list_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Returns the complete details list for the restaurant.
Anyone can retrieve the details.

```python
[
  {
        "id": 2,
        "slug": "la-bouvette-dellingegnere",
        "url": "2/la-bouvette-dellingegnere",
        "activity_name": "La Bouvette Dell'Ingegnere",
        "activity_description": "Descrizione",
        "city": "Pavia",
        "image": "media/restaurant/place.png",
        "address": "Via Adolfo Ferrata 1",
        "n_civ": 1,
        "cap": 15058,
        "restaurant_number": "+390131887693",
        "p_iva": "11359591002",
        "restaurant_category": "Pizzeria",
        "restaurant_rank": 5,
        "discounts": [
            {
                "id": 1,
                "title": "Fuori tutto: 20% sui panini",
                "category": "Panini e Piadine",
                "type": "Percentuale",
                "value": "20.00"
            },
            {
                "id": 2,
                "title": "-1€",
                "category": "All",
                "type": "Fisso",
                "value": "1.00"
            }
        ]
    }
]
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |
|`HTTP_404_NOT_FOUND`  | user not found       |