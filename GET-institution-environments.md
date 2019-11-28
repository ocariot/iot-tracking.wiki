### Description

Retrieves a list with all records of environment measurements associated with an Institution. The query supports Paging and Sorting. 

### Parameters

```
institution_id: string (A 24-byte hex ID)

page: integer The page number.

limit: integer The number of items to return.

sort: array[string] Contains the names of the attributes, separated by commas, that will be used to sort the result of the query. For ascending sort, use the '+' character before the attribute name. For descending sort, use the '-' character before the attribute name. By default, the order is ascending, so the '+' symbol is optional, just enter the attribute.
```

### URL

> GET https://localhost:4001/v1/institutions/{institution_id}/environments

### Curl example

> curl -X GET "https://localhost:4001/v1/institutions/5a62be07de34500146d9c624/environments?page=1&limit=20" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    [
        {
          "id": "5a62be07de34500146d9c544",
          "institution_id": "5a62be07de34500146d9c544",
          "location": {
            "local": "indoor",
            "room": "Bloco H sala 01",
            "latitude": -7.2100766,
            "longitude": -35.9175756
          },
          "measurements": [
            {
              "type": "temperature",
              "value": 35.6,
              "unit": "°C"
            },
            {
              "type": "humidity",
              "value": 42.2,
              "unit": "%"
            },
            {
              "type": "pm1",
              "value": 0.57,
              "unit": "µm"
            },
            {
              "type": "pm2.5",
              "value": 1.9,
              "unit": "µm"
            },
            {
              "type": "pm10",
              "value": 7.9,
              "unit": "µm"
            }
          ],
          "climatized": true,
          "timestamp": "2019-11-19T14:40:00Z"
        }
    ]
    ```

- `400` Validation errors 
    - [Invalid institution_id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)