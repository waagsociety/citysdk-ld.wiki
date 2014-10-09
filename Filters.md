Filters can be used to retrieve resources with selected attributes - for example, they can be used to:

- select all objects which geographically lie in a certain area,
- select all layers with a certain category,
- select all objects with certain key/value data.

Please note that filters only work for _plural_ URIs, e.g. `.../objects`, `.../layers`.

## Geographic filters

### `in`

- Name: `in`
- Resources: objects
- parameters:

Name         | Type            | Description
:------------|:----------------|:---------------------------------------------
`in`         | `cdk_id`        | Select objects geographically inside `cdk_id`

- Example: `/objects?in=admr.city.amsterdam`

### `contains`

- Name: `contains`
- Resources: objects, layers
- parameters:

Name         | Type            | Description
:------------|:----------------|:----------------------------------------------------
`contains`   | `cdk_id`        | Select objects which geographically contain `cdk_id`

- Example: `/objects?contains=gtfs.stop.21987`

### `
      bbox: {
        url_params: [:bbox],
        resources: [:objects, :layers]
      },

### `

      nearby: {
        url_params: [:lat, :lon],
        resources: [:objects, :layers]
      },

## Text filters

### `title`

      title: {
        url_params: [:title],
        resources: [:objects, :layers]
      },

## Data filters

      data: {
        url_params: /(?<layer>[\w_\.]+)::(?<field>.+)/,
        resources: [:objects]
      },

## Owner filters

      admin: {
        url_params: [:admin],
        resources: [:owners]
      },


## Layer filters

      authoritative: {
        url_params: [:authoritative],
        resources: [:layers]
      },
      category: {
        url_params: [:category],
        resources: [:layers]
      }

    }

    type: {
      url_params: [:type],
      resources: [:layers]
    }