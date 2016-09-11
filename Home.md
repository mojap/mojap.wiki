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
  "_id": "5784864ab8fad6d438dc32f8",
  "authId": "harsha",
  "phoneNo": "1234567890",
  "__v": 0,
  "totalBeeds": 215
}
````

```
## Create Activity

POST /api/activity?offset=timeZoneName

e.g /api/activity?offset=America/Los_Angeles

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
# Reset Activity
POST /api/activity/reset?offset=timeZoneName
e.g./api/activity/reset?offset=America/Los_Angeles

{
    "authId":"harsha"
}

###Response
{
  "ok": 1,
  "n": 2(count of records removed)
}
```

```
# List Activity
get the beadcount for each timeperiod, client provides the timezone offset in req params. 

GET /api/activity/:userName/:duration?offset={value}

example 
/api/activity/harsha/day?offset=-7
/api/activity/harsha/week?offset=-7
/api/activity/harsha/monthoffset=-7

### Response
####Daily Response
{
  "value": [
    {
      "dateTime": "2016-07-29T18:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T19:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T20:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T21:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T22:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T23:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T01:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T02:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T03:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T04:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T05:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T06:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T07:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T08:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T09:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T10:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T11:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T12:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T13:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T14:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T15:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T16:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T17:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T18:00:00+00:00",
      "beedCount": 0
    }
  ]
}

####Weekly/Monthly response
{
  "value": [
    {
      "dateTime": "2016-07-23T00:00:00+00:00",
      "beedCount": 110
    },
    {
      "dateTime": "2016-07-24T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-25T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-26T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-27T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-28T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-29T00:00:00+00:00",
      "beedCount": 0
    },
    {
      "dateTime": "2016-07-30T00:00:00+00:00",
      "beedCount": 0
    }
  ],
  "highestActivity": {
    "dateTime": "2016-07-23T00:00:00+00:00",
    "beedCount": 110
  }
}
```
```
# Create Report
POST /api/report/create

{
    "reporter":authId of the user
    "reportDetails":Description of the issue/feedback
}

e.g.
{
    "reporter":"harsha",
    "reportDetails":"Test report deatils"
}

###Response
Report Object
{
  "__v": 0,
  "reporter": "harsha",
  "reportDetails": "Test report deatils",
  "_id": "57d50bccea6785ab0a9b7081",
  "createdDate": "2016-09-11T07:46:20.804Z",
  "reportType": "issue",
  "reportStatus": "new"
}

```

```
# Create Report
POST /api/install

{
	"authId":"harsha",
	"token":"gag%ass^ghb12",
	"type":"gcm"
}

###Response
{
  "ok": 1,
  "nModified": 1,
  "n": 1
}

```