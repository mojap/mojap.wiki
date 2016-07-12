```
## Login
POST /api/login
#### Request
{
    "authId":"harsha1",
    "phoneNo":"123456789"
}

#### Response
{
  "__v": 0,
  "authId": "harsha6",
  "phoneNo": "12346",
  "_id": "5784864ab8fad6d438dc32f8"
}
````

```
## Create Activity

POST /api/activity/

#### Request

{
    "authId":"harsha",
    "dateTime":"2016-07-02T01:00:00.000Z",
    "beedCount":200
}

#### Response
{
  "__v": 0,
  "authId": "harsha",
  "dateTime": "2016-07-02T01:00:00.000Z",
  "_id": "5777566f864fb2521f5eebb4",
  "beedCount": 200,
  "prayerKey": "prayer"
}

```

```
# List Activity

GET /api/activity/:userName/:duration

example 
/api/activity/harsha/day
/api/activity/harsha/week

### Response
[
  {
    "_id": "577752dd12b4f48d198b1d7b",
    "authId": "harsha",
    "dateTime": "2016-07-08T05:00:00.000Z",
    "__v": 0,
    "beedCount": 110,
    "prayerKey": "prayer"
  },
  {
    "_id": "577752e912b4f48d198b1d7c",
    "authId": "harsha",
    "dateTime": "2016-07-08T04:00:00.000Z",
    "__v": 0,
    "beedCount": 110,
    "prayerKey": "prayer"
  }
]
```
