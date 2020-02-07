### Description

Register a new physical activity and associate it to a Child.

### URL

> POST https://localhost:4001/v1/children/{child_id}/physicalactivities

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Request body

```json
{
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
    }
}
```

### Curl example

> curl -X POST "https://localhost:4001/v1/children/5a62be07d6f33400146c9b61/physicalactivities" -H "accept: application/json" -H "Content-Type: application/json" -d "{\"name\":\"Walk\",\"start_time\":\"2018-12-14T12:52:59Z\",\"end_time\":\"2018-12-14T13:12:37Z\",\"duration\":1178000,\"calories\":109,\"steps\":1407,\"distance\":800,\"levels\":[{\"name\":\"sedentary\",\"duration\":120000},{\"name\":\"lightly\",\"duration\":60000},{\"name\":\"fairly\",\"duration\":540000},{\"name\":\"very\",\"duration\":420000}],\"heart_rate\":{\"average\":107,\"out_of_range_zone\":{\"min\":30,\"max\":91,\"duration\":0},\"fat_burn_zone\":{\"min\":91,\"max\":127,\"duration\":600000},\"cardio_zone\":{\"min\":127,\"max\":154,\"duration\":0},\"peak_zone\":{\"min\":154,\"max\":220,\"duration\":0}}}"

### Response body

- `201` Physical Activity saved sucessfully.
    ```json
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
    ```
    
- `207` Successful request, however, can have several status codes for the case of a list of submitted physical activities.
    ```json
    {
      "success": [
        {
          "code": 201,
          "item": {
            "id": "5db6fa35fce8d130bf48a9d2",
            "start_time": "2019-12-03T12:52:59.000Z",
            "end_time": "2019-12-03T13:12:37.000Z",
            "duration": 1178000,
            "child_id": "5a62be07d6f33400146c9b61",
            "name": "Walk",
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
            }
          }
        }
      ],
      "error": [
        {
          "code": 409,
          "message": "Physical Activity is already registered...",
          "item": {
            "start_time": "2019-12-02T12:52:59.000Z",
            "end_time": "2019-12-02T13:12:37.000Z",
            "duration": 1178000,
            "child_id": "5a62be07d6f33400146c9b61",
            "name": "Walk",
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
            }
          }
        }
      ]
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-json-format)
    
    - [Invalid child id](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-id)
        
    - [Missing fields](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#missing-fields)
        - Example
            ```json
            {
              "code": 400,
              "message": "Required fields were not provided...",
              "description": "start_time, end_time, duration, name, calories are required!"
            }
            ```
            
    - [Invalid datetime](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-datetime)

    - Invalid date
        - Pattern
            ```json
            {
              "code": 400,
              "message": "Datetime: {datetime}, is not in valid ISO 8601 format."
            }
            ```
    
    - end_time older than start_time
        - Pattern
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "The end_time parameter can not contain an older date than that the start_time parameter!"
            }
            ```
            
    - Invalid duration parameter
        - Pattern
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "duration value does not match values passed in start_time and end_time parameters!"
            }
            ```
        
    - [Empty string](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#empty-string)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "name must have at least one character!"
            }
            ```
        
    - [Invalid string](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-string)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "name must be a string!"
            }
            ```
        
    - [Invalid number](https://github.com/ocariot/iot-tracking/wiki/Validation-errors#invalid-number)
        - Examples
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "calories must be a number equal to or greater than zero."
            }
            ```
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "steps must be an integer equal to or greater than zero."
            }
            ```
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "heart_rate.average must be an integer greater than zero."
            }
            ```
        - Naming pattern of attributes that have other objects as its type
            ```json
            levels.duration
            heart_rate.average
            heart_rate.out_of_range_zone.duration
            ```                

    - Some invalid type in level
        - Pattern
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "The names of the allowed levels are: sedentary, lightly, fairly, very."
            }
            ```
            
    - Invalid format of levels attribute
        - Pattern
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "The levels array must have values for the following levels: sedentary, lightly, fairly, very."
            }
            ```

- `409` [Conflict Error](https://github.com/ocariot/iot-tracking/wiki/Conflict-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/iot-tracking/wiki/Internal-Server-Error)
