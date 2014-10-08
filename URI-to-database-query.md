__DRAFT__

Internally, __all__ API requests are converted to a uniform data structure which combines URL parameters (such as the `query` parameter and some of its shorthands), the URI itself, HTTP headers and internal variables and constants. This data structure is used to do database queries, formatting and serialization.

```ruby
query = {
  method: 'GET',
  resource: 'objects',
  path: ['layers', 'gtfs.stops', 'objects'],

  params: {tijdzone=3829,

  config: {geom = yes, virtual_layer=[1, 2, 3, 4]},

  filters: [
    {
      filter: 'in',
      params: ['admr.nl.amsterdam']
    }
  ],

  data: {owner=tom@gmail.com, company=WAAg cosicyrty}
}
```


Example: `/layers/gtfs.stops/objects?in=admr.nl.amsterdam`

Draft of possible data structure:

```ruby
query = {
  method: 'GET',
  resource: 'objects',
  path: ['layers', 'gtfs.stops', 'objects'],
  filters: [
    {
      filter: 'in',
      params: ['admr.nl.amsterdam']
    }
  ]
}
```

Example: `/layers/osm/objects?in=admr.nl.amsterdam&osm::tourism=museum`

```ruby
query = {
  method: 'GET',
  resource: 'objects',
  path: ['layers', 'osm', 'objects'],
  filters: [
    {
      filter: 'in',
      params: {
        cdk_id: 'admr.nl.amsterdam'
      }
    },
    {
      filter: 'eq',
      params: {
        layer: 'osm',
        field: 'tourism',
        value: 'museum'
      }
    }
  ]
}
```

- `/objects`
- `/layers/osm/objects`
- `/objects/admr.nl.amsterdam`
- `/objects?in=admr.nl.amsterdam`
- `/layers/osm/objects?in=admr.nl.amsterdam`
- `/layers/gtfs.stops/objects?in=admr.nl.amsterdam`
- `/objects/gtfs.stop.082411/layers/gtfs.stops.now`
- `/objects?query={"layers":["osm","artsholland"]}`
- `/layers/osm/objects?query={"filters":[{"filter": "eq","params": ["tourism","museum"]}]}`
- `/layers/divv.parking.capacity/objects?query={"filters":[{"filter": "gt","params": ["freespace",10]}]}`




- `/layers/osm/objects?parking::capacity=0`
- `/layers/osm/objects?in=admr.nl.amsterdam`


- `/layers/osm/objects?query=[]&tijdzone=3&geom=tochmaarniet&doaskjdao`

filter = <resource, operator, parameters>

<objects, eq, parameters>

/layers/osm/objects?q={eq: {field:museum,value:tourism}

/objects?q={eq: {layer: osm,field:museum,value:tourism}

/objects?q={lt: {layer: rws.nap,field:waarde,value:10}

/objects?q={layer: ["osm", "streetlight"]}

/objects?q={name: "leidseplein"}

/objects?q={text: {layer: artsholland,field:*,treshold:0.8,value="mattheus passion"}

AND
/objects?q={op1:{},op2:{},op3:{}}

NOT:{op1, op2}
AND:{OR:{op1, op2}, OR:{op3, op4}}
OR:{op1, op2}
/objects?q={OR:{}

