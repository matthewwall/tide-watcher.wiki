1. We should allow for some parameters to be sent either as part of the station info channel or the observations channel. For example, a stationary station would provide location in the station info channel but a drifting buoy would provide lat/lon in the observations channel.

2. We creating a sensor, the parent station should be designated, similarly when creating a measurement the parent sensor is designated.  Can sensors exist without a parent station? or are they attached to a default "empty" station?  Similarly for measurements.

3. Does a station update with a list of sensors append those sensors to the stations existing list of sensors or does it replace the current list?

