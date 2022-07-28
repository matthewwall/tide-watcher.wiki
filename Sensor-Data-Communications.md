# Overview

There are two scenarios we envision for tide gauges:

 - Individual Tide Gauges that have a direct internet connection via wifi or cellular modem that can send data via MQTT to an InfluxDB database.

 - One or more Tide Gauges that communicate over a LoRa radio link to a bridge which then forwards the data to an influxDB database using MQTT

# Related Sensor Communication protocols

## CAN-Bus

CAN-Bus (CAN - Controller Area Network) was originally developed for automotive applications as a method of connecting the many sensors and controllers in modern automobiles.  Its specification and use has since expanded to cover applications from bicycles and small drones to industrial automation.  CAN is a standard for multiple devices communicating across a shared serial bus.  The CAN physical layer using a two-wire twisted pair which allows high data rates, 1Mbps, at relatively long distances of up to 40 meters.

CAN standard message frames consist of an 11-bit device identifier, some status fields, 0 to 8 data bytes, and a Cyclic Redundancy Check (CRC) checksum for error detection.

## NMEA-2000

NEMA-2000 (N2K) is a newer messaging protocol that's compatible with CAN-Bus and designed for marine applications, for example connecting GPS, wind sensors, depth sounders, chart plotters, and auto-pilots. N2K has a data rate of 250k bps and, like CAN Bus, uses a binary message format.  Like CAN Bus, it supports multiple talkers and listeners connected to a single *backbone* cable.  The max cable length is 250m.

Like CAN-Bus, N2K message frames consist of addressing and status fields and typically eight bytes of data. The message header includes a Parameter Group Number (PGN) which determines how the what type of data is contained in the message and how it should be interpreted.  There are PGN numbers assigned for each type of sensor, actuator, etc, e.g. compass, GPS/GNSS, rudder, water depth, and wind sensors.  There are even PGN's assigned to tide gauges and weather stations.  Here are some example PGN's and their corresponding data formats:

```
{"GNSS Position Data",
     129029,
     PACKET_COMPLETE,
     PACKET_FAST,
     43,
     3,
     {{"SID", BYTES(1), 1, false, 0, ""},
      {"Date", BYTES(2), RES_DATE, false, "days", "Days since January 1, 1970"},
      {"Time", BYTES(4), RES_TIME, false, "s", "Seconds since midnight"},
      {"Latitude", BYTES(8), RES_LATITUDE, true, "deg", ""},
      {"Longitude", BYTES(8), RES_LONGITUDE, true, "deg", ""},
      {"Altitude", BYTES(8), 1e-6, true, "m", "Altitude referenced to WGS-84"},
      {"GNSS type", 4, RES_LOOKUP, false, LOOKUP_GNS, ""},
      {"Method", 4, RES_LOOKUP, false, LOOKUP_GNS_METHOD, ""},
      {"Integrity", 2, RES_LOOKUP, false, LOOKUP_GNS_INTEGRITY, ""},
      {"Reserved", 6, RES_BINARY, false, 0, "Reserved"},
      {"Number of SVs", BYTES(1), 1, false, 0, "Number of satellites used in solution"},
      {"HDOP", BYTES(2), 0.01, true, 0, "Horizontal dilution of precision"},
      {"PDOP", BYTES(2), 0.01, true, 0, "Positional dilution of precision"},
      {"Geoidal Separation", BYTES(4), 0.01, true, "m", "Geoidal Separation"},
      {"Reference Stations", BYTES(1), 1, false, 0, "Number of reference stations"},
      {"Reference Station Type", 4, RES_LOOKUP, false, LOOKUP_GNS, ""},
      {"Reference Station ID", 12, 1, false, ""},
      {"Age of DGNSS Corrections", BYTES(2), 0.01, false, "s", ""},
      {0}}}

 {"Tide Station Data",
     130320,
     PACKET_COMPLETE,
     PACKET_FAST,
     20,
     0,
     {{"Mode", 4, RES_LOOKUP, false, LOOKUP_RESIDUAL_MODE, ""},
      {"Tide Tendency", 2, RES_LOOKUP, false, ",0=Falling,1=Rising", ""},
      {"Reserved", 2, RES_BINARY, false, 0, ""},
      {"Measurement Date", BYTES(2), RES_DATE, false, "days", "Days since January 1, 1970"},
      {"Measurement Time", BYTES(4), RES_TIME, false, "s", "Seconds since midnight"},
      {"Station Latitude", BYTES(4), RES_LATITUDE, true, "deg", ""},
      {"Station Longitude", BYTES(4), RES_LONGITUDE, true, "deg", ""},
      {"Tide Level", BYTES(2), 0.001, true, "m", "Relative to MLLW"},
      {"Tide Level standard deviation", BYTES(2), 0.01, false, "m", ""},
      {"Station ID", BYTES(2), RES_STRING, false, 0, ""},
      {"Station Name", BYTES(2), RES_STRING, false, 0, ""},
      {0}}}

 {"Meteorological Station Data",
     130323,
     PACKET_INCOMPLETE | PACKET_NOT_SEEN,
     PACKET_FAST,
     0x1e,
     0,
     {{"Mode", 4, 1, false, 0, ""},
      {"Reserved", 4, RES_BINARY, false, 0, ""},
      {"Measurement Date", BYTES(2), RES_DATE, false, "days", "Days since January 1, 1970"},
      {"Measurement Time", BYTES(4), RES_TIME, false, "s", "Seconds since midnight"},
      {"Station Latitude", BYTES(4), RES_LATITUDE, true, "deg", ""},
      {"Station Longitude", BYTES(4), RES_LONGITUDE, true, "deg", ""},
      {"Wind Speed", BYTES(2), 0.01, false, "m/s", ""},
      {"Wind Direction", BYTES(2), RES_RADIANS, false, "rad", ""},
      {"Wind Reference", 3, RES_LOOKUP, false, LOOKUP_WIND_REFERENCE, ""},
      {"Reserved", 5, RES_BINARY, false, "", "reserved"},
      {"Wind Gusts", BYTES(2), 0.01, false, "m/s", ""},
      {"Atmospheric Pressure", BYTES(2), RES_PRESSURE, false, "hPa", ""},
      {"Ambient Temperature", BYTES(2), RES_TEMPERATURE, false, "K", ""},
      {"Station ID", BYTES(257), RES_STRING, false, 0, ""},
      {"Station Name", BYTES(257), RES_STRING, false, 0, ""},
      {0}}}
```






# Glossary

 - [MQTT] (https://mqtt.org/): a messaging protocol for sensors and similar internet-connected devices.  Sensor data is published( to an MQTT *broker* and then other clients can subscribe to specific message *topics*

 - [InfluxDB] (https://www.influxdata.com/products/influxdb-overview/): an open source timeseries data base

 - [LoRa] (https://www.digikey.com/en/maker/blogs/introduction-to-lora-technology) is a radio communication technology aimed at low power, low data rate applications with line-of-site transmission distance in the range of 2 to 10 km.