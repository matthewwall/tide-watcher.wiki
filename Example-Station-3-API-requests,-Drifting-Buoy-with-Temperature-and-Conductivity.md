# Example API Requests for the a Tethered Floating Water Temperature with sensors at multiple depths

## Create Station
    Type: POST
    Endpoint: example.com/tideAPI/stations
    json payload:

    {
        "name": "BfstMeDft772",
        "description": "Drifting buoy with temperature and conductivity sensor at fixed depth",
        "vertical_benchmark": "WaterSurfaceLevel",
        "firmware_version": "0.2.1",
        "stationary": true,
        "sensors": [
            {
                "name": "waterTpCdt",
                "description": "Water Temperature at a fixed depth",
                "observations": {
                    "wT30cm": {
                        "description": "water temperature at 30cm depth",
                        "unit": "Celsius",
                        "depth": 0.3
                    },
                    "cdt25cm": {
                        "description": "water conductivity at 25cm",
                        "unit": "siemens",
                        "depth": 0.25,
                        "value_type": "float",
                    },
                }
            },
            {
                "name": "location",
                "description": "GPS Location",
                "unit": "decimalDegrees",
                "observations": [
                    {
                        "name": "lat",
                        "description": "latitude",
                        "value_type": "float"
                    },
                    {
                        "name": "lon",
                        "description": "longitude",
                        "value_type": "float"
                    },
                ]
            },
            {
                "name": "vsol",
                "description": "Solar Panel Voltage",
                "unit": "Volts",
                "value_type": "float"
            },
            {
                "name": "isol",
                "description": "Solar Panel Current",
                "unit": "mA",
                "value_type": "float"
            },
            {
                "name": "vbat",
                "description": "Battery Voltage",
                "unit": "Volts",
                "value_type": "float"
            },
            {
                "name": "iTmp",
                "description": "Internal Temperature",
                "unit": "celsius",
                "value_type": "float"
            }
        ]
    }

### Response

    responseCode = "201",
    description = "Successfully created station",
    content = {@Content(
            mediaType = "application/json",
            {"stations": 
                [

                    {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",
                    "name": "BfstMeDft772"},

                ],
            "sensors": 
                [

                    {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",  // should be unique UUIDs
                    "name": "BfstMeDft772.waterTpCdt"},

                    [
                        {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",
                        "name": "BfstMeDft772.location"},
                    ],
                    [
                        {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",  
                        "name": "BfstMeDft772.vsol"},
                    ],
                    [
                        {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",
                        "name": "BfstMeDft772.isol"},
                    ],
                    [
                        {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",
                        "name": "BfstMeDft772.vbat"},
                    ],
                ],
        "observations":
                [
                    [
                        {"uuid": "de09999e-947f-4d4a-8f20-0f8fc38fd001",  
                        "name": "BfstMeDft772.waterTpCdt.wT30cm"},
                    ],
                ],
        )}
