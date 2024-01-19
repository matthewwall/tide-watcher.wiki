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


### Notes on Water Gauges support in APRS, 29Jun2006, modified 24Mar2011
These are specific notes related to support for water gages in APRS, and therefore, CWOP.

  [http://www.aprs.org/aprs12/watergage.txt](http://www.aprs.org/aprs12/watergage.txt)
  [http://aprs.org/flood-gauges.html](http://aprs.org/flood-gauges.html)

The following link discusses water gauge messages, as well as adding new sensors to APRS, in this case nuclear radiation after the Fukashima incident in Mar 2011.

  [http://www.aprs.org/aprs12/weather-new.txt](http://www.aprs.org/aprs12/weather-new.txt)


#### Water Gauge Object format

According to the aprs12/weather-new.txt document above, there are many water gauges that report on a governmental data network called FIRENET.  The flood gauge sensors send their data using the Object format as described on the APRS 1.1 and 1.2 specs. From the above link:

```
In June 06, water level gage info was added to APRS.  Two new 
symbols were introduced, one for H2O "/w" and the other for FLOOD "\w".  
The device can choose to send either of these symbols depending on its 
own threshold for "flooding".  The data format for these objects
appears to be: 

;09428508 *061713z3401.40N/11424.75Ww3.57gh/82cfs

Which is standard Object format with a text of "3.57gh/82cfs" meaning
gage height and cubic feet per second.
```

The ;09428508 is the Station number, next is a datetime of 061713z (6th day of the month at 17:15 UTC time) and 3401.40N/11424.75W is  34 degrees, 01 minutes, 40 seconds North Latitude and 114 degree, 24 minutes, 75 seconds W Longitude.

The simplest approach is, perhaps, to start with the Object format:

but modify the designations codes, for example:

   `;09428508 *061713z3401.40N/11424.75Ww3.57thNAVD88`

where "thNAVD88" indicates tide height relative to NAVD88.

Alternately "thN" be used as a shorthand for a measurement relative to NAVD88.

We could designate other water related measurements to be added to this format with a '/' character to separate them as show in the above water gauge example.


#### Water Gauge as part of Weather Report
The above linked document also describes a format for reporting water gauge as part of a weather report.

```
NEW:  We propose that water gage readings can also be included in
weather reports.  For benign water readings included with WX info
use the normal /_ weather symbol, unless the flood gage reading is
important when the F_ weather station with F overlay will be used.
When FLOOD conditions are reached, the symbol can change to a hazard
symbol (FH).

The height above or below flood or tide level in inches is included in 
the position comment string as Fxxxx and that string is chosen to be 
compatible with the standard APRS weather reporting parameters.  In 
addition, a voltage field Vvvv is also added. Thus, the usual APRS 
weather report string similar to:

  DIR/SPD/Gggg/Tttt/Rrrr/Pppp etc

is extended by adding these additional parameters for 

Fxxxx  water level above or below flood stage or mean tide in tenths
       of a foot.  Values can range between +999 and -999 in tenths 
       meaning -99.9 to +99.9 feet.  Meters are not used for the on
       air format because it gives too little or too much resolution
       to fit in the fixed length 4 bytes that are required.

Vxxx   battery volts in tenths   128 would mean 12.8 volts

Zxx    Device type
```







