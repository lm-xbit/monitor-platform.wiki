```
PUT xbit
{
  "mappings": {
    "geoData": {
      "properties": {
        "key": {
          "type": "string"
        },
        "time": {
          "type": "date"
        },
        "location": {
          "type": "geo_point",
          "lat_lon": true
        },
        "speed": {
          "type": "double"
        }
      }
    }
  }
}
```

* uid: user id.
* time: geographic location collected timestamp.
* location: the longitude and latitude of user location. lat_lon set true means lat and lon fields will be indexed separately and can be used for searching.
* speed: the user speed