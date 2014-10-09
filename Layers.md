URI                                   | Description
:-------------------------------------|:-------------------------------------------------------
`GET /layers`                         | Return all layers
`POST /layers`                        | Create new layer
`GET /layers/:layer`                  | Return single layer
`PATCH /layers/:layer`                | Edit a layer
`DELETE '/layers/:layer/`             | Delete a layer
`get /layers/:layer/owners`           | Return all owners associated with single layer
`GET /layers/:layer/@context`         | Return JSON-LD context of single layer
`PUT /layers/:layer/@context`         | Overwrite JSON-LD context of single layer
`GET /layers/:layer/objects`          | Return all objects with data on single layer
`DELETE /layers/:layer/objects`       | Delete all objects from a single layer
`POST /layers/:layer/objects`         | Create one or more objects with data on single layer, and/or add data to existing objects
`PATCH /layers/:layer/objects`        | Edit one or more objects and data on single layer
`GET /layers/:layer/objects/:cdk_id`  | Return metadata of single layer on single object
`GET /layers/:layer/fields`           | Return all fields of single layer
`POST /layers/:layer/fields`          | Create new field for single layer
`GET /layers/:layer/fields/:field`    | Return single field of single layer
`PUT /layers/:layer/fields/:field`    | Overwrite single field on single layer
`PATCH /layers/:layer/fields/:field`  | Edit single field on single layer
`DELETE /layers/:layer/fields/:field` | Delete a single field on single layer

Parameters `:layer`, ':cdk_id' and `:field` must be alphanumeric.
