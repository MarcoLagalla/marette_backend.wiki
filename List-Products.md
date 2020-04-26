| Name            |  List Products                           |
|-----------------|------------------------------------------|
| Description     |  List all products for the restaurant    |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/products_   |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AlloyAny)|

## GET
Returns the complete details list for all of the products of the restaurant with id: `<int:id>`
Anyone can retrieve the details.

**N.B** here image URLs are filled with placeholders. In production will return the /media/ URL.
```json
[
 {
        "id": "45",
        "name": "Marghe",
        "description": "Pizza classica",
        "category": "Pizza",
        "price": "5.90",
        "tags": [
            {
                "name": "Vegano",
                "icon": "http://127.0.0.1:8000/media/C%3A/Users/Marco/PycharmProjects/marette_backend/media/glutenfree.png",
                "description": "Cibo vegano"
            },
            {
                "name": "Vegetariano",
                "icon": null,
                "description": "Descrizione cibo veg"
            }
        ],
        "discounts": [
            {
                "id": 4,
                "title": "-15€",
                "type": "Fisso",
                "value": "15.00"
            }
        ],
        "final_price": 0,
        "image": "http://127.0.0.1:8000/media/C%3A/Users/Marco/PycharmProjects/marette_backend/public/media/pizza_Z7JugDz.jpg"
    },
   { 
  ...
   }
]
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |