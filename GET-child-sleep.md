### Description

Retrieves a list with all sleep records associated with a Child. 

### URL

> GET https://localhost:4001/v1/children/{child_id}/sleep

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    [
      {
          "id": "3bc1274329fb282470e45004",
          "start_time": "2019-08-18T01:40:30Z",
          "end_time": "2019-08-18T09:52:30Z",
          "duration": 29520000,
          "type": "classic",
          "pattern": {
            "data_set": [
              {
                "start_time": "2019-08-18T01:40:30.00Z",
                "name": "restless",
                "duration": 60000
              },
              {
                "start_time": "2019-08-18T01:41:30.00Z",
                "name": "asleep",
                "duration": 360000
              },
              {
                "start_time": "2019-08-18T01:47:30.00Z",
                "name": "restless",
                "duration": 240000
              },
              {
                "start_time": "2019-08-18T01:51:30.00Z",
                "name": "asleep",
                "duration": 60000
              },
              {
                "start_time": "2019-08-18T02:32:30.00Z",
                "name": "awake",
                "duration": 180000
              },
              {
                "start_time": "2019-08-18T06:47:30.00Z",
                "name": "restless",
                "duration": 60000
              },
              {
                "start_time": "2019-08-18T06:48:30.00Z",
                "name": "asleep",
                "duration": 2580000
              },
              {
                "start_time": "2019-08-18T07:31:30.00Z",
                "name": "restless",
                "duration": 120000
              },
              {
                "start_time": "2019-08-18T09:36:30.00Z",
                "name": "asleep",
                "duration": 960000
              }
            ],
            "summary": {
              "asleep": {
                "count": 4,
                "duration": 3960000
              },
              "awake": {
                "count": 1,
                "duration": 180000
              },
              "restless": {
                "count": 4,
                "duration": 480000
              }
            }
          },
          "child_id": "5a62be07de34500146d9c544"
      }
    ]
    ```

- `400` Validation errors 
    - [Invalid child id](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-id)
    
- `500` [Internal Server Error](https://github.com/ocariot/iot-tracking/wiki/Internal-Server-Error)

### Query Strings (Optional)

Query strings are used as follows: there must be a question mark following the URL and providing the parameters for the desired operations. There are four possible operations: filtering, paging, limiting, and sorting.

* Filtering

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep?type=classic

* Pagination

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep?page=1

* Limitation

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep?limit=20

* Sorting

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep?sort=type

All parameters can also be used together concatenated by the `&` character as follows:

> https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/sleep?type=classic&sort=type&page=1&limit=20

For more details about using Query Strings click [here](https://github.com/ocariot/iot-tracking/wiki/Query-strings).
