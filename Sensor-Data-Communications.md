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

Like CAN-Bus, N2K message frames consist of addressing and status fields and typically eight bytes of data but N2K also allows multi-frame packets with more than 8 data bytes. The message header includes a Parameter Group Number (PGN) which determines how the what type of data is contained in the message and how it should be interpreted.  There are PGN numbers assigned for each type of sensor, actuator, etc, e.g. compass, GPS/GNSS, rudder, water depth, and wind sensors.  There are even PGN's assigned to tide gauges and weather stations.  Here are some [example PGN's and their corresponding data formats:](https://github.com/canboat/canboat/blob/633aff0cc76bf86d67ee5b81899c78cbfd63917c/analyzer/pgn.h) 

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
NMEA 2000 copyright info from the [CANNBOAT](https://github.com/canboat/canboat) open source project:

*The NMEA 2000 database and implementation is copyrighted by the NMEA (National Marine Electronics Association). Access is restricted to members and parties that pay for it. If they do so they are not able to divulge the content of the database, thus making it impossible for open source developers to get access to it.*

*For this reason, we have reverse engineered the NMEA 2000 database by network observation and assembling data from public sources. Since we are reverse engineering we are also able to include company-specific PGNs from companies such as Navico, Airmar, Garmin, Raymarine and Furuno.*

# Binary vs Character encoding

When specifying a message format, one choice is whether to encode numeric values as binary values or as alphanumberic characters for the digits of the numeric value (and its sign).  Binary encoding is much more compact but character encoding is easy to read for debugging purposes.  For example, a single 8 bit byte of a binary temperature value could encode whole number temperatures from +127 degrees to -128 degrees where as a representing the same range of temperatures with character encoding would require four characters (a sign plus three digits) or three characters if you limited the range from 127 to -99 degrees.  In this example binary coding would represent the temperature value in a single byte but character encoding would require three or four bytes.

# Positional vs Keyword Data Encoding

The examples shown above for NMEA-2000 message packets are an example of positional data encoding in that the individual data values are always in a particular position in the byte sequence of a message and that positional information is known by both the sender and receiver.

With keyword data encoding, each data values is attached to a key describing what that data value represents.

As an example, a temperature/humidity/barometer sensor with a sensor id of 234 and with current measurements of 35°C, 54%, and 1013.25 millibars might be encoded as follows with positional and then keyword encoding:

```
Positional Encoding
  [ 234, THB, 35, 54, 1013.25 ]  - 21 characters including commas but with spaces and [] removed

Keyword Encoding
  [id : 234, type: THB, temperature: 35.3,humidity: 53, barometer: 1013.25 ]  - 62 characters incl commas but no space or []
```

Of course, you can shorten the keys to be abbreviations but when taken to an extreme will reduce the readability of the message.

An advantage of keyword encoding is that not all data values need to be included in every message.  If some values are changing more rapidly they can be included in every message but other data values that change more slowly can be sent in separate messaages at a slower rate or only included in some of the data messages.  This could also be done, to a lesser degree, with positional encoding by having the less frequently changing data values optionally included at the end of the message.

# InfluxDB Line Protocol

Another example of a keyword message format is the *line protocol* that is accepted as an input data format by the InfluxDB database.  There's the syntax and an example:

```
// Syntax
  <measurement>[,<tag_key>=<tag_value>[,<tag_key>=<tag_value>]] <field_key>=<field_value>[,<field_key>=<field_value>] [<timestamp>]

// Example encoding a measurement name of *tide_height* with two tags: *location* and *sensor_type*, a field labeled *range* and a timestamp  at the end:

  tide_height,location=Belfast,sensorType=ultrasonic range=2375 1556813561098000000

```
# MQTT
MQTT is a lightweight, real-time messaging service designed for relaying sensor data and using a publish/subscribe architecture.  Sensor devices can publish topics and associated data values to a MQTT broker and other devices can subscribe to topics to receive real-time values associated with that topic.  Here's an example of the MQTT message and topic format for the ThingSpeak IOT service:

```
  Topic: channels/33301/publish
  Payload: field1=45&field2=60&status=MQTTPUBLISH
```

# Belfast Tide Gauge Keyword Encoding
For the tide gauge in Belfast, we uses a very concise keyword encoding with single letter keys to send data across the LoRa link.  Here's an example:

```
  S1,U2345,R2388,T23,C87
```

The key value pairs are separate commas and the keys are single letter characters followed by digits presenting integer values.  When the Raspberry Pi receives these messages, it uses a dictionary to translate from the single letter keys to more readable word keys.  In this example, S is sensor number, U is the ultrasonic range, R is the radar range, T is the temperature inside the box holding the electronics, and C is a message count that increments by one each message with a range from 00 to 99.  The message count allows us to detect when we've missed one more more messages.

# APRS/CWOP
There's another sensor reporting protocol, called Automatic Packet Reporting System (APRS), that came out of the amateur radio community and that was originally used to report position information across VHF radio links. It was later expanded to include weather reports that upload data from weather stations over the internet.  This weather reporting use of APRS is referred to as the Citizen Weather Observer Program (CWOP) and is open for use by any personal weather station.  Because it was originally used for transmitting over radio links where data rates were limited, it uses a very abbreviated keyword encoding.  Here's description of the how it encodes weather sensor data:

From the [APRS protocol specification](http://www.aprs.org/APRS-docs/PROTOCOL.TXT)
```
WEATHER REPORT:  APRS uses the underline symbol character for WX reports.
For these, the COURSE/SPEED field is used for the WIND and the remainder 
of the comment line contains other weather items.  See WX.TXT 

    @DDHHMM/DDMM.hhN/DDDMM.hhW_CSE/SPDgXXXtXXXrXXXpXXXPXXXhXXbXXXXXdU2k
    DDHHMM, is the day, hours (0 - 23), and minutes. You can also encode just the time as HHMMSS followed by an h character (e.g. HHMMSSh)
    The next two fields DDMM.hhN/DDMM.hhW are lat/lon
    The underscore character after the W (for West) in the longitude indicates this is a weather report
        other symbols are used to indiate other types of messages
    CSE/SPD was used for course and speed for position reports but is for wind direction and speed
        so CSE is replaced with the three digit wind direction in degrees from true north and SPD is the 3 digit average wind speed in mph
    g is wind gust speed
    t is temperature in degrees Fahrenheit
    r is in hundredths of an inch of rain in the LAST HOUR
    p is in hundredths of an inch of rain in the LAST 24 HOURS
    P is in hundredths of an inch of rain since midnight
    s is INCHES of snow in the last 24 hours
    b is in tenths of millibars
    h is percent humidity (00=100%)
    dU2k is Ultimeter 2000, /U5 is the 500 and /Dvs is Davis
         The "d" means it is running DOS
    Lxxx is luminosity in Watts per square meter 999 and below
    lxxx is luminosity in Watts per square meter 1000 and above
         L is inserted in place of one of the rain values.
```

Water level reporting was added to CWOP in 2006 but it is rarely used compared to weather station reports.  It's documented [here](http://aprs.org/aprs12/watergage.txt).  There were three fields added at that time that are compatible for reporting water level, water gauge device type, and battery voltage in position or weather report messages as follows:

```
   Fxxxx  water level above or below flood stage or mean tide in tenths
          of a foot.  Values can range between +999 and -999 in tenths 
          meaning -99.Fxxxx  water level above or below flood stage or mean tide in tenths
          of a foot.  Values can range between +999 and -999 in tenths 
          meaning -99.9 to +99.9 feet.  Meters are not used for the on
          air format because it gives too little or too much resolution
          to fit in the fixed length 4 bytes that are required.9 to +99.9 feet.  Meters are not used for the on
          air format because it gives too little or too much resolution
          to fit in the fixed length 4 bytes that are required.

   Vxxx   battery volts in tenths   128 would mean 12.8 volts

   Zxx    Device type
```

# Davis Vantage Pro Weather Station Radio Link

As another example of sending real-time sensor data over a radio link, the Davis Vantage Pro sends data from it's weather sensors to its display panel (and other devices to connect to computers or upload the data) using a binary and positional encoding.  It's a prioritary encoding but has been reverse engineered and documented here: [https://github.com/dekay/im-me/blob/master/pocketwx/src/protocol.txt](https://github.com/dekay/im-me/blob/master/pocketwx/src/protocol.txt).  In summary, it transmits an 8 byte message every 2.5 seconds, indluding a one byte header, five bytes of data, and a two byte CRC.  Wind speed and direction sent in every message while the data from sensors with more gradually changing values are included in messages less frequently.  For example, the temperature is included in every fourth message so it updates once every 10 seconds. The high ratio of CRC bits to header/message bits gives them a very high probability of correctly identifying message errors introduced over the radio link and rejecting those messages. 

# LoRa Radio and LoRaWAN

## Introduction
The LoRa radio protocol is a priority radio modulation technique that achieves relatively long range, 2 - 10km, at a relatively low transmit power level of 20mW.  The LoRa protocol defines the physical and packet structure.  LoRaWAN is a higher level protocol built on top of LoRa that defines addressing, quality of service levels, provisioning, etc.  LoRaWAN is designed around hundreds to thousands of devices that are each transmitting short packets (10 - 50 bytes) at a rate of of tens to hundreds of packets per hour. [Reference](https://arxiv.org/pdf/1607.08011.pdf#:~:text=LoRaWAN%20is%20a%20network%20stack,of%20nodes%20deployed%20kilometers%20away)

## Message Format

## Parameters: Spreading factor and Bandwidth

## Airtime Calculator
[Airtime Calculator](https://www.thethingsnetwork.org/airtime-calculator)

## Requirements and Limitations in United States

## Devices




# Glossary

 - [MQTT](https://mqtt.org/): a messaging protocol for sensors and similar internet-connected devices.  Sensor data is published( to an MQTT *broker* and then other clients can subscribe to specific message *topics*

 - [InfluxDB](https://www.influxdata.com/products/influxdb-overview/): an open source timeseries data base

 - [LoRa](https://www.digikey.com/en/maker/blogs/introduction-to-lora-technology) is a radio communication technology aimed at low power, low data rate applications with line-of-site transmission distance in the range of 2 to 10 km.