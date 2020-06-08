| Name            |  List Category                         |
|-----------------|------------------------------------------|
| Description     |  List all category              |
| URL             |  _api/v1/webapp/restaurant/category/list_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Returns a list of all the possible category.
Anyone can retrieve the details.

```python

 [
    {
        "id": 1,
        "category_name": "Pizzeria"
    },
    {
        "id": 2,
        "category_name": "Mensa"
    }
]

```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |
|`HTTP_404_NOT_FOUND`  | user not found       |