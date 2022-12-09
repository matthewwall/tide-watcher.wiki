## Create a Station



`    {
        "name": "BelfastKelpForestTemperatures",
        "description": "Tethered Water Temperatures at Multiple Depths at the Belfast Kelp Forest Project",
        "latitude": 44.4260,
        "longitude": -69.0065,
        "vertical_benchmark": "WaterSurfaceLevel",
        "firmware_version": "0.2.1",
        "stationary": true,
        "sensors": {
            "waterTemps": {
                "description": "Water Temperature at Multiple Depths",
                "unit": "celcuis",
                "value type": "float",
                "measurements": {
                    "wT0m": {
                        "description": "water temperature at surface",
                        "depth": 0
                    },
                    "wT2m": {
                        "description": "water temperature at 2 meters",
                        "depth": 2
                    },
                    "wT4m": {
                        "description": "water temperature at 4 meters",
                        "depth": "4"
                    },
                    "wT6m": {
                        "description": "water temperature at 6 meters",
                        "depth": "6"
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
    }`    
