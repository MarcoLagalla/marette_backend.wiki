| Name            | Edit MenuEntry                                 |
|-----------------|------------------------------------------|
| Description     |  Edit an existing  MenuEntry                          |
| URL             |  _api/v1/webapp/restaurant/`<int:id>`/menus/`<int:m_id>`/entry/`<int:me_id>`/edit_   |
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness, IsOwner |

## Params 
| Name | Type | Description |
|--------|-----------|---------------|
|`<int:id>`| int | Restaurant ID |
|`<int:m_id>`| int | Menu ID |
|`<int:me_id>`| int | MenuEntry ID |

## POST

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`name`| string | yes | no ||
|`num_products`| string| no | no| The maximum number of choices for this Entry, default=1|
|`products`| list | no | no | List of `Product` id|



## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`    | MenuEntry updated |
|`HTTP_404_NOT_FOUND`  | Restaurant/Token not found   |
|`HTTP_401_UNAUTHORIZED` | Wrong Token for this restaruant    |
|`HTTP_400_BAD_REQUEST`    | Error in parameters |