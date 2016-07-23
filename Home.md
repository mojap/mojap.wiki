```
#Dev URL: https://mojapdev.herokuapp.com
```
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
    "beedCountForDay":200
}

#### Response
{
  "__v": 0,
  "authId": "harsha",
  "dateTime": "2016-07-23T22:00:00.000Z",
  "_id": "5793f69d00171d0300f578f1",
  "beedCountForDay": 110,
  "beedCount": 110,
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
    "_id": "5793f69d00171d0300f578f1",
    "authId": "harsha",
    "dateTime": "2016-07-23T22:00:00.000Z",
    "__v": 0,
    "beedCountForDay": 110,
    "beedCount": 110,
    "prayerKey": "prayer"
  }
]
```
