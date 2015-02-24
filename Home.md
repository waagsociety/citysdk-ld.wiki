Welcome to the CitySDK Linked Data API wiki. This wiki contains the documentation of the CitySDK LD API.

_Note: users who are familiar with the URI structure of the old version of the API (version 0.9) should have a look at the [wiki page](Differences) comparing the old and new version._

#### Project CitySDK

CitySDK is creating a toolkit for the development of digital services within cities. With open and interoperable digital service interfaces, CitySDK enables a more efficient utilisation of the expertise and know-how of developer communities. See the [CitySDK project website](http://www.citysdk.eu) for a comprehensive overview of the complete CitySDK toolkit.

#### Introduction to the CitySDK LD API

The Linked Data API offers unified and direct access to open transport, mobility and geo data from government, commercial and crowd sources alike. It is designed to work closely with other open source projects as [OpenTripPlanner](http://www.opentripplanner.org/), [Analyst](http://www.opentripplanner.org/analyst/), [Open311](http://www.open311.org/) and [OpenStreetMap](http://www.openstreetmap.org/).

In the CitySDK Linked Data API, data sets are called `layers`. Each layer can contain `objects`, and each `object` contains, per `layer`, key/value `data`. In the API, _real-world objects_ like buildings, bus stops and municipalities are represented by `objects`, which can contain `data` on one or more `layers`. This way, multiple data sets can tell something about one single `object`.

You can use the map viewer and data page on the [project's website](http://citysdk.waag.org) to see and test example API calls, and to view the data on a map.

## Installation

- [Installation of development environment](Installing-development-environment)

## API calls

The pages below describe the URI structure of the API, and the data those API calls require and return.

- `/`: [Endpoint metadata](Endpoint)
- `/layers`: [Layers](Layers)
- `/objects`: [Objects](Objects)
- `/owners`: [Owners](Owners)

## Other API functions

- [Authentication](Authentication)
- [Filters](Filters)
- [Pagination](Pagination)
- [Formats](Formats)
- [Semantic data](Semantic-data)
- [Swagger](Swagger)

## Contact

Questions, suggestions, comments: [citysdk@waag.org](mailto:citysdk@waag.org).
