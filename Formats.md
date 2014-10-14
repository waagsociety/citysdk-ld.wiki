The API supports the three following output formats. Setting the desired format can be done by using the `format` URL parameter, or by setting the `Accept` header.

##(Geo) JSON

This is the default output format. All resources with geographic information (objects, layers and endpoints) are returned as GeoJSON, all other data is normal JSON.

- `&format=json`
- `Accept: application/json`

## JSON-LD

- `&format=jsonld`
- `Accept: application/ld+json`

## RDF/Turtle

- `&format=turtle`
- `Accept: text/turtle`

Objects are serialized to Turtle with Ruby's [RDF::Turtle](https://github.com/ruby-rdf/rdf-turtle) - object data is only serialized if a valid JSON-LD context is available for the requested layer(s).
