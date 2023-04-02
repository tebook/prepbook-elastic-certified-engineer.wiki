Welcome to the prepbook-elastic-certified-engineer wiki!

Here are the Answers to the Review Questions!!

### Data Management

#### 2.1	Upload the movie-rating CSV file using Data Visualizer to create a movies index with 2 replicas and 3 shards on ekcluster01.
Go to Machine Learning -> Data Visualizer -> Import
  
![image](https://user-images.githubusercontent.com/99671188/229367246-b6cf5371-dbfc-4814-ac4c-72474301e689.png)

![image](https://user-images.githubusercontent.com/99671188/229367258-a193a1af-add5-4b5f-8cb0-8b5f3689d66d.png)

![image](https://user-images.githubusercontent.com/99671188/229367269-0082cbca-05d8-4d88-9f92-6c9f1b4351f4.png)

![image](https://user-images.githubusercontent.com/99671188/229367280-95917df4-860e-4259-aa68-01255febc6a9.png)

   
#### 2.2	Create an index template for a data-stream(demologs), with the following conditions:
* 	All the string fields should be indexed as text.
* 	The number of shards should be 1 with 2 replicas.
* 	The priority of the index should be 501.
* 	Create an ip field to store IP addresses as ip data type.


```
PUT _index_template/demologs
{
  "index_patterns": [
    "demologs"
    ],
    "priority": 501,
    "data_stream": {},
    "template": {
       "settings": {
    "number_of_replicas": 2,
    "number_of_shards": 1
    }
  , "mappings": {
    "properties": {
      "ip": {
        "type": "ip"
      }
    },
    "dynamic_templates": [
      {
        "string2text": {
          "match_mapping_type": "string",
          "mapping": {
            "type": "text"
          }
        }
      }
      ]
  }
    }
}
PUT _data_stream/demologs
GET _data_stream
```

#### 2.3	Create an ILM policy that will move the data to the warm phase after 2 mins, move the data to the cold phase after 10 mins and delete it after 18 mins.
```
PUT _ilm/policy/ques
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "set_priority": {
            "priority": 100
          },
          "rollover": {
            "max_age": "2m",
            "max_primary_shard_size": "10gb"
          }
        }
      },
      "cold": {
        "min_age": "10m",
        "actions": {
          "set_priority": {
            "priority": 0
          }
        }
      },
      "delete": {
        "min_age": "18m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```
#### 2.4	Create a datastream resource with the name demologs, and add the following log documents.
```
{
"@timestamp" : "2020-04-20T09:03:25.877Z",
"ip" : "185.124.182.126",
"@message" : "185.124.182.126 - - [2015-05-18T09:03:25.877Z] \"GET /canhaz/gemini-7.gif
HTTP/1.1\" 404 804 \"-\" \"Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421
Firefox/6.0a1\""
}
{
"@timestamp" : "2015-05-18T12:28:25.013Z",
"ip" : "79.1.14.87",
"@message" : "79.1.14.87 - - [2015-05-18T12:28:25.013Z] \"GET /canhaz/james-mcdivitt.gif
HTTP/1.1\" 200 774 \"-\" \"Mozilla/5.0 (X11; Linux i686) AppleWebKit/534.24 (KHTML, like
Gecko) Chrome/11.0.696.50 Safari/534.24\""
}
```


```
PUT demologs/_create/1
{
  "@timestamp" : "2020-04-20T09:03:25.877Z",
"ip" : "185.124.182.126",
"@message" : "185.124.182.126 - - [2015-05-18T09:03:25.877Z] \"GET /canhaz/gemini-7.gif HTTP/1.1\" 404 804 \"-\" \"Mozilla/5.0 (X11; Linux x86_64; rv:6.0a1) Gecko/20110421 Firefox/6.0a1\""
}
PUT demologs/_create/2
{
"@timestamp" : "2015-05-18T12:28:25.013Z",
"ip" : "79.1.14.87",
"@message" : "79.1.14.87 - - [2015-05-18T12:28:25.013Z] \"GET /canhaz/james-mcdivitt.gif HTTP/1.1\" 200 774 \"-\" \"Mozilla/5.0 (X11; Linux i686) AppleWebKit/534.24 (KHTML, like Gecko) Chrome/11.0.696.50 Safari/534.24\""
}
GET demologs/_search
```
### Data Processing

#### 3.1	In the movies index, few of the movies have a # in movie-name like Ni#ne, create a new index movies-updated that should be able to run the query below and return a hit on movie-name Nine. Also, movies-updated should not have the critic-rating and audience-rating fields.

#### GET movies-updated/_search{"query": {"match": {"movie-name": "Nine"}}}
```
PUT movies-updated
{
  "mappings": {
    "properties": {
      "movie-name": {
        "type": "text",
        "analyzer": "hash"
      }
    }
  }, 
  "settings": {
    "analysis": {
      "analyzer": {
        "hash": {
          "type": "custom",
          "tokenizer": "standard",
          "char_filter": "hashchar"
        }
      },
      "char_filter": {
        "hashchar": {
          "type": "mapping",
          "mappings": ["# => "]
        }
      }
    }
  }
}
```
Create pipeline from the Kibana GUI

![image](https://user-images.githubusercontent.com/99671188/229367681-394bd6ae-ef5c-4b69-86a8-84ffa193a140.png)
```
POST _reindex
{
  "source": {
    "index": "movies"
  },
  "dest": {
    "index": "movies-updated",
    "pipeline": "fieldsremove"
  }
}
```
Verify:
![image](https://user-images.githubusercontent.com/99671188/229366298-4d170804-59fe-4627-b384-8d49d72f5875.png)

 
#### 3.2	Create an index movies-with-critic-rating using movies-updated as the source index, movies-with-critic-rating must have all the fields that movies-updated has along with the critic-rating field. Also, the release-year field should be of type date.
```
PUT movies-with-critic-rating
{
  "mappings": {
    "properties": {
      "release-year": {
        "type": "date"
      }
    }
  }
}
PUT _enrich/policy/add
{
  "match": {
    "indices": "movies",
    "match_field": "genre",
    "enrich_fields": ["critic-rating"]
  }
}

POST _enrich/policy/add/_execute
PUT _ingest/pipeline/fieldadd
{
  "description": "addandremove"
  , "processors": [
    {
      "enrich": {
        "policy_name": "add",
        "field": "genre",
        "target_field": "criticinfo"
      }
    },
    {
      "rename": {
        "field": "criticinfo.critic-rating",
        "target_field": "critic-rating"
      }
    },
    {
      "remove": {
        "field": "criticinfo"
      }
    }
  ]
}
POST _reindex
{
  "source": {
    "index": "movies-updated"
  },
  "dest": {
    "index": "movies-with-critic-rating",
    "pipeline": "fieldadd"
  }
}
GET movies-with-critic-rating/_search
```

#### 3.3	Copy the index movies from ekcluster01 to ekcluster02.
On ekcluster02:
```
POST _reindex
{
  "source": {
    "remote": {
      "host": "https://192.168.23.130:9200",
      "username": "elastic",
      "password": "elastic"
    },
    "index": "movies"
  },
  "dest": {
    "index": "movies"
  }
}
```

### Cluster Management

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
### Searching Data	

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
### Developing Search Applications	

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
