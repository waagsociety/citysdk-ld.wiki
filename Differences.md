## Examples comparing old and new URI schemes

Old                                        | New
:------------------------------------------|:-------------------------------------------------
`/nodes`                                   | `/objects`
`/nodes?layer=osm`                         | `/layers/osm/objects`
`/admr.nl.amsterdam?layer=*`               | `/objects/admr.nl.amsterdam`
`/admr.nl.amsterdam/nodes`                 | `/objects?in=admr.nl.amsterdam`
`/admr.nl.amsterdam/nodes?layer=osm`       | `/layers/osm/objects?in=admr.nl.amsterdam`
`/admr.nl.amsterdam/ptstops`               | `/layers/gtfs.stops/objects?in=admr.nl.amsterdam`
`/gtfs.stop.082411/select/now`             | `/objects/gtfs.stop.082411/layers/gtfs.stops.now`
`/nodes?layer=osm,artsholland`             | `/objects?query={"layers":["osm","artsholland"]}` (or shorthand `?layers=osm,artsholland`)
`/nodes?layer=osm&osm::tourism=museum`     | `/layers/osm/objects?osm::tourism=museum`

## Public transport data

Difference with version v0.9:

`ptstops` move to new layer `gtfs.stops`; `ptlines` move to new layer `gtfs.lines`.

This means that `/admr.nl.amsterdam/ptstops` will become `/layers/gtfs.stops/objects?in=admr.nl.amsterdam`.
