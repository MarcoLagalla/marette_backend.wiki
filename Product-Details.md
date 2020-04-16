| Name            | Product Detail                           |
|-----------------|------------------------------------------|
| Description     |  Display product information             |
| URL             |  _api/v1/webapp/restaurant/<int:id>/products/<int:p_id>/details_|
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)| AllowAny|

## GET

|Parameter | Type | Description |
|----------|------|-------------|
|`id`| int | valid restaurant id |
|`p_id`| int | valid product id |

Returns the complete details list for the given product of the specified restaurant.

```json
{
    "id": 2,
    "name": "Piadina cotta e zola",
    "description": "la piada piu buona del mondo",
    "category": "Panini e Piadine",
    "price": "7.50",
    "tags": [
        {
            "name": "Gluten Free",
            "icon": null,
            "description": "Senza glutine"
        },
        {
            "name": "Piccante",
            "icon": null,
            "description": "piatto piccante"
        }
    ],
    "discounts": [
        {
            "id": 2,
            "title": "-1€",
            "type": "Fisso",
            "value": "1.00"
        }
    ],
    "final_price": 6.5,
    "image": "/media/C%3A/Users/Marco/PycharmProjects/marette_backend/media/piadina.jpg"
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return product details  |
|`HTTP_404_NOT_FOUND`  | product or restaurant not found     |