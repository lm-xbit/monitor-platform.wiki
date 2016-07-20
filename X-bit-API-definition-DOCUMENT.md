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
     "password": xxx,
     "phonenumber": xxx
   }
   ```
2. Login:

   ```
   GET 
   https://hostname/rest/settings/login
   {
      "username": xxx,
      "password": xxx
   }
   ``` 
3. List user Info:
   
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
   POST
   https://hostname/rest/data/<key>
   {
       "status": 200,
       "message": "OK",
       "data":
       [
           {
               "timestamp": xxxx,
               "metrics": [{
                    "name": "metric1", "value": 123
                }, ...,  {
                    "name": "metricN", "value": 789
                }]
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
           "data": xxxx
       }   
   ]
   ```   
3. graph data
   
   ```
   GET
   https://hostname/rest/data/<key>
   {
       "status": 200,
       "data":
       [
           {
               "timestamp": xxx,
               "data": xxx,
               ...
           }
       ]
   }
   ```