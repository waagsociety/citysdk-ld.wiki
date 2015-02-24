## URI structure: Objects

The following request are allowed on the `/objects` endpoint. The data column specifies the object expected in the request's body data. All `PUT`, `POST`, `PATCH` and `DELETE` operations require [authentication](Authentication).

URI                                     | Data        | Description
:---------------------------------------|:------------|:-------------------------------------------------
`GET /objects`                          |             |Return all objects
`GET /objects/:cdk_id`                  |             |Get a single object
`PATCH /objects/:cdk_id`                | Object      |Edit a single object
`DELETE /objects/:cdk_id`               |             |Delete a single object
`GET /objects/:cdk_id/layers`           |             |Get all layers that contain data of single object
`GET /objects/:cdk_id/layers/:layer`    |             |Return all data on single layer of single object
`POST /objects/:cdk_id/layers/:layer`   | Object data |Add data on layer to single object
`PUT /objects/:cdk_id/layers/:layer`    | Object data |Overwrite data on layer to single object
`PATCH /objects/:cdk_id/layers/:layer`  | Object data |Update data on layer to single object
`DELETE /objects/:cdk_id/layers/:layer` |             |Remove data on layer from single object

## Data

### Object

#### New objects

One can create one or more new objects with the following URI:

    POST /layers/:layer/objects

The request's body data must contain either

-  a _FeatureCollection_ containing __one or more__ _Features_, or
-  a single _Feature_.

See the [GeoJSON specification](http://geojson.org/geojson-spec.html#introduction) for more information about Features and FeatureCollections.

Each Feature must be of the following form:

```json
{
  "type": "Feature",
  "properties": {
    "id": "1",
    "title": "Feature 1",
    "data": {
      "key": "value"
    }
  },
  "geometry": {
    "type": "Point",
    "coordinates": [4.87930, 52.36469]
  }
}
```

- Each Feature must be of `"type": "Feature"`.
- A valid geometry must be present - GeometryCollections are not supported. Use one of the following [geometry types](http://geojson.org/geojson-spec.html#geometry-objects): Point, MultiPoint, LineString, MultiLineString, Polygon, MultiPolygon
- The `properties` object must contain the following keys:
   - `id` - must be alphanumeric, and unique accross the layer.
   - `data` - unnested key/value object, see [section](#object-data) below for details.
   - `title` is _optional_ - any valid UTF-8 string

FeatureCollection example:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "id": "1",
        "title": "Object 1",
        "data": {
          "key": "value"
        }
      },
      "geometry": {
        "type": "Point",
        "coordinates": [4.87930, 52.36469]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "id": "2",
        "title": "Object 2",
        "data": {
          "key": "value"
        }
      },
      "geometry": {
        "type": "Point",
        "coordinates": [5.10177, 52.09132]
      }
    }
  ]
}
```

#### Editing a single object

One can edit a single object with the following URI:

    PATCH /objects/:cdk_id

When editing a single object, the request's body data must contain either

- a `FeatureCollection` containing __one__ `Feature`, or
- a single `Feature`.

With a `PATCH` request, it's possible to edit the title, geometry, and data of an object (or a combination thereof).

Example:

```json
{
  "type": "Feature",
  "properties": {
    "data": {
      "key": "value",
    }
  },
  "geometry": {
    "type": "Point",
    "coordinates": [4.87930, 52.36469]
  }
}
```

#### Editing multiple objects

And it's possible to edit multiple objects with:

    PATCH /layers/:layer/objects

To edit multiple objects, the request's body data must contain either

-  a `FeatureCollection` containing __one or more__ `Feature`s, or
-  a single `Feature``.

Each Feature __must contain__ a `cdk_id` property in the `properties` object.

Example:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "cdk_id": "layer1.object1",
        "title": "Object 1",
        "data": {
          "key": "value"
        }
      },
      "geometry": {
        "type": "Point",
        "coordinates": [4.87930, 52.36469]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "cdk_id": "layer1.object2",
        "title": "Object 2",
        "data": {
          "key": "value"
        }
      },
      "geometry": {
        "type": "Point",
        "coordinates": [5.10177, 52.09132]
      }
    }
  ]
}
```

### Object data

Object data must always be unnested JSON, arrays and JSON objects as values are not permitted.

Example:

```json
{
  "key1": "value",
  "key2": true,
  "key3": "2002-01-15",
  "key4": 5
}
```

- A `POST` request will add new data to an existing object on a specified layer,
- a `PUT` request will overwrite all existing data on a single layer and existing object, while
- a `PATCH` request will only change the keys present in the request's JSON data.
