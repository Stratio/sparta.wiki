* The policy must define a name and a timeout used to recalculate streams ever x time.

```javascript
"name": "policy-demo",
"duration": 10000
```

* Input general configuration: it contains all needed configurations to connect Twitter's input. At the moment only is possible to define one input.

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

* Rollups tables are tables where totals for (combinations of) conditions are saved. A "summary table", that holds pre-aggregated values for all coditions you may need to fetch totals for.
In our case:
   * TwitterBucketer:
      * hashtags: number of words that starts with "#".
      * urls: number of urls contained in the tweet.
      * retweets: number of total retweets that other users have done.
   * GeoHashBucketer:
      * precision3: The map is splitted in tiles with a specific dimension. If two geolocations are in the same tile then the results of apply a hash function to both are exactly equals.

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
                "dimensionName": "status",
                "bucketType": "fulltext"
              },
              {
                "dimensionName": "geolocation",
                "bucketType": "precision3"
              },
              {
                "dimensionName": "wordsN",
                "bucketType": "identity"
              }
            ]
        }
    ]
```
