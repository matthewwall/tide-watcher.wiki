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
        "station_model": "Vantage Pro II"
        "firmware_version": "1.23.45",
        "latitude": 44.42895,
        "longitude": -69.00380,
        "altitude": 3.2,
        "vertical_benchmark": "NAVD88",
        "stationary": true,  // _do we need this?_
        
    }



### Response
    responseCode = "201",
    description = "Successfully created station",
    content = {@Content(
            mediaType = "application/json",
            {"uuid": "a3035a58-f536-4124-9851-045d2bfa732"}
        )}

## Create A Sensor
    Type: POST
    Endpoint: example.com/api/v1.0/sensors
    json payload:  
    {
        "name": "Wind",
        "description": "Wind speed and direction sensor",
        "sensor_type": "Wind Speed and Direction",
        "sensor_manufacturer": "Davis Instruments",
        "sensor_model": "Vantage Wind Sensor"
        "firmware_version": "1.23.45",
        "parent_station_name": "a3035a58-f536-4124-9851-045d2bfa732",
        "altitude": 8.3,
        "vertical_benchmark": "NAVD88",
        "observations": [
         [
             {
                 "name": "ws",
                 "description", "Wind Speed in meters per second",
                 "unit": "metersPerSecond",
                 "value_type": "float",
             },
             {
                 "name": "wd",
                 "description": "Wind Direction in degrees",
                 "unit": "degrees",
                 "value_type": "integer",
             },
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

