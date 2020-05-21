| Name            | Restaurant Registration                  |
|-----------------|------------------------------------------|
| Description     |  Allow registering a new Restaurant      |
| URL             |  _api/v1/webapp/restaurant/new_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsBusiness |


## POST
***
Allows registering a new business user.
| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`image`| File| no | no| If null returns a placeholder|
|`activity_name`| string | yes | no||
|`activity_description`| string | yes | no||
|`city`| string| yes | no ||
|`address`| string | yes | no ||
|`n_civ`| string | yes| yes |  |
|`cap`| numeric | yes | no | valid cap number|
|`restaurant_number`| numeric | yes | no| valid phone number|
|`p_iva`| numeric | yes | yes| valid P_iva number|
| `restaurant_category`| string | yes| no|restaurant category|
```json
{
"image": <FormData File>,
"data": {
	"activity_name": "Pizza Mania",
	"activity_description": "Pizzeria da asporto storica",
	"city": "Panini e Piadine",
	"address": "5",
        "n_civ": "22/B",
	"cap": 15057,
	"restaurant_number" : 0131868685,
        "restaurant_category": "Pizzeria",
        "p_iva": 0398493808 <-- must be valid (this is not)

      }
}
```

If all parameters are valid, returns --> `HTTP_201_CREATED` or otherwise --> `HTTP_400_BAD_REQUEST`
If not authorized, returns --> `HTTP_403_FORBIDDEN`

 
```json
{
    "response": "successfully registered a new restaurant",
    "id_restaurant": 2,
    "slug": "bella-napoli",
    "url": "8/bella-napoli",
    "image": "media/restaurant/place.png"
}
```