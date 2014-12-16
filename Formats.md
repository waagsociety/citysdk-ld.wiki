The API supports the two following output formats. Setting the desired format can be done by using the `format` URL parameter, or by setting the `Accept` header.

## JSON-LD + (Geo)JSON

This is the default output format. [JSON-LD](http://json-ld.org/) is a lightweight Linked Data format. The CitySDK LD API JSON LD ouput combines JSON-LD and GeoJSON.

- `&format=jsonld`
- `Accept: application/ld+json`

##(Geo) JSON only

All resources with geographic information (objects, layers and endpoints) are returned as [GeoJSON](http://geojson.org/), all other data is normal JSON.

- `&format=json`
- `Accept: application/json`
