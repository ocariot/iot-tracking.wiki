### Description

Deletes a physical activity data associated with a Child.

### Parameters

```
child_id: string (A 24-byte hex ID)
physicalactivity_id: string (A 24-byte hex ID)
```

### URL

> DELETE https://localhost:4001/v1/children/{child_id}/physicalactivities/{physicalactivity_id}

### Curl example

> curl -X DELETE "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/physicalactivities/5c5277b8004ce629c1eef323" -H "accept: */*"

### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    - [Invalid physical activity id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)