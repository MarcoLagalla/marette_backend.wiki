| Name            |  ProductDiscountDetails                   |
|-----------------|------------------------------------------|
| Description     |  List registered restaurant              |
| URL             |  _webapp/restaurant/`<int:id>`/products/discounts/`<int:d_id>`/details_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Simply return the details only for the given discount with ID `<int:d_id>` . (Not really useful)