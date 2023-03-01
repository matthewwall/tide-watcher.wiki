# Example API Requests for the a Tethered Floating Water Temperature with sensors at multiple depths

## Create Station
    Type: POST
    Endpoint: example.com/tideAPI/stations
    json payload:

    {
        "name": "BelfastKelpForestTemperatures",
        "description": "Tethered Water Temperatures at Multiple Depths at the Belfast Kelp Forest Project",
        "latitude": 44.4260,
        "longitude": -69.0065,
        "vertical_benchmark": "WaterSurfaceLevel",
        "firmware_version": "0.2.1",
        "stationary": true,
        "sensors": [
            {
                "name": "waterTemps",
                "description": "Water Temperature at Multiple Depths",
                "unit": "Celsius",
                "value type": "float",
                "observations": [
                    {
                        "name": "wT0m",
                        "description": "water temperature at surface",
                        "depth": 0
                    },
                    {
                        "name": "wT2m",
                        "description": "water temperature at 2 meters",
                        "depth": 2
                    },
                    {
                        "name": "wT4m",
                        "description": "water temperature at 4 meters",
                        "depth": "4"
                    },
                    {
                        "name": "wT6m",
                        "description": "water temperature at 6 meters",
                        "depth": "6"
                    }
                ]
            },
            {
                "name": "vbat",
                "description": "Battery Voltage",
                "unit": "volts",
                "observations":[
                    {
                        "name": "vb",
                        "value_type": "float"
                    }

                ]
            },
            {
                "name": "iTmp",
                "description": "Internal Temperature",
                "unit": "celsius",
                "value_type": "float",
                "observations": [
                    {
                        "name":"it"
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
            {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001"}
        )}



### Sample Measurements
    Type: POST
    Endpoint: example.com/tideAPI/measurements
    json payload:
    [
        "WaterTemps,station=a3035a58-f536-4124-9851-045d2b8eb20d mnLv=3.520,sdLv=0.052,nOut=17 1556813561098000000"
    ]

### Sample Batch Measurements
    Type: POST
    Endpoint: example.com/tideAPI/measurements
    json payload:

    [
        "WaterTemps,uuid=de09999e-947f-4d4a-8f20-0f8fc38fd001 wT0m=8.3,wT2m=7.2,wT4m=7.1,vBat=4.85 1556813561098000000 \n
         WaterTemps,uuid=de09999e-947f-4d4a-8f20-0f8fc38fd001 wT0m=8.2,wT2m=7.2,wT4m=7.0 1556813561120000000 "
    ]

### Alternate Batch Measurements
    Type: POST
    Endpoint: example.com/tideAPI/measurements
    json payload:

    {
        uuid: de09999e-947f-4d4a-8f20-0f8fc38fd001,
        obs: [
        "WaterTemp,wT0m=8.3,wT2m=7.2,wT4m=7.1,vBat=4.85 1556813561098000000",
         WaterTemp,wT0m=8.2,wT2m=7.2,wT4m=7.0 1556813561120000000"
        ]
    }   
