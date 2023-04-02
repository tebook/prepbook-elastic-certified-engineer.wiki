Welcome to the prepbook-elastic-certified-engineer wiki!

Here are the Answers to the Review Questions!!

#### 4.1	On ekcluster02, create an index avengers02 and insert the following documents:
#### {"superhero": "Hulk"}
```

PUT avengers02/_doc/1
{
  "superhero": "Hulk"
}
GET avengers02/_search
```

#### 4.2	On ekcluster01, create a follower index by the name avengers01 following the leader index avengers02 on ekcluster02.
 
![image](https://user-images.githubusercontent.com/99671188/229365676-2882d3b9-02a5-4c2a-8d25-5106ed09b245.png)
![image](https://user-images.githubusercontent.com/99671188/229365699-d04fabd8-baf7-46ec-beaa-0ec87bfe52bf.png)
![image](https://user-images.githubusercontent.com/99671188/229365706-847fd241-b498-4339-93f9-748f656d5da3.png)

 
#### 4.3	On ekcluster02, create a snapshot for movies index as movies_backup, and restore it as movies_restored_1.
```
PUT _snapshot/backups/movie_backup?wait_for_completion=true
{
  "indices": "movies"
}
DELETE movies
POST _snapshot/backups/movie_backup/_restore
{
  "indices": "movies", 
  "rename_pattern": "(.+)"
  , "rename_replacement": "movies_restored_1"
}
GET movies_restored_1
```
#### 4.4	On ekcluster02, mount the snapshot movie_backup as movie_snapshot and ensure this query returns a hit.
#### GET movie_snapshot/_search{"query": {"match": {"movie-name": "Horrible Bosses"}}}
```
POST _snapshot/backups/movie_backup/_mount?wait_for_completion=true
{
  "index": "movies",
  "renamed_index": "movie_snapshot",
"index_settings": {
"index.number_of_replicas": 2
},
"ignore_index_settings": [ ]
}

GET movie_snapshot/_search
Verify:
![image](https://user-images.githubusercontent.com/99671188/229365727-bb54dfe1-ae89-4e73-9349-361be700191c.png)

```


#### 5.1	On ekcluster01, write a query to search for all the movies where the genre is Comedy, critic rating greater than 60, and audience rating greater than 50.

```
GET movies/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "term": {
            "movie-name": {
              "value": "Comedy"
            }
          }
        },
        {
          "range": {
            "critic-rating": {
              "gt": 60
            }
          }
        },
        {
          "range": {
            "audience-rating": {
              "gt": 50
            }
          }
        }
      ]
    }
  }
}
```
#### 5.2	On ekcluster02, write a query on the movies index on both clusters. The query should return movies where the budget-in-millions is greater than 5, and the genre should be either Drama or Romance.
```
GET ekcluster01:movies,movies/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "range": {
            "budget-in-millions": {
              "gt": 5
            }
          }
        }
      ], 
      "should": [
        
        {
          "term": {
            "genre": {
              "value": "Drama"
            }
          }
        },
        {
          "term": {
            "genre": {
              "value": "Romance"
            }
          }
        }
      ],
      "minimum_should_match": 1
    }
    
  }
}

```
#### 5.3	Write a query to return movies where the critic rating is greater than 60 and the genre is either Action or Drama, but Action movies should get preference.
```
GET _search
{
  "query": {
    "bool": {
      "must": [
        {
          "range": {
            "critic-rating": {
              "gt": 60
            }
          }
        }
      ],
      "should": [
        {
          "term": {
            "genre": {
              "value": "Action",
              "boost": 4
            }
          }
        },
        {
          "term": {
            "genre": {
              "value": "Drama"
            }
          }
        }
      ]
    }
  }
}
```
#### 5.4	Write a query to return the count of movies for each genre in the movies index.
```
GET movies
GET movies/_search
{
  "size": 0, 
  "aggs": {
    "genre": {
      "terms": {
        "field": "genre",
        "size": 10
      }
    }
  }
  
}
```
#### 5.5	Write a query to return the average budget of each genre sorted from highest to smallest.
```
GET movies/_search
{
  "size": 0, 
  "aggs": {
    "genre": {
      "terms": {
        "field": "genre",
        "size": 10,
        "order": {
          "avgbudget": "desc"
        }
      },
      "aggs": {
        "avgbudget": {
          "avg": {
            "field": "budget-in-millions"
          }
        }
      }
    }
  }
}
```

##### 6.1	On ekcluster02, write a query to return movie names with the word “Love”. Also, highlight the matched word using <b> </b> tags.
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

##### 6.2	Write a query to return movies of the genre Action or Adventure, not having a budget of less than 100 million, and finally sort the results from max budget to min budget.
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

##### 6.3	Create an alias for the movies index and give it the name films.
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




##### 6.4	Write a search template that will take a genre, critic rating, and size as parameters and return the hits. If no genre, critic rating, or size is provided, the default genre of Drama, a critic rating of greater than 50, and a size of 5 should be used.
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
