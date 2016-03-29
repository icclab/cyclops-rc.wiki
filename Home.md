# Cyclops RC Wiki

Read Configuration guide for:
* Variable documentation [configuration file guide](https://github.com/icclab/cyclops-rc/wiki/Configuration-Documentation)

***
### 1. Rate of a resource
**API**: /rate <br/>
**URL** `http://IP_Addr:PORT/{context_name}/rate` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
resourcename: String<br/>
from : Date (Ex: 2015-01-13 09:30:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
{
  "time": {
    "to": "2015-01-12 01:10:00",
    "from": "2015-01-12 01:01:00"
  },
  "rate": {
    "network.incoming.bytes": [
      [
        1433721515910,
        349410940001,
        ".0000000000001"
      ],
      [
        1433721455908,
        349410900001,
        ".0000000000001"
      ]
    ]
  }
}
```
***

### 2. Status of the rate and rating policy
**API**: /rate/status <br/>
**URL** `http://IP_Addr:PORT/{context_name}/rate/status` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
resourcename: String<br/>
from : Date (Ex: 2015-01-13 09:30:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Responses**
 ```json
{
  "rate_policy": "dynamic",
  "rate": null
}
```
***
 ```json
{
  "source" : "dashboard",
  "time" : "2015-03-17 17:34:45",
  "rate_policy" : "static",
  "rate" : {
      "resource1": 3,
      "resource2": 4
  }
}
```
***
### 3. Consolidated list of charge data records
**API**: /charge<br/>
**URL** `http://IP_Addr:PORT/{context_name}/charge` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : <br/>
userid: String<br/>
from : Date (Ex: 2015-01-13 09:30:00)<br/>
to : Date (Ex: 2015-01-13 09:30:00)<br/>
<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
{
  "userid": "f83aa92bc3c64a3497b334cc712b0491",
  "time": {
    "to": "2015-06-15 23:59",
    "from": "2015-06-15 00:00"
  },
  "charge": {
    "columns": [
      "time",
      "sequence_number",
      "userid",
      "usage",
      "price",
      "resource"
    ],
    "points": [
      [
        1434355851689,
        413208650001,
        "f83aa92bc3c64a3497b334cc712b0491",
        177576860000000,
        364077180301507.56,
        "cpu"
      ],
      [
        1434355851689,
        413208640001,
        "f83aa92bc3c64a3497b334cc712b0491",
        177576860000000,
        364077180301507.56,
        "cpu"
      ]
    ]
  }
}
```
***
### 4. Scheduler for Rate and CDR generation
**API**: /scheduler/{command}<br/>
**URL**: `http://IP_Addr:PORT/{context_name}/scheduler/{command}` <br/>
**Commands**: start, stop, restart, status, force<br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None<br/>
**Response Code** : 200<br/>
**Request** : None<br/>
***
### 5. Manual Rate generation
**API**: /generate/{action}<br/>
**URL** `http://IP_Addr:PORT/{context_name}/generate/rate` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
The rate generation was successful
```
***
### 6. Manual CDR generation
**API**: /generate/{action}<br/>
**URL** `http://IP_Addr:PORT/{context_name}/generate/cdr` <br/>
**Type**: Get <br/>
**Headers**:  None (OAuth will be integrated in future release)<br/>
**Parameters** : None<br/>
**Response Code** : 200<br/>
**Request** : None<br/>

**Example Response**
 ```json
The cdr generation was successful
```