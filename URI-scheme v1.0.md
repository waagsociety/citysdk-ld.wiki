__DRAFT__

Only GET requests are described in this document.

### Entities

Entity      | Description
:-----------|:----------------------------------------------------
`objects`   |
`layers`    |
`owners`    |

#### Special entities

Entity      | Description
:-----------|:----------------------------------------------------
`members`   | `objects` can have child objects, called `members`
`fields`    | Semantics of owner-specified fields/keys per layer
`@context`  | [JSON-LD context](http://www.w3.org/TR/json-ld/#the-context) of single layer
`session`   |

### URL/URI scheme

Some of the URIs are not accessible without authentication (e.g. `/owners`).

URI                                        | Description
:------------------------------------------|:----------------------------------------------------
`/`                                        | Status page of current endpoint
`/layers`                                  | All layers
`/layers/<layer>`                          | Single layer
`/objects`                                 | All objects
`/objects/<cdk_id>`                        | Single object
`/objects/<cdk_id>/members`                | Member object of single object - or empty list
`/objects/<cdk_id>/layers`                 | All layers that contain data of single object
`/objects/<cdk_id>/layers/<layer>`         | All data on single layer of single object
`/layers/<layer>/objects`                  | All objects with data on single layer
`/layers/<layer>/objects/<cdk_id>`         | Metadata of single layer about single object, e.g. the date the data was added/modified, etc.
`/layers/<layer>/owners`                   | Users associated with single layer
`/layers/<layer>/fields`                   | Fields of single layer
`/layers/<layer>/fields/<field>`           | Single field of single layer
`/layers/<layer>/@context`                 | JSON-LD context of single layer
`/owners`                                  | All owners
`/owners/<owner>`                          | Single owner
`/owners/<owner>/layers`                   | All layers belonging to single owner

#### API versioning

By default, the latest version of the API is used. Specific API versions can be selected by
setting the Accept header:

    vnd.citysdk+json; version=1.0
    vnd.citysdk+turtle; version=1.0

Useful links:

- https://developer.github.com/v3/media/#beta-v3-and-the-future
- http://blog.steveklabnik.com/posts/2011-07-03-nobody-understands-rest-or-http
- http://stackoverflow.com/questions/972226/how-to-version-rest-uris/975394#975394
- http://www.troyhunt.com/2014/02/your-api-versioning-is-wrong-which-is.html

#### Geographic queries

To geographically search inside a single object (e.g. a administrative region), the following query parameters can be used: `?query={"in":"<cdk_id>"}`, or the shorthand `?in=<cdk_id>`.

URI                      | Description
:------------------------|:-------------------------------------------------
`/objects?in=<cdk_id>`   | All objects geographically inside single object
`/layers?in=<cdk_id>`    | All layers with at least on object geographically inside single object

#### Examples comparing old and new URI schemes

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
'/nodes?layer=osm&osm::tourism=museum`     | `/layers/osm/objects?query={"filters":[{"filter":"eq", "params": ["tourism","museum"]}]}`

### Query parameter

The API internally uses a hash structure to send to the data retrieval back-end. This hash structure is constructed from the following items:

1. the URI;
2. the `query` URL parameter - `/<uri>?query=<json>`;
3. HTTP headers;
4. internal variables and constants;
5. endpoint-specific configuration.

Is is therefore possible to use just the `query` parameter to the root URL (e.g. `/?query=<json>`); all queries that can be expressed in a single URI, can also be expressed in the `query` parameter. The opposite is not true, one cannot get the data on two separate layers of a single object, using just the URI scheme.

See [From URI to database query](URI-to-database-query) for more details.

### Fields and `@context`

Layers have both a [JSON-LD context](http://www.w3.org/TR/json-ld/#the-context) and semantic data for fields. TODO: details!

### Filtering

Filters can be used to select and search for specific data values. Filters can only be applied on `fields`. See [Filters](Filters) detailed information.

### Public transport data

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
