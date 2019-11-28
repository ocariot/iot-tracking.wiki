### Description

Deletes all environment measurement data associated with an Institution.

### Parameters

```
institution_id: string (A 24-byte hex ID)
```

### URL

> DELETE https://localhost:4001/v1/institutions/{institution_id}/environments

### Curl example

> curl -X DELETE "https://localhost:4001/v1/institutions/5a62be07de34500146d9c624/environments" -H "accept: */*"

### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid institution id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)