1. First the policy must define a name and a timeout used to recalculate streams ever x time.
```javascript
"name": "policy-demo",
"duration": 10000
```
2. Input general configuration: it contains all needed configurations to connect Twitter's input. At the moment only is possible to define one input.

```javascript
"inputs": [
     {
         "name": "in-socket",
         "elementType": "com.stratio.sparkta.plugin.input.twitter.TwitterInput",
         "configuration": {
             "consumerKey": "YOUR_CONSUMER_KEY",
             "consumerSecret": "YOUR_CONSUMER_SECRET",
             "accessToken": "YOUR_ACCESS_TOKEN",
             "accessTokenSecret":"YOUR_ACCESS_TOKEN_SECRET"                
         }
     }
]
```

3. It defines used dimensions bucketers assigning an alias. In our example we need these:
  * TwitterStatusBucketer
  * GeoHashBucketer


