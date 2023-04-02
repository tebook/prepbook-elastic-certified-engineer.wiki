Welcome to the prepbook-elastic-certified-engineer wiki!

Here are the Answers to the Review Questions!!

##### 5.1	On ekcluster02, write a query to return movie names with the word “Love”. Also, highlight the matched word using <b> </b> tags.
```
GET movies/_search
{
  "highlight": {
    "pre_tags": [
      "<b>"
    ],
    "post_tags": [
      "</b>"
      ],
      "fields": {
        "movie-name": {}
      }
  }, 
  "query": {
    "match": {
      "movie-name": "Love"
    }
  }
}
```

##### 5.2	Write a query to return movies of the genre Action or Adventure, not having a budget of less than 100 million, and finally sort the results from max budget to min budget.
```
GET movies/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "range": {
            "budget-in-millions": {
              "lt": 100
            }
          }
        }
      ], 
      "should": [
        {
          "term": {
            "genre": {
              "value": "Action"
            }
          }
        },
        {
          "term": {
            "genre": {
              "value": "Adventure"
            }
          }
        }
      ],
      "minimum_should_match": 1
    }
  },
  "sort": [
    {
      "budget-in-millions": {
        "order": "desc"
      }
    }
  ]

}
```

##### 5.3	Create an alias for the movies index and give it the name films.
```
POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "movies",
        "alias": "films"
      }
    }
  ]
}
```




##### 5.4	Write a search template that will take a genre, critic rating, and size as parameters and return the hits. If no genre, critic rating, or size is provided, the default genre of Drama, a critic rating of greater than 50, and a size of 5 should be used.
GET movies/_search
```
PUT _scripts/moviesid
{
  "script": {
    "lang": "mustache",
    "source": {
      "query": {
        "bool": {
          "must": [
            {
              "wildcard": {
                "genre": {
                  "value": "{{gname}}{{^gname}}*{{/gname}}"
                }
              }
            },
            {
              "range": {
      "critic-rating": {
        "gt": 50
      }
    }
            }
            ]
        }
        
      },
      "size": "{{size}}{{^size}}5{{/size}}"
    }
  }
}

GET _render/template
{
  "id": "moviesid"
}

GET movies/_search/template
{
  "id": "moviesid"
}
```
