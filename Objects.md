URI                                     | Description
:---------------------------------------|:-------------------------------------------------
`GET /objects`                          |Return all objects
`GET /objects/:cdk_id`                  |Get a single object
`PATCH /objects/:cdk_id`                |Edit a single object
`DELETE /objects/:cdk_id`               |Delete a single object
`GET /objects/:cdk_id/layers`           |Get all layers that contain data of single object
`GET /objects/:cdk_id/layers/:layer`    |Return all data on single layer of single object
`POST /objects/:cdk_id/layers/:layer`   |Add data on layer to single object
`PUT /objects/:cdk_id/layers/:layer`    |Overwrite data on layer to single object
`PATCH /objects/:cdk_id/layers/:layer`  |Update data on layer to single object
`DELETE /objects/:cdk_id/layers/:layer` |Remove data on layer from single object

Parameters `:layer` and `:cdk_id` must be alphanumeric.
