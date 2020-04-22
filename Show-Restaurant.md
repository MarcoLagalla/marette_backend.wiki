| Name            | Restaurant Show                          |
|-----------------|------------------------------------------|
| Description     |  Display Restaurant Information                   |
| URL             |  _api/v1/restaurant/<int:id>/<slug:slug>_     |
| Allowed methods |  GET                          |
| [Authorizations](https://github.com/MarcoLagalla/marette_backend/wiki/Authorizations)|  GET (AllowAny)|


|Parameter | Type | Description |
|----------|------|-------------|
|`id`| int | valid restaurant id |

Returns the complete details for the restaurant that matches this ID.
Anyone can retrieve the details.


## Return codes
| Status               | Description          |
|----------------------|----------------------|
|`HTTP_200_OK`         | return restaurant  |
|`HTTP_404_NOT_FOUND`  | restaurant not found     |
