### Description

Retrieves a list with all physical activities associated with a Child. The query supports Paging and Sorting.

### Parameters

```
child_id: string (A 24-byte hex ID)

page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:4001/v1/children/{child_id}/physicalactivities

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/physicalactivities?page=1&limit=20" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    [
      {
        "id": "5a62be07de34500146d9c544",
        "name": "Walk",
        "start_time": "2019-12-14T12:52:59Z",
        "end_time": "2019-12-14T13:12:37Z",
        "duration": 1178000,
        "calories": 109,
        "steps": 1407,
        "distance": 800,
        "levels": [
          {
            "name": "sedentary",
            "duration": 120000
          },
          {
            "name": "lightly",
            "duration": 60000
          },
          {
            "name": "fairly",
            "duration": 540000
          },
          {
            "name": "very",
            "duration": 420000
          }
        ],
        "heart_rate": {
          "average": 107,
          "out_of_range_zone": {
            "min": 30,
            "max": 91,
            "duration": 0
          },
          "fat_burn_zone": {
            "min": 91,
            "max": 127,
            "duration": 600000
          },
          "cardio_zone": {
            "min": 127,
            "max": 154,
            "duration": 0
          },
          "peak_zone": {
            "min": 154,
            "max": 220,
            "duration": 0
          }
        },
        "child_id": "5a62be07de34500146d9c544"
      }
    ]
    ```
- `400` Validation errors 
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)

- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)