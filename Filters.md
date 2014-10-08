__DRAFT__

Examples:

`/layers/waterlevel/nodes?filter={"filter":"lt","params":["level",50]}`
`/objects?in=admr.nl.amsterdam`
`/layers?q=amsterdam`

Filters can only be used in 'plural' URIs, e.g. `.../objects`, `.../layers`.

What can be filtered:

- Search for objects/layers/owners - geographically, name, date, members, layers, etc.
- Search inside object data, on fields, use semantics

### Filters

Filter      | Resource        | Parameters                | Description
:-----------|:----------------|:--------------------------|:-----------------------------
`layers`    | objects         | `layer,...`               | All objects with data on layer
`in`        | objects, layers | `cdk_id`                  | All objects geographically inside object `cdk_id`
`contains`  | objects         | `cdk_id`                  | All administrative regions containing `<cdk_id>`
`member`    | objects         | `cdk_id`                  | All objects with object `<cdk_id>` as a member
`name`      | all             | `string`                  |
`eq`        | objects         | `[layer,] field, value`   |
`lt`        | objects         | `[layer,] field, value`   |
`gt`        | objects         | `[layer,] field, value`   |

### Shorthands

in
name
osm::tourism > eq