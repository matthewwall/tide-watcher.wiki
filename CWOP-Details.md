## Details on Citizen Weather Observer Program message format, etc
CWOP is a service allowing weather stations to send their sensor data over radio links and over the internet.  NOAA/NWS and other organisations take this data in as part of their weather observation database after doing QA on the data.  CWOP is built on top of APRS, which is a service developed by the Amateur radio service for Automatic Position Reporting System.  Allowing fix and mobile stations to transmit their location and other telemetry.

### NWS Page on CWOP
  [https://www.weather.gov/cle/CWOP](https://www.weather.gov/cle/CWOP)

"_Among findU's most significant uses is the forwarding of over a hundred thousand near-realtime weather observations to the National Oceanographic and Atmospheric Administration daily, where the data is checked for accuracy http://madis.noaa.gov/, and used by NOAA and the National Weather Service http://www.weather.gov/ in a variety of ways._"
  
### Database for APRS and CWOP data
  [http://www.findu.com/](http://www.findu.com/)

### Base APRS specification, 29Aug2000
  [http://www.aprs.org/doc/APRS101.PDF](http://www.aprs.org/doc/APRS101.PDF)

### APRS Spec Addendum 1.1, Jul2004, updated 03Nov2011
  [http://www.aprs.org/aprs11.html](http://www.aprs.org/aprs11.html)
  [http://www.aprs.org/aprs11/Objects.txt](http://www.aprs.org/aprs11/Objects.txt)

### APRS Weather Specification Comments with add'l info on Water height and gages
  [http://www.aprs.org/aprs11/spec-wx.txt](http://www.aprs.org/aprs11/spec-wx.txt)

###  APRS Spec Addendum 1.2 Proposals
  [http://www.aprs.org/aprs12.html](http://www.aprs.org/aprs12.html)

### APRS version 1.2.1 Weather Updates to the Spec
  [http://www.aprs.org/aprs12/weather-new.txt](http://www.aprs.org/aprs12/weather-new.txt)

## Notes on Water Gauges support in APRS, 29Jun2006, modified 24Mar2011
These are specific notes related to support for water gages in APRS, and therefore, CWOP.

  [http://www.aprs.org/aprs12/watergage.txt](http://www.aprs.org/aprs12/watergage.txt)
  [http://aprs.org/flood-gauges.html](http://aprs.org/flood-gauges.html)

The following link discusses water gage messages, as well as adding new sensors to APRS, in this case nuclear radiation after the Fukashima incident in Mar 2011.

  [http://www.aprs.org/aprs12/weather-new.txt](http://www.aprs.org/aprs12/weather-new.txt)


The specification contains two was of sending water gage data in APRS messages, either as part of a weather (wx) report or as a separate water gage object format.  Here are examples of the two formats:

According to the aprs12/weather-new.txt document above, there are many water gages that report on a governmental data network called FIRENET.  The flood gauge sensors send their data using the Object format as described on the APRS 1.1 and 1.2 specs. Here's an example:

  `;09428508 *061713z3401.40N/11424.75Ww3.57gh/82cfs`

Which is a standard OBJECT report with the text "3.57gh/82cfs".  This
means water gage number 09428508 with a reading of 3.57 GageHeight and
82 cubic feet per second.  061713z is a timestamp (6th day of the month at 17:15 zulu time) and 3401.40N/11424.75W is  34 degrees, 01 minutes, 40 seconds North Latitude and 114 degree, 24 minutes, 75 seconds W Longitude.













