This is a draft specification for the protocol for posting and receiving weather and tide data.  This is a RESTful API that should work with any number of backends, whether that be influxdb, postgres+timeseries, postgres+influxdb, or something else.

The primary goal is to provide a destination for data from environmental monitoring systems such as tide stations, river water quality stations, estuary monitoring systems, weather stations, and air quality monitors.

## Components

Each component has attributes, some of which are required, some of which are optional, depending on the component.

### station

A station is composed of zero or more sensors.  Each station is described by its properties.  A station does not have to be in a fixed location; stations may move over time.

Attributes include:
* identifier - unique identifier, assigned by the server when the station is created
* name (optional)
* description (optional)
* location (optional)
* sensor_list - list of sensor identifiers for the sensors associated with this station

### sensor

A sensor is a collection of zero or more observations.  A sensor may be moved from one station to another.  A sensor may include a location; if no location is defined, then the location of the sensor is inherited from its station.

Attributes include:
* identifier - unique identifier, assigned when the sensor is created
* name (optional)
* description (optional)
* location (optional)
* observation_list - list of observations provided by this sensor

Examples: 
* An `anemometer` sensor that reports two observations, `wind_speed` and `wind_direction`
* A radar `tide_sensor` that reports two observations, `range` and `air_temperature`
* An ultrasonic `tide_sensor` that reports one observation, `range`
* An all-in-one weather instrument cluster that reports `temperature`, `humidity`, `pressure`, `rainfall`, `windspeed`, `winddir`

### observation

An observation represents a single metric.  Each observation has units.  An observation includes the history of all data for the observation.

Attributes include:
* identifier - unique identifier, assigned when the observation is created
* name (optional)
* description (optional)
* units (optional)
* location (optional)
* values - timeseries data consisting of an array of timestamp-measurement pairs

Examples: 
* `water_temperature` measured in degree Celsius at 1 meter below the station elevation
* `outTemp` measured in degree Fahrenheit
* `water_depth` measured in centimeters relative to mean low tide for location x
* `barometer` measured in inches of mercury

### units

The unit architecture is designed to capture information that belongs with each observation, but also to make basic conversions and display of units easy. It is not designed to provide dimensional analysis, arbitrary conversions, and indications of compatibility. 

A `unit` can be associated with each observation.  These include `foot`, `meter`, `degree_C`, etc.  By convention, units are specified in the singular form, e.g., `meter` not `meters`.

A `unit_category` defines which units are associated with a type of measurement.  For example, `foot`, `meter`, and `centimeter` could be in the category `group_elevation`, whereas `degree_C` and `degree_F` would be in the category `group_temperature`.

A `unit_system` consists of a set of `units`.  For example, a `METRIC` unit system might consist of `meter`, `degree_C`, and `km_per_hour`, an `IMPERIAL` unit system might consist of `foot`, `degree_F`, and `mile_per_hour`, and a `SAILING` unit system might consist of `meter`, `degree_C`, and `knot`.

### location

A location specifies where an object is located.  It may be used to characterize an observation that is relative.  Each object (station, sensor, observation) may define its own location.  If an object does not include a location, then the location of that object is inherited from that object's parent.  For example, if no location is specified for an observation, then the location for the sensor is used.  If the sensor does not define a location, then the station location will be used.

Attributes for a location include:

* latitude - decimal degrees, can refer to an observation
* longitude - decimal degrees, can refer to an observation
* altitude - measured relative to a datum, can refer to an observation
* altitude_datum - reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88

Valid combinations of these parameters include:

* altitude
* altitude, datum
* latitude, longitude
* latitude, longitude, altitude
* latitude, longitude, altitude, datum

If no datum is specified, then the altitude is relative to sea level.

The `latitude`, `longitude`, and `altitude` attributes of a location can be either a floating point number or a string.  If a number, then that is the value of that attribute.  If a string, then it is treated as a UUID, and the latest value of the observation with that UUID is the value for that attribute.

### time

Timestamps are stored as UTC values.

### identifier

The identifier for each object is a UUID.  In contexts where a UUID is required, a string shorter than a full UUID may be provided, in which case an attempt will be made to match that string to the last characters of the UUIDs in the system.

## Endpoints

Each request results in an HTTP status code as the response code, and a JSON payload as the response body.

Return codes include:

| *Status* | *Meaning* |
|:---|:---|
| 200 | ok |
| 201 | created |
| 400 | bad request |
| 401 | unauthorized |
| 403 | forbidden |
| 404 | not found |
| 405 | method not allowed |
| 429 | too many requests |

## Manage Stations

### Create a station
```
POST /stations
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| name | string | |
| description | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X POST -H Content-type:application/json -d \
>  '{...}' \
>  'http://localhost:5000/api/v1/stations'

{ "station_id": "S12345", ... }
```

### Get station information
```
GET /stations/<station_id>
```

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Station not found |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/stations/S12345

{ "station_id": "S12345", ... }
```

### Modify station information
```
PUT /stations/<station_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| name | string | |
| description | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Station not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X PUT -H Content-type:application/json -d \
>  '{...}' \
>  'http://localhost:5000/api/v1/stations/S12345'

{ "station_id": "S12345", ... }
```

### Delete a station
```
DELETE /stations/<station_id>
```

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Station not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X DELETE http://localhost:5000/api/v1/stations/S12345

[{ "station_id": "S12345" }]
```

### Get station list

Get the list of identifiers for all stations for which the user is authorized.
```
GET /stations
```

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/stations

{ [ "S12345", ... ] }
```

## Manage Sensors

Each sensor is associated with a station, so a station identifier must be specified when the sensor is created.

### Create a sensor
```
POST /stations/<station_id>/sensors
POST /sensors
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| station_id | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Station not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X POST -H Content-type:application/json -d \
>  '{...}' \
>  'http://localhost:5000/api/v1/stations/S12345/sensors'

{ "station_id": "s12345", ... }
```

### Get sensor information
```
GET /sensors/<sensor_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| sensor_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Sensor not found |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/sensors/s12345

{ "sensor_id": "s12345", ... }
```

### Modify sensor information
```
PUT /sensors/<sensor_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| sensor_id | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Sensor not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X PUT -H Content-type:application/json -d \
>  '{...}' \
>  'http://localhost:5000/api/v1/sensors/s12345'

{ "sensor_id": "s12345", ... }
```

### Delete a sensor
```
DELETE /sensors/<sensor_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| sensor_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Sensor not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X DELETE http://localhost:5000/api/v1/sensors/s12345

{ "sensor_id": "s12345", ... }
```

### Delete all sensors for a station
```
DELETE /stations/<station_id>/sensors
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| station_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Station not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X DELETE http://localhost:5000/api/v1/stations/S12345/sensors

{ "station_id": "S12345", ... }
```

### Get sensor list

Get the list of identifiers for all sensors associated with the station.
```
GET /stations/<station_id>/sensors
```

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/stations/S12345/sensors

{ [ "s12345", ... ] }
```



## Manage Observations

An observation is associated with a sensor.


### Create an observation
```
POST /sensors/<sensor_id>/observations
POST /observations
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| sensor_id | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Sensor not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X POST http://localhost:5000/api/v1/sensors/<sensor_id>/observations
>  '{...}' \
>  'http://localhost:5000/api/v1/sensors/s12345/observations'

{ "observation_id": "o12345", ... }
```

### Get observation information
```
GET /observations/<observation_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| observation_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Observation not found |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/observations/o12345

{ "observation_id": "o12345", ... }
```

### Modify observation information
```
PUT /observations/<observation_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| observation_id | string | |
| latitude | float | decimal degrees, can refer to an observation |
| longitude | float | decimal degrees, can refer to an observation |
| altitude | float | measured relative to a datum, can refer to an observation |
| altitude_datum | string | reference datum for the altitude, e.g., MSL (mean sea level) or NAVD88 |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Observation not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X PUT -H Content-type:application/json -d \
>  '{...}' \
>  'http://localhost:5000/api/v1/observations/o12345'

{ "observation_id": "o12345", ... }
```

### Delete an observation
```
DELETE /observations/<observation_id>
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| observation_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Observation not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X DELETE http://localhost:5000/api/v1/observations/o12345

{ "observation_id": "o12345", ... }
```

### Delete all observations for a sensor
```
DELETE /sensors/<sensor_id>/observations
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| sensor_id | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Sensor not found |

**Examples**
```shell
$ curl -u tide:tide -i --silent -X DELETE http://localhost:5000/api/v1/sensor/<sensor_id>/observations

{ "observation_id": "1234567890", ... }
```

### Get observation list

Get the list of identifiers for all observations for the sensor.
```
GET /sensors/<sensor_id>/observations
```

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |

**Examples**
```shell
$ curl -i --silent -X GET http://localhost:5000/api/v1/sensors/s12345/observations

{ [ "o12345", ... ] }
```

### Add data to one or more observations
```
PUT /observations/<observation_id>/values
PUT /values
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| observation_id | string | |
| values | string | |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |

**Examples**

Send a single value
```shell
$ curl -u tide:tide -i --silent -X PUT http://localhost:5000/api/v1/values

{ "observation_id": "(ssssss, 1234567890)" }
```

Send a single value, let the server attach the timestamp
```shell
$ curl -u tide:tide -i --silent -X PUT http://localhost:5000/api/v1/values

{ "observation_id": "1234567890", ... }
```

Send three values from a single sensor
```shell
$ curl -u tide:tide -i --silent -X PUT http://localhost:5000/api/v1/values

{ "id1": "(ssssss, 1234567890)", "id2": "(ssssss 1234567890)", "id3": "(ssssss, 1234567890)" }
```

### Read current and historical values

Get values for a station, sensor, or observation.  Use the query to select a time range.  If no time range specified, return set of current values.  If only a start time is specified, use the current time as the end time.
```
GET /stations/<station_id>/values
GET /sensors/<sensor_id>/values
GET /observations/<observation_id>/values
```
Query string for specifying a time range:
```
?start=<time_value>[&end=<time_value>]
```
Acceptable time formats:
```
YYYYmmdd[HHMMSS[.fff]]
1d
1h
1m
1s
```

**Parameters**
| *Name* | *Type* | *Description* |
|:---|:---|:---|
| station_id | string | |
| sensor_id | string | |
| observation_id | string | |
| start | string | a <time_value> |
| end | string | a <time_value> |

**Response code**
| *Status* | *Meaning* |
|:---|:---|
| 200 | Success |
| 401 | Unauthorized |
| 404 | Not found |

**Examples**

Get the latest value for an observation:
```shell
$ curl -u tide:tide -i --silent -X GET http://localhost:5000/api/v1/observations/o12345/values

{ "observation_id": [ (t1,v1) ] }
```
Get data for an observation for a specified time range:
```shell
$ curl -u tide:tide -i --silent -X GET http://localhost:5000/api/v1/observations/o12345/values?start=YYYYmmddHHMMSS&end=YYYYmmddHHMMSS

{ "observation_id": [ (t1,v1), (t2,v2), (t3,v3), ...] }
```
Get latest values for all observations from specified station:
```shell
$ curl -u tide:tide -i --silent -X GET http://localhost:5000/api/v1/stations/S12345/values

{ [{ "observation_id": [ (t1,v1) ] }, { "observation_id": [ (t1,v1) ] }
```
Get data from all observations for past 8 hours from specified station:
```shell
$ curl -u tide:tide -i --silent -X GET http://localhost:5000/api/v1/station/S12345/values?start=8h

{ [{ "observation_id": [ (t1,v1), (t2,v2), (t3,v3), ...] }, { "observation_id": [ (t1,v1), (t2,v2), (t3,v3), ...] }] }
```


## Authentication/Authorization

TODO

## Scenarios

What does this look like for a simple tide station?

What does this look like for a tide station with weather observations?

What does this look like for a tide station with water temperatures?

What does this look like for a station with observations at multiple water depths?

What does this look like for a water quality station?

## Outstanding issues

* How to track moving stations?  Should lat/lon/altitude be observations?  That would imply that the 'sensor' construct is optional.  Or perhaps a station should have a 'locator' sensor, and that contains the lat/lon/altitude observations.

* How to specify data aggregation?  Probably should support any historical granularity on the server.  One server might retain *every* data point, whereas another server might aggregate data the older it gets.  But how is this reflected in the client api?

* How to handle anemometer height when it is different from rain bucket or station?

* How to handle PUT of same values?  Does this overwrite existing with new values, or does it fail?  If the latter, then you must delete then insert.  Doing a PUT of exactly the same will be a no-op.  Doing a PUT with mostly the same but just one change is a fail.

* Do queries using id or name.  Applies to either a GET or a PUT.  In a PUT, must be disambiguated in the 'measurement', e.g., use observation_id or station_name.sensor_name.observation_name, depending on uniqueness of the name(s) in each context.

* Need to formalize the types of observations, i.e., absolute (e.g., temperature), period (e.g., rainfall), relative (e.g., tide height)

## References

### REST API tutorial

The REST API tutorial has a lot of practical information about designing a RESTful interface:

https://www.restapitutorial.com/

https://github.com/tfredrich/RestApiTutorial.com/raw/master/media/RESTful%20Best%20Practices-v1_2.pdf

### Authentication methods

* HTTP Basic Authentication
* JSON Web Tokens (JWT)
* OAuth

https://swagger.io/docs/specification/authentication/

https://connexion.readthedocs.io/en/latest/security.html

https://restfulapi.net/security-essentials/

### Influx line protocol

The influx line protocol is used to insert/update timeseries data points.
```
// v1
// https://docs.influxdata.com/influxdb/v1.8/write_protocols/line_protocol_reference/
weather,location=us-midwest temperature=82 1465839830100400200

// v2
// https://docs.influxdata.com/influxdb/v2.4/reference/syntax/line-protocol/
// Syntax
<measurement>[,<tag_key>=<tag_value>[,<tag_key>=<tag_value>]] <field_key>=<field_value>[,<field_key>=<field_value>] [<timestamp>]

// Example
myMeasurement,tag1=value1,tag2=value2 fieldKey="fieldValue" 1556813561098000000
```
