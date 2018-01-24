The OneStop API provides a Search endpoint for search and discovery of data. The following are some examples of well-formatted queries for interacting with the OneStop `/onestop/api/search` resource endpoint. Note that either a POST or GET request with a correctly formatted JSON request body ([v1.3](https://github.com/cedardevs/onestop/blob/release/1.x/api/src/main/resources/onestop-request-schema.json), [v2.0](https://github.com/cedardevs/onestop/blob/master/api-search/src/main/resources/onestop-request-schema.json)) will work:

## Query Collections

Querying for collection records containing the word 'temperature':

``` json
 {
      "queries":[
             {
         "type":"queryText",
         "value":"temperature"
      }       
   ]    
}
```

A query searching for multiple terms can be submitted:

``` json
 {
      "queries":[
             {
         "type":"queryText",
         "value":"temperature"
      },
             {
         "type":"queryText",
         "value":"pressure"
      }       
   ]    
}
```

When providing multiple queryText objects in your search request, keep in mind that they will be combined with a logical AND. A single queryText can be supplied to accomplish the same logical combination (`temperature AND pressure`). Some helpful hints on available operators are in the next section.

### Query Tips
* Wrap a search phrase in double quotes for an exact match. Note that capitalization is ignored. 
  - Example: `"sea surface temperature"`

* Use `+` to indicate that a search term must appear in the results and `-` to indicate that it must not. Terms without a `+` or `-` are considered optional. This causes `-` characters within terms to be ignored; use double quotes to search for a term with a hyphen in it. 
  - Example: `temperature pressure +air -sea`

* Using `AND`, `OR`, and `AND NOT` provides similar logic to `+` and `-`, but they introduce operator precedence which makes for a more complicated query structure. The following example gives the same results as the previous one.
  - Example: `((temperature AND air) OR (pressure AND air) OR air) AND NOT sea`

* The title, description, and keywords of a data set's metadata can be searched directly by appending the field name and a colon to the beginning of your search term (remember -- no spaces before or after the colon and wrap multi-word terms in parentheses). Exact matches can be requested here as well.
  - Example: `description:lakes`
  - Example: `title:"Tsunami Inundation"`
  - Example: `keywords:(ice deformation)`

## Facets Query

All collection queries will have the option to return relevant facets as well. Facets assist by providing relevant categories and values for further filtering your search. To enable facets, add "facets: true" at the top-level of your query object:

``` json
 {
      "queries":[
             {
         "type":"queryText",
         "value":"temperature"
      }       
   ],
      "facets":true    
}
```


To search on a returned facet, either alone or in combination with other criteria:

``` json 
{
      "filters":[
             {
         "type":"facet",
         "name":"gcmdScience",
         "values":[
            "Atmosphere"
         ]
      }       
   ]    
}
```

## Date Range Query

Date ranges may be specified alone or in conjunction with other search criteria. Date formats follow the ISO 8601 format as listed in the example below. A valid date query may contain only the "before" or "after" value, or both:

``` json
 {
      "filters":[
             {
         "type":"datetime",
         "before":"2016-06-15T20:20:58Z",
         "after":"2015-09-22T10:30:06.000Z"
      }       
   ]    
}
```

## Geospatial Query

The OneStop API supports geospatial queries using both point and bounding box queries. Valid Longitude values
(X-coordinates) are between -180 and +180, valid Latitude values (Y-values) are between -90 and +90 degrees:

Point Query

``` json
 {
      "filters":[
             {
         "type":"geometry",
         "relation":"contains",
         "geometry":{
            "type":"Point",
            "coordinates":[
               22.123,
               -45.245
            ]
         }
      }       
   ]    
}
```


Bounding box query
``` json
 {
      "filters":[
             {
         "type":"geometry",
         "relation":"intersects",
         "geometry":          {
            "type":"Polygon",
            "coordinates":[
               [
                  [
                     -5.99,
                     45.99
                  ],
                  [
                     -5.99,
                     36.49
                  ],
                  [
                     36.49,
                     30.01
                  ],
                  [
                     36.49,
                     45.99
                  ],
                  [
                     -5.99,
                     45.99
                  ]
               ]
            ]
         }          
      }       
   ]    
}
```

It may be desirable to exclude results which geospatially cover the whole earth. To do this, use the following filter criteria:

``` json
 {
      "filters":[
             {
         "type":"excludeGlobal",
         "value":true
      }       
   ]    
}
```

## Putting it all Together

An example of combining multiple search criteria:

``` json
 {
      "queries":[
             {
         "type":"queryText",
         "value":"temperature"
      }       
   ],
      "filters":[
             {
         "type":"facet",
         "name":"gcmdScience",
         "values":[
            "Oceans"
         ]
      },
             {
         "type":"datetime",
         "before":"2016-06-15T20:20:58Z",
         "after":"2015-09-22T10:30:06.000Z"
      },
             {
         "type":"geometry",
         "relation":"contains",
         "geometry":{
            "type":"Point",
            "coordinates":[
               22.123,
               -45.245
            ]
         }
      }       
   ],
      "page":{
      "max":100,
      "offset":0
   }    
}
```

## Query Granules 
Once a collection has been identified, you can search against granule records using the collection identifier.

Below is an example querying for granule records referencing a collection identifier e.g. gov.noaa.ngdc:NOS_Hydrographic_Survey_Collection:

``` json
{
  "queries": [
    {
      "type": "queryText",
      "value": "hydrographic surveys"
    }
  ],
  "filters": [
    {
      "type": "geometry",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -82.760009765625,
              -37.03763967977139
            ],
            [
              -82.760009765625,
              48.32703913063476
            ],
            [
              97.591552734375,
              48.32703913063476
            ],
            [
              97.591552734375,
              -37.03763967977139
            ],
            [
              -82.760009765625,
              -37.03763967977139
            ]
          ]
        ]
      }
    },
    {
      "type": "datetime",
      "after": "2000-01-01T00:00:00Z",
      "before": "2018-01-24T00:00:00Z"
    },
    {
      "type": "collection",
      "values": [
        "gov.noaa.ngdc:NOS_Hydrographic_Survey_Collection"
      ]
    }
  ],
  "facets": false,
  "page": {
    "max": 20,
    "offset": 0
  }
}
```

