* The policy must define a name and a timeout used to recalculate streams ever x time.

```javascript
"name": "policy-demo",
"duration": 10000
```

* Input configuration contains all needed configurations to connect Twitter's input. At the moment only it is possible to define one input.

```javascript
"inputs": [
     {
         "name": "in-socket",
         "elementType": "com.stratio.sparkta.plugin.input.twitter.TwitterInput",
         "configuration": {
             "consumerKey": "YOUR_TWITTER_CONSUMER_KEY",
             "consumerSecret": "YOUR_TWITTER_CONSUMER_SECRET",
             "accessToken": "YOUR_TWITTER_ACCESS_TOKEN",
             "accessTokenSecret":"YOUR_TWITTER_ACCESS_TOKEN_SECRET"                
         }
     }
]
```

* It defines used dimensions bucketers assigning an alias. In our example we need these:
  * TwitterStatusBucketer
  * GeoHashBucketer

```javascript
"dimensions": [
       {
          "dimensionType": "com.stratio.sparkta.plugin.bucketer.twitter.status.TwitterStatusBucketer",
          "name": "status"
       },
       {
         "dimensionType": "com.stratio.sparkta.plugin.bucketer.geohash.GeoHashBucketer",
         "name": "geolocation"
       }
    ]
```

* Rollups are tables where totals for (combinations of) conditions are saved. A "summary table", that holds pre-aggregated values for all coditions you may need to fetch totals for.
In our case:
   * TwitterBucketer:
      * hashtags: number of words that starts with "#".
      * urls: number of urls contained in the tweet.
      * retweets: number of total retweets that other users have done.
   * GeoHashBucketer:
      * precision3: The map is splitted in tiles with a specific dimension. If two geolocations are in the same tile then the results of apply a hash function to both are the same.

```javascript
    "rollups": [
        {
            "dimensionAndBucketTypes": [
                {
                    "dimensionName": "status",
                    "bucketType": "hastags"
                },
                {
                    "dimensionName": "status",
                    "bucketType": "urls"
                },
                {
                    "dimensionName": "status",
                    "bucketType": "retweets"
                },
                {
                    "dimensionName": "geolocation",
                    "bucketType": "precision3"
                }
            ]
        }
    ]
```
* Output defines where data is saved. In our example we use MongoDB as storage. 
 An important fields in this configuration is  "multiplexer": if this field is true, all combinations of bucket types are calculated.
```javascript
 "outputs": [
        {
          "name": "out-mongo",
          "elementType": "com.stratio.sparkta.plugin.output.mongodb.MongoDbOutput",
          "configuration": {
            "clientUri" : "mongodb://localhost:27017",
            "dbName" : "sparkta",
            "multiplexer" : "true",
            "language" : "english",
            "timeField" : "eventTime",
            "timeDimension" : "",
            "textIndex" : "fullTextIndex",
            "granularity" : "day"
          }
        }
      ]
```