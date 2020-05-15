| Name            |  Search Restaurant                         |
|-----------------|------------------------------------------|
| Description     |  Search registered restaurant              |
| URL             |  _api/v1/webapp/restaurant/search         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
***
Performs a search for the restaurant that match the city specified or its name or description match the query specified.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`query`| File| no | no| |
|`city`| string | no| no |  |


Returns the complete list for the restaurant that match query specified.
Anyone can retrieve the details.

EXAMPLE
get request 
```python
{ 
	"query": "pizz",
	"city": "pavia"

}

```
may get as result something like

```python
{
    "first": null,
    "previous": null,
    "next": null,
    "last": null,
    "results": [
        {
            "id": 4,
            "slug": "la-pizza-da-giove",
            "url": "4/la-pizza-da-giove",
            "activity_name": "la pizza da giove",
            "activity_description": "mamma che buona questa pizza",
            "image": "/media/placeholder/restaurant/placeholder.png",
            "city": "milano",
            "address": "via della roccia",
            "n_civ": 78,
            "cap": 27100,
            "restaurant_number": "+393110276102",
            "p_iva": "00859590531",
            "discounts": []
        }
    ]
}
```

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |
|`HTTP_404_NOT_FOUND`  | restaurant not found       |