All `PUT`, `POST`, `PATCH` and `DELETE` operations require authentication. Once authenticated, set the `X-Auth` header of the requests you do to be the session key.

URI                | Parameters         | Description
:------------------|:-------------------|:----------------------------------------------------------
`GET /session`     | `name`, `password` | __Only via HTTPS__, retrieves new session key, requires valid owner name and password
`DELETE /session`  |                    | Closes session
