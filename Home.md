Welcome to the CitySDK Linked Data API wiki. This wiki contains an _early version_ of the documentation of the CitySDK LD API.

Users who are familiar with the URI structure of the old version of the API (version 0.9) should have a look at the [wiki page](Differences) comparing the old and new version.

#### Project CitySDK

CitySDK is creating a toolkit for the development of digital services within cities. With open and interoperable digital service interfaces, CitySDK enables a more efficient utilisation of the expertise and know-how of developer communities. See the [CitySDK project website](http://www.citysdk.eu) for a comprehensive overview of the complete CitySDK toolkit.

#### Introduction to the CitySDK LD API

The Linked Data API offers unified and direct access to open transport, mobility and geo data from government, commercial and crowd sources alike. It is designed to work closely with other open source projects as [OpenTripPlanner](http://www.opentripplanner.org/), [Analyst](http://www.opentripplanner.org/analyst/), [Open311](http://www.open311.org/) and [OpenStreetMap](http://www.openstreetmap.org/).

Independent of file format, refresh rate or granularity open data is easily accessible for commercial use, research and software developers. Thanks to the unique, open design the API can be linked to all national and international systems and is interoperable with European standards. Queries the LD API can answer are for example:

* Give all bus stops that are accessible for wheelchairs on a route, or in a certain area.
* Give all hotels in area X of the City that have hubs for charging an electrical car.
* Give all traffic information for road Y.
* Give all hotels in X that are also an official governmental monument:
* Give all roads in the country that contain “station”.
* …and more.

A list with links to (pilot) applications using the LD API can be found here http://citysdk.waag.org/app-gallery. An (incomplete) list of cities that have an instance of the API running is available on the [project website](http://www.citysdk.eu/mobility).

## Installation

- [Installation of development environment](Installing-development-environment)

## API

### Resources

The pages below describe the URI structure of the API, and entities returned by those URIs.

- `/layers`: [Layers](Layers)
- `/owners`: [Owners](Owners)
- `/objects`: [Objects](Objects)
- `/`: [Endpoints](Endpoints)

### Authentication

- [Authentication](Authentication)

### Filters

- [Filters](Filters)

### Pagination and counting

- [Pagination](Pagination)

### Formats

The API supports two serialization formats: [JSON-LD](http://json-ld.org/) and GeoJSON. The JSON-LD serialization adds semantic data to the default GeoJSON output. If you want just the GeoJSON, you can specify

### Semantic data

- [Semantic data](Semantic-data)

### Versioning

By default, the latest version of the API is used. Specific API versions can be selected by
setting the Accept header:

    vnd.citysdk+json; version=1.0
    vnd.citysdk+turtle; version=1.0

Useful links:

- https://developer.github.com/v3/media/#beta-v3-and-the-future
- http://blog.steveklabnik.com/posts/2011-07-03-nobody-understands-rest-or-http
- http://stackoverflow.com/questions/972226/how-to-version-rest-uris/975394#975394
- http://www.troyhunt.com/2014/02/your-api-versioning-is-wrong-which-is.html

## Contact

Questions, suggestions, comments: [citysdk@waag.org](mailto:citysdk@waag.org).
