### Description

Retrieves a weight measurement data associated with a Child.

### Parameters

```
child_id: string (A 24-byte hex ID)
weight_id: string (A 24-byte hex ID)
```

### URL

> GET https://localhost:4001/v1/children/{child_id}/weights/{weight_id}

### Curl example

> curl -X GET "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/weights/5c5277b8004ce629c1eef323" -H "accept: application/json"

### Response body

- `200` Successful requisition.
    ```json
    {
      "id": "5a62be07de34500146d9c544",
      "timestamp": "2019-06-20T14:40:00Z",
      "value": 70.2,
      "unit": "kg",
      "body_fat": 20.1,
      "child_id": "5a62be07de34500146d9c544"
    }
    ```
    
- `400` Validation errors
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    - [Invalid weight id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)

- `404` [Not Found Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Not-Found-Error)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)