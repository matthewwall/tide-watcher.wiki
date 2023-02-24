# Example API Requests for the Davis Weather Station

## Create Station
    Type: POST
    Endpoint: example.com/api/v1.0/stations
    json payload:  
    {
        "name": "Belfast City Dock Weather Station",
        "description": "Davis Vantage Pro II Weather Station",
        "station_type": "Weather Station",
        "station_manufacturer": "Davis Instruments",
        "station_model": "Vantage Pro II",
        "firmware_version": "12345",
        "latitude": 44.42895,
        "longitude": -69.0038,
        "altitude": 3.2,
        "vertical_benchmark": "NAVD88",
        "stationary": true,
        "sensors": [
            {
                "name": "Wind",
                "description": "Wind speed and direction sensor",
                "sensor_type": "Wind Speed and Direction",
                "sensor_manufacturer": "Davis Instruments",
                "sensor_model": "Vantage Wind Sensor",
                "firmware_version": "1.23.45",
                "altitude": 8.3,
                "vertical_benchmark": "NAVD88",
                "observations": [
                    {
                        "name": "ws",
                        "description": "Wind Speed in meters second",
                        "unit": "metersPerSecond",
                        "value_type": "float"
                    },
                    {
                        "name": "wd",
                        "description": "Wind Direction in degrees",
                        "unit": "degrees",
                        "value_type": "integer"
                    }
                ]
            }
        ]
    }



### Response
    responseCode = "201",
    description = "Successfully created station",
    content = {@Content(
            mediaType = "application/json",
            {"uuid": "a3035a58-f536-4124-9851-045d2bfa732"}
        )}

## Create A Sensor on an existing Sensor
    Type: POST
    Endpoint: example.com/api/v1.0/sensors
    json payload:  
    {
        "name": "TempHumid",
        "description": "Outside Temperature and Humidity",
        "sensor_type": "Temperature and Humidity",
        "sensor_manufacturer": "Davis Instruments",
        "sensor_model": "Vantage TH Sensor",
        "station_id": "045d2bfa732",
        "observations": [
            {
                "name": "tp",
                "description": "Temperature",
                "unit": "Celsius",
                "value_type": "float"
            },
            {
                "name": "hd",
                "description": "Percent Humidity",
                "unit": "percent",
                "value_type": "integer"
            }
        ]
    }

  
### Sample Measurements

comma-delimited
```
Type: POST
Endpoint: example.com/api/v1.0/measurements
json payload:
[
    "Wind, station=a3035a58-f536-4124-9851-045d2b8eb20d ws=6.4,wd=175 1556813561098000000"
]
```

dot-delimited
```
Type: POST
Endpoint: example.com/api/v1.0/measurements
json payload:
[
     "a3035a58-f536-4124-9851-045d2b8eb20d.Wind ws=6.4,wd=175 1556813561098000000"
]
```

