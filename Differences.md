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

Version v0.9 also supports the following URIs:

URI                         | Description
:---------------------------|:----------------------------------------------------
`/<ptstop>/select/schedule` | Schedule of single `<ptstop>`
`/<ptstop>/select/now`      | Departure times in next two hours
`/<ptstop>/select/ptlines`  | Lines which stop at `<ptstop>`
`/<ptline>/select/schedule` | Schedule of single `<ptline>`
`/<ptline>/select/ptstops`  | Stops at which `<ptline>` stops

- `/select/ptstops/` will move to new, yet to be defined, functions on `set`s
- `/select/now` and `/select/schedule` will become regular layer data, on new layers
- `/select/ptlines` - not sure about this yet. I think new layer will suffice.
