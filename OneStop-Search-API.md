The OneStop API provides a RESTful Search endpoint for search and discovery of data. The following are some examples of well-formatted queries for interacting with the OneStop search endpoint:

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
},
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
},
 {
      "filters":[
             {
         "type":"facet",
         "name":"gcmdLocations",
         "values":[
            "Continent > North America"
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
      },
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
},
 {
      "sort":"title",
    
},
 {
      "page":{
      "max":10,
      "offset":10
   }    
},
 {
      "sort":"title",
      "page":{
      "max":25,
      "offset":10
   }    
},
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
},
 {
      "filters":[
             {
         "type":"excludeGlobal",
         "value":true
      }       
   ]    
}