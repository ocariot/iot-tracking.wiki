### Description

Retrieves a list with all weight measurements associated with a Child.

### URL

> GET https://localhost:4001/v1/children/{child_id}/weights

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    [
        {
            "id": "5a62be07de34500146d9c544",
            "timestamp": "2019-06-20T14:40:00Z",
            "value": 70.2,
            "unit": "kg",
            "body_fat": 20.1,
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

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?value=gt:60

* Pagination

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?page=1

* Limitation

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?limit=20

* Sorting

   > https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?sort=value

All parameters can also be used together concatenated by the `&` character as follows:

> https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?value=gt:60&sort=value&page=1&limit=20

For more details about using Query Strings click [here](https://github.com/ocariot/iot-tracking/wiki/Query-strings).
