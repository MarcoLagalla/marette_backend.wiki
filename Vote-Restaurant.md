| Name            | Vote Restaurant                   |
|-----------------|------------------------------------------|
| Description     |  Allow customer to vote once a Restaurant      |
| URL             |  _api/v1/webapp/restaurant/<int:id>/vote_          |
| Allowed methods |  POST                                    |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  IsAuthenticated, IsCustomer, CustomerActivated |


## POST
***
Allows customer to vote only once each restaurant.
| Field | Type | Required | Unique | Comments |
|-------|------|----------|--------|----------|
|`vote`| numeric| yes | no| vote can be between 0-5|

```json
{
	"vote": "5"
}
```



 
```json
{
    "success": [
        "Grazie per aver votato questo ristorante."
    ]
}
```

If all parameters are valid, returns --> `HTTP_201_CREATED` or otherwise --> `HTTP_400_BAD_REQUEST`
If not authorized, returns --> `HTTP_403_FORBIDDEN`
If not valid restaurant id returns --> `HTTP_404_NOT_FOUND`