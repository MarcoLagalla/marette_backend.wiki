| Name            |  Details MenuEntry                       |
|-----------------|------------------------------------------|
| Description     |  List all details for a MenuEntry              |
| URL             |  _restaurant/`<int:id>`/menus/`<int:m_id>`/entry/`<int:me_id>`/details_         |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|

## GET
Simply return the details only for the given MenuEntry with ID `<int:me_id>` of menu `<int:m_id>` assigned to the restaurant matching the ID `<int:id>` . (Not really useful)