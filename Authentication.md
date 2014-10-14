All `PUT`, `POST`, `PATCH` and `DELETE` operations require authentication. Once authenticated, set the received session key in the `X-Auth` header of the following requests.

URI                | URL parameters     | Description
:------------------|:-------------------|:----------------------------------------------------------
`GET /session`     | `name`, `password` | __Only via HTTPS__, retrieves new session key, requires valid owner name and password
`DELETE /session`  |                    | Closes session
