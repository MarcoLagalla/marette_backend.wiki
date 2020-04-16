| Name            | Add Product                              |
|-----------------|------------------------------------------|
| Description     |  List all products for the restaurant    |
| URL             |  _api/v1/webapp/restaurant/<int:id>/products/add_   |
| Allowed methods |  POST                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsBusiness, IsOwner |

# POST
Allows the owner of the restaurant to add a Product to the available products.
The users that make the request must have the authorization token associated with the owner of the activity.

| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`name`| string | yes | no ||
|`description`| string | yes | no | |
|`image`| File| yes | yes | |
|`category`| string | yes | no| `FOOD_CATEGORY_CHOICES` |
|`price`| decimal | yes | no ||
|`tags`| list | no | no | List of `ProductTag` id|
|`discounts`| list| no | no | List of `ProductDiscount` id|

## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant list  |