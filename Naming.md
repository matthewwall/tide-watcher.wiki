How to name observations and identify sensors?

This page lists options for naming and sensor identification.

## Requirements

* syntax should be as short as possible
* naming should be globally unique, if possible

## Which elements?

* name of the observation, e.g., wind_speed
* sensor identifier
* location of sensor, e.g., lat, lon, altitude
* sensor health, e.g., battery level, voltage, rf stats

## What are the observations?

* tide height
* water temperature
* wind speed
* wind direction
* air temperature
* relative humidity
* pressure (pressure, barometer, altimeter)

## Options

* mixed case vs lower case
* snake_case vs camelCase

## MQTT topics

The topic must include a station identifier.  Topic should be defined so that a consumer can listen for data from multiple stations.

Use one MQTT topic for station info, another for observations, for example:
```
/identifier/info
/identifier/obs
```

The station info should be JSON data that contains information about the station, such as:
* identifier
* name
* latitude/longitude
* altitude, and how the altitude is defined/measured e.g., NAVD88
* list of observations for this station, including units
* hardware information about station
* contact info for station

## Examples

|obs|desc|
|---|---|
|pressure|sensor pressure|
|barometer|pressure adjusted using altitude, temperature, humidity|
|altimeter|pressure adjusted using temperature|
|temperature|air temperature|
|humidity|relative humidity|
|wind_speed|average speed|
|wind_gust|maximum speed|
|wind_dir|direction of wind|
|range|water level measured relative to reference|

## Issues

* what names for MQTT topics?
* what formats for MQTT messages?  use influx line format?  timestamp optional?  (same conventions as line format)
* some kind of registration must be required to ensure uniqueness
* need some kind of authentication to ensure one station does not stomp on another

* what names for database?
* if names not the same, where does name mapping happen?

* offsets, e.g., datum for the tide measurement
* units - append to obs name, or only in meta data?
* temperature vs rain (what is word for different types?)
* for variables like rain, do you save accumulated or delta?

* need a single meta file that explains information about the observations
* use JSON to represent the meta info.  single JSON file for set of sensors.

* how to map mqtt topics, fields, messages into influx database, measurement, field, tag?  need to enumerate the syntax for mqtt and influx, then create examples of how to do the mapping from mqtt to influx.  explain how time would be handled.
                                                        
*samplerates?