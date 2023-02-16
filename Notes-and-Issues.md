1. We should allow for some parameters to be sent either as part of the station info channel or the observations channel. For example, a stationary station would provide location in the station info channel but a drifting buoy would provide lat/lon in the observations channel.

2. We creating a sensor, the parent station should be designated, similarly when creating a measurement the parent sensor is designated.  Can sensors exist without a parent station? or are they attached to a default "empty" station?  Similarly for measurements.

3. Does a station update with a list of sensors append those sensors to the stations existing list of sensors or does it replace the current list?

3a. Does the station maintain a list of child sensors or does each sensor just have a pointer to its parent, or both?  The second option is more self-contained, I think?  In this case, to find all the sensors associated with a given station, you'd filter the database sensor entries looking for parent_station identifiers that match the station.

4. Are measurements and observations distinct terms/objects or are we mixing those terms together.  I believe what we want is are stations, sensors, and measurements and then a separate object for observations that are the time-stamped values of station, sensor, or measurement quantities.  For example, a station might have three sensors [weather station, tide level sensor, camera] and the weather station sensor has multiple quantities it can measure [wind speed, wind direction, temperature, etc].  All of these items are set up in advance by the station owner.  Then the station transmits time-based observations of the various station, sensor, or measurement quantities.  Do we have more discreet levels than we need?  Can we just get by with Stations and Sensors and then observations of their quantities?  One definition of measurements is a set of values that are typically observed at the same time (with the same time stamp in a single observation message).

5. Can multiple sensors be created with a single post to api/v1/sensors.  If so can you designate a single parent station or do you need to designate the parent of each sensor.

6. Should we assume there are _accounts_ that own one or more stations and that there's some form of public key, token, or equivalent that's transmitted with each observation.  If so, we could reduce the size of the observation packets by using that key along with shorter unique-for-each-account station names to uniquely identify the source of the observation, rather than having each observation include both a large key/token and a large station UUID.  Alternately the station UUID could be used for authorization key/token give that it's very difficult to guess?

