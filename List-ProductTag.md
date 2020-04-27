| Name            |  List Products                           |
|-----------------|------------------------------------------|
| Description     |  List all products for the restaurant    |
| URL             |  _api/v1/webapp/restaurant/product/tags_ |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Retrieve the list of all available ProductTags
```python
[
    {
        "id": 1,
        "name": "Vegano",
        "icon": "media/vegan.png",
        "description": "dolor"
    },
    {
        "id": 2,
        "name": "Vegetariano",
        "icon": "media/vegetarian.png",
        "description": "ipsum"
    },
    {
        "id": 3,
        "name": "Gluten Free",
        "icon": "media/glutenfree.png",
        "description": "Senza glutine"
    },
    {
        "id": 4,
        "name": "Piccante",
        "icon": "media/spicy.png",
        "description": "lorem"
    }
]
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return product tags list  |