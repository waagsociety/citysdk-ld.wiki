URI                         | Description
:---------------------------|:-------------------------------------------------------
`GET /owners`               | Return all owners
`POST /owners`              | Create new owner
`GET /owners/:owner`        | Get a single owner
`PATCH /owners/:owner`      | Edit an owner
`DELETE /owners/:owner`     | Delete owner - and all layers and data belonging to this owner
`GET /owners/:owner/layers` | Return all layers belonging to a single owner

Parameter `:owner` must be alphanumeric.
