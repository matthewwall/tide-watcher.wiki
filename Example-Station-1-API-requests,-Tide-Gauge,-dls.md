# Example API Requests for the Belfast Tide Gauge with Radar and Ultrasonic sensors

## Create Station
    Type: POST
    Endpoint: example.com/tideAPI/stations
    json payload:  
    {
        "name": "Belfast City Dock Tide Gauge",
        "description": "Custom-built tide gauge with Maxbotix ultrasonic sensor",
        "latitude": 44.4259,
        "longitude": -69.0064,
        "altitude": 3.2,
        "vertical_benchmark": "NAVD88",
        "vertical_datum_offset": -5,
        "vertical_datum_offset_unit": "meter",
        "firmware_version": "1.2.1",
        "stationary": true,
        "sensors": {
            "waterLev": {
                "description": "Ultrasonic Water Level Height",
                "unit": "meter",
                "value type": "float",
                "measurements": {
                    "mnLv": {
                        "description": "mean water level"
                    },
                    "sdLv": {
                        "description": "mean water level"
                    },
                    "nOut": {
                        "description": "number of outiers",
                        "value_type": "integer"
                    }
                }
            },
            "vbat": {
                "description": "Battery Voltage",
                "unit": "volts",
                "value_type": "float"
            },
            "iTmp": {
                "description": "Internal Temperature",
                "unit": "celsius",
                "value_type": "float"
            }
        }
    }


### Response
    responseCode = "201",
    description = "Successfully created station",
    content = {@Content(
            mediaType = "application/json",
            {"uuid": "a3035a58-f536-4124-9851-045d2b8eb20d"}
        )}
  
### Sample Observation

comma-delimited
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
    "WaterLevel,station=a3035a58-f536-4124-9851-045d2b8eb20d mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000"
]
```

dot-delimited
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
     "a3035a58-f536-4124-9851-045d2b8eb20d.WaterLevel mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000"
]
```

use the UUID for the sensor
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
    "a3035a58-f536-4124-9851-045d2b8exxxx mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000"
]
```

use the UUID for the sensor
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
    "a3035a58-f536-4124-9851-045d2b8exxxx.mnLv=3.520 1556813561098000000"
    "a3035a58-f536-4124-9851-045d2b8exxxx.sdLv=0.052 1556813561098000000"
    "a3035a58-f536-4124-9851-045d2b8exxxx.nOut=17 1556813561098000000"
]
```

use the UUID for the observation
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
    "a3035a58-f536-4124-9851-045dyyyy=3.520 1556813561098000000"
]
```

dot-delimited fully qualified
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
     "a3035a58-f536-4124-9851-045d2b8eb20d.WaterLevel.mnLv=3.520 1556813561098000000"
]
```

dot-delimited fully qualified using names
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
     "bouy436.WaterLevel.mnLv=3.520 1556813561098000000"
]
```

### Sample Batch Observations
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
[
    "WaterLevel,station=a3035a58-f536-4124-9851-045d2b8eb20d mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000",
    "WaterLevel,station=a3035a58-f536-4124-9851-045d2b8eb20" mnLv=3.532,sdLv=0.048,nOut=12 1556813561120000000"
]
```

Fully-qualified by name:
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
{
    "values" : [
        "bouy364.WaterLevel mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000",
        "bouy213.WaterLevel mnLv=3.200,sdLv=0.060,nOut=23 1556813561098000000",
        "bouy364.WaterLevel mnLv=3.532,sdLv=0.048,nOut=12 1556813561120000000",
        "bouy213.WaterLevel mnLv=3.500,sdLv=0.039,nOut=10 1556813561120000000"
    ]
}
```

If station 'bouy364' has only one sensor with observations 'mnLv', 'sdLv', and 'nOut':
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
{
    "values" : [
        "bouy364 mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000",
        "bouy364 mnLv=3.532,sdLv=0.048,nOut=12 1556813561120000000"
    ]
}
```

Specify the sensor for 'mnLv', 'sdLv', and 'nOut' separate from each measurement:
```
Type: POST
Endpoint: example.com/tideAPI/observations
json payload:
{
    "context" : "bouy364.WaterLevel",
    "values" : [
        "mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000",
        "mnLv=3.532,sdLv=0.048,nOut=12 1556813561120000000"
    ]
}
```


