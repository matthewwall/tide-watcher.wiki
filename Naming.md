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

## Issues

* what names for MQTT?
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