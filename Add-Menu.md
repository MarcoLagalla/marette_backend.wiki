| Name            | Add Menu                                 |
|-----------------|------------------------------------------|
| Description     |  Add a new Menu                          |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/menus/add_   |
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness, IsOwner |

## POST

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`name`| string | yes | no ||
|`description`| string| no | no||
|`price`| decimal | yes | no | default=0 |
|`entries`| list | no | no | List of `MenuEntry` id|

```python
{
 "name": "Menu del giorno",
 "price" : 12,
 "entries": [2,56,34]  <-- IDS of existing MenuEntry for this restaurant
}
```