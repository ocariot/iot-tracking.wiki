### Description

Retrieves a body fat measurement data associated with a Child.

### Parameters

```
child_id: string (A 24-byte hex ID)
bodyfat_id: string (A 24-byte hex ID)
```

### URL

> GET https://localhost:4001/v1/children/{child_id}/bodyfats/{bodyfat_id}

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/bodyfats/5c5277b8004ce629c1eef323" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    {
      "id": "5a62be07de34500146d9c544",
      "timestamp": "2019-06-20T14:40:00Z",
      "value": 20.7,
      "unit": "%",
      "child_id": "5a62be07de34500146d9c544"
    }
    ```
    
- `400` Validation errors
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    - [Invalid bodyfat id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)

- `404` [Not Found Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Not-Found-Error)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)