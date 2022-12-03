# Example API Requests for the Belfast Tide Gauge with Radar and Ultrasonic sensors

## Create Station
### POST
###endpoint: example.com/tideAPI/stations
### json payload:

    {
      "name": "Belfast City Dock Tide Gauge",
      "description":"Custom-built tide gauge with radar and Maxbotix ultrasonic sensor",
      "latitude": 44.4259,
      "longitude": -69.0064,
      "altitude": 3.2,
      "tide datum": "MLLW",
      "units": "feet",
      "stationary": true,
      "sensors": ["Ultrasonic", "Radar"],
      "ancillary data": ["VoltsBattery", "VoltsSolar", "RSSI", "MessageCount", "internalTemperature",],
      # **include a translation table from long sensor/data fields to short names for transmission**
    }

### Response

    responseCode = "201",
    description = "Successfully created station",
    content = {@Content(
            mediaType = "application/json",
            {"uuid": "a3035a58-f536-4124-9851-045d2b8eb20d"}
        )}
  