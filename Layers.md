## URI structure

The following request are allowed on the `/layers` endpoint. The data column specifies the object expected in the request's body data. All `PUT`, `POST`, `PATCH` and `DELETE` operations require [authentication](Authentication).

URI                                   | Data            | Description
:-------------------------------------|:----------------|:-------------------------------------------------------
`GET /layers`                         |                 | Return all layers
`POST /layers`                        | Layer           | Create new layer
`GET /layers/:layer`                  |                 | Return single layer
`PATCH /layers/:layer`                | Layer           | Edit a layer
`DELETE '/layers/:layer/`             |                 | Delete a layer
`GET /layers/:layer/owners`           |                 | Return all owners associated with single layer
`GET /layers/:layer/@context`         |                 | Return JSON-LD context of single layer
`PUT /layers/:layer/@context`         | JSON-LD context | Overwrite JSON-LD context of single layer
`GET /layers/:layer/objects`          |                 | Return all objects with data on single layer
`DELETE /layers/:layer/objects`       |                 | Delete all objects from a single layer
`POST /layers/:layer/objects`         | Object(s)       | Create one or more objects with data on single layer, and/or add data to existing objects
`PATCH /layers/:layer/objects`        | Object(s)       | Edit one or more objects and data on single layer
`GET /layers/:layer/objects/:cdk_id`  |                 | Return metadata of single layer on single object
`GET /layers/:layer/fields`           |                 | Return all fields of single layer
`POST /layers/:layer/fields`          | Field(s)        | Create one or more new fields for single layer
`GET /layers/:layer/fields/:field`    |                 | Return single field of single layer
`PUT /layers/:layer/fields/:field`    | Field           | Overwrite single field on single layer
`PATCH /layers/:layer/fields/:field`  | Field           | Edit single field on single layer
`DELETE /layers/:layer/fields/:field` |                 | Delete a single field on single layer

## Data

### Layer

Field           | Optional | Type             | Description
:---------------|:---------|:-----------------|:-------------------------------------
`name`          |          | String           | Layer name of layer - must be alphanumeric
`title`         |          | String           | Title
`description`   |          | String           | Description
`dataSources`   |          | Array of strings | Layer's data sources - array of URLs
`category`      |          | String           | One of the following categories: `geography`, `natural`, `cultural`, `civic`, `tourism`, `mobility`, `administrative`, `environment`, `health`, `education`, `security`, `commercial`
`subcategory`   |          | String           | Subcategory
`licence`       |          | String           | Name of license, or link to licence
`owner`         | Yes      | String           | Owner name
`authoritative` | Yes      | Boolean          | Whether layer can be used as authoritative base layer
`rdf_type`      | Yes      | String           | Owner of the new layer - if omitted, authenticated owner is used
`@context`      | Yes      | JSON object      | JSON-LD context - see [semantic data](Semantic-data) page
`fields`        | Yes      | Array of fields  | Layer's fields - see [semantic data](Semantic-data) page

Example:

```json
{
  "name": "amsterdam.streetlights",
  "owner": "municipality",
  "title": "Street lights",
  "description": "All street lights in Amsterdam",
  "dataSources": ["http://www.amsterdam.nl/data/streetlights"],
  "category": "civic",
  "subcategory": "streetlights",
  "rdf_type": "osm:StreetLight",
  "licence": "Public domain",
  "fields": [
    {
      "name": "height",
      "type": "xsd:integer",
      "description": "Height of street light"
    }
  ],
  "@context": {
    "height": "xsd:integer"
  }
}
```

#### Authoritative layers

__TODO:__ explain!

### Field

Field                | Optional | Type   | Description
:--------------------|:---------|:-------|:-------------------------------------
`name`               |          | String | Field's name
`type`               |          | String | Type/class of objects in layer - [`rdf_type`](http://www.w3.org/TR/rdf-schema/#ch_type)
`unit`               | Yes      | String | URI of unit
`lang`               | Yes      | String | Language (only for string types) - [`xml:lang`](http://www.w3.org/TR/REC-rdf-syntax/#section-Syntax-languages)
`equivalentProperty` | Yes      | String | [`owl:equivalentProperty`](http://www.w3.org/TR/owl-ref/#equivalentProperty-def)
`description`        | Yes      | String | Description

Example:

```json
{
  "name": "height",
  "type": "xsd:integer",
  "unit": "cdk:units/meter",
  "equivalentProperty": "schema:height",
  "description": "Height of street light post in meters"
}
```

See [semantic data](Semantic-data) page for more details about fields.

### JSON-LD Context

See [semantic data](Semantic-data) page for more details about the JSON-LD context.

### Object

See [Layers](Objects#object) page.