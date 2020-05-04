| Name            |  DetailsMenu                             |
|-----------------|------------------------------------------|
| Description     |  List all details for a menu              |
| URL             |  _restaurant/`<int:id>`/discounts/`<int:m_id>`/details_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Simply return the details only for the given Menu with ID `<int:m_id>` assigned to the restaurant matching the ID `<int:id>` . (Not really useful)