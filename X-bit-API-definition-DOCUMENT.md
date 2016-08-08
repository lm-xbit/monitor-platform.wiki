# X-bit API definition DOCUMENT

## Introduction
This doc is to define the RESTFul API of V1 x-bit

## architecture
![architecture](https://github.com/lm-xbit/monitor-platform/blob/master/resources/img/v1-architecture.png)

## APIs
#### User Manager

1. Register
   
   ```
   POST 
   https://hostname/rest/settings/register
   {
     "username": xxx,
     "password": xxx
   }
   ```
   ie:
   ```
   https://52.197.83.138/rest/settings/register
   {
       "username": "robin.deng",
       "password": "xxxxxxxxxx"
   }
   ```
2. Login:

   ```
   POST
   https://hostname/rest/settings/login
   {
      "username": xxx,
      "password": xxx
   }
   ``` 
   Response:
   ```
   {
       "status": 200,
       "errmsg": "OK",
       "data": {
           "id": 1
       }
   }
   ```
3. List user Info:
   (We can use session or basic authentication)
   ```
   GET 
   https://hostname/rest/settings/user/<id>
   {
       "status": 200,
       "data": 
       {
           "username": xxx,
           "userKeys":
           [
               "key1",
               "key2",
               ...
           ]
       }
   }
   ```
4. Update User Info

   ```
   PUT 
   https://hostname/rest/settings/user/<id>
   {
       "password": xxx,
       "userKeys":
       [
           "key1",
           "key2",
           ...
       ]
   }
   ```
4. Delete a user
   
   ```
   DELETE
   https://hostname/rest/settings/user/<id>
   {
       "status": 200
   }
   ```

#### Data API

1. raw data

   ```
   GET
   https://hostname/rest/data/<key>
   {
       "status": 200,
       "message": "OK",
       "data":
       [
           {
               "timestamp": xxxx,
               "location": {
                   "latitude": xxx,
                   "longitude": xxx,
                   "altitude": xxx,
                   "ccuracy":xxx
               }
           }
       ]
   }
   ```
2. upload data

   ```
   POST 
   https://hostname/rest/data/<key>
   [
       {
           "timestamp": xxxx,
           "metrics": [{
                "name": "metric1", "value": 123
            }, 
            ...,  
            {
                "name": "metricN", "value": 789
            }]
       }
   ]
   
   ```   
3. graph data
   
   ```
   GET
   https://hostname/rest/data/<key>
   {
       "status": 200,
       "message": "OK",
       "data":
       [
           {
               "timestamp": xxxx,
              "location": {
                   "latitude": xxx,
                   "longitude": xxx,
                   "altitude": xxx,
                   "ccuracy":xxx
               }
           }
       ]
   }
   ```
   ie.
   ```
   http://xbit:8080/rest/data/mobile-tracking
   {
  "status": 200,
  "message": "OK",
  "data": [
    {
      "id": "AVZQzCReGwcl3U52zroz",
      "timestamp": 1470234371135,
      "location": {
        "lon": 120,
        "lat": 42,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCReGwcl3U52zro0",
      "timestamp": 1470234371136,
      "location": {
        "lon": 128,
        "lat": 46,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCRgGwcl3U52zro5",
      "timestamp": 1470234371133,
      "location": {
        "lon": 118,
        "lat": 41,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCRgGwcl3U52zro6",
      "timestamp": 1470234371135,
      "location": {
        "lon": 122,
        "lat": 43,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCReGwcl3U52zroy",
      "timestamp": 1470234371137,
      "location": {
        "lon": 132,
        "lat": 48,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCRfGwcl3U52zro2",
      "timestamp": 1470234371136,
      "location": {
        "lon": 130,
        "lat": 47,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCRfGwcl3U52zro4",
      "timestamp": 1470234371138,
      "location": {
        "lon": 134,
        "lat": 49,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCReGwcl3U52zro1",
      "timestamp": 1470234371112,
      "location": {
        "lon": 116,
        "lat": 40,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCRfGwcl3U52zro3",
      "timestamp": 1470234371136,
      "location": {
        "lon": 126,
        "lat": 45,
        "speed": 1
      }
    },
    {
      "id": "AVZQzCReGwcl3U52zrox",
      "timestamp": 1470234371135,
      "location": {
        "lon": 124,
        "lat": 44,
        "speed": 1
      }
    }
  ]
}
   ```