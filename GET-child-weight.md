### Description

Retrieves a list with all weight measurements associated with a Child. The query supports Paging and Sorting.

### Parameters

```
child_id: string (A 24-byte hex ID)

page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:4001/v1/children/{child_id}/weights

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights?page=1&limit=20" -H "accept: application/json"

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
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)