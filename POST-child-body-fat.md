### Description

Register a new body fat measurement and associate it to a Child.
    
### Parameters

```
child_id: string (A 24-byte hex ID)
```

### URL

> POST https://localhost:4001/v1/children/{child_id}/bodyfats

### Request body

```json
{
  "timestamp": "2019-06-20T14:40:00Z",
  "value": 20.7
}
```

### Curl example

> curl -X POST "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/bodyfats" -H "accept: application/json" -H "Content-Type: application/json" -d "{\"timestamp\":\"2019-06-20T14:40:00Z\",\"value\":20.2}"

### Response body

- `201` Body Fat measurement saved sucessfully.
    ```json
    {
      "id": "5db71469fce8d130bf48a9db",
      "timestamp": "2019-06-20T14:40:00.000Z",
      "value": 20.7,
      "unit": "%",
      "child_id": "5a62be07d6f33400146c9b61"
    }     
    ```
    
- `207` Successful request, however, can have several status codes for the case of a list of submitted body fat records.
    ```json
    {
      "success": [
        {
          "code": 201,
          "item": {
            "id": "5db71469fce8d130bf48a9db",
            "timestamp": "2019-06-20T14:40:00.000Z",
            "value": 20.7,
            "unit": "%",
            "child_id": "5a62be07d6f33400146c9b61"
          }
        }
      ],
      "error": [
        {
          "code": 409,
          "message": "Body Fat is already registered...",
          "item": {
            "timestamp": "2019-06-21T14:40:00.000Z",
            "value": 19.1,
            "unit": "%",
            "child_id": "5a76cf29e7b22311257d8c72"
          }
        }
      ]
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-json-format)
    
    - [Invalid child id](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-id)
        
    - [Missing fields](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#missing-fields)
        - Example
            ```json
            {
              "code": 400,
              "message": "Required fields were not provided...",
              "description": "timestamp, value are required!"
            }
            ```
            
    - [Invalid timestamp](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-date)
        
    - [Negative number](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#negative-number)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "value can't be negative!"
            }
            ``` 

    - [Invalid number](https://github.com/JeffMedeiros/iot-tracking/wiki/Validation-errors#invalid-number)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "value must be a valid number!"
            }
            ```             
    
- `409` [Conflict Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Conflict-Error)
    
- `500` [Internal Server Error](https://github.com/JeffMedeiros/iot-tracking/wiki/Internal-Server-Error)