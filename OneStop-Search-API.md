The OneStop API provides a RESTful Search endpoint for search and discovery of data. The following are some examples of well-formatted queries for interacting with the OneStop search endpoint:

## Query Text 

Querying for records containing the word 'temperature:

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

It may be desirable to exclude some results which geospatially cover the whole earth. To do this, use the following filter criteria:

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
      "sort":"title",
      "page":{
      "max":100,
      "offset":0
   }    
}
```



