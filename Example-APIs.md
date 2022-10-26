## Weather Underground

[https://support.weather.com/s/article/PWS-Upload-Protocol?language=en_US](https://support.weather.com/s/article/PWS-Upload-Protocol?language=en_US)

[https://blog.meteodrenthe.nl/2021/12/27/uploading-to-the-weather-underground-api/](https://blog.meteodrenthe.nl/2021/12/27/uploading-to-the-weather-underground-api/)

Request Type: GET

Required Parameters: ID, PASSWORD, dateutc, action



* action [action=updateraw] -- always supply this parameter to indicate you are making a weather observation upload
* ID [ID as registered by wunderground.com]
* PASSWORD [Station Key registered with this PWS ID, case sensitive]
* dateutc - [YYYY-MM-DD HH:MM:SS (mysql format)] In [Universal Coordinated Time (UTC)](http://en.wikipedia.org/wiki/UTC) (not local time)

NOTES:



* all fields must be url-escaped, e.g. SPACE character is %20
* maximum length of GET request is 2048 characters including URL
* There are also numerous Pollution related observation fields
* Max Upload rate: ??????

Optional Fields

    winddir - [0-360 instantaneous wind direction]
    windspeedmph - [mph instantaneous wind speed]
    windgustmph - [mph current wind gust, using software specific time period]
    windgustdir - [0-360 using software specific time period]
    windspdmph_avg2m  - [mph 2 minute average wind speed mph]
    winddir_avg2m - [0-360 2 minute average wind direction]
    windgustmph_10m - [mph past 10 minutes wind gust mph ]
    windgustdir_10m - [0-360 past 10 minutes wind gust direction]
    humidity - [% outdoor humidity 0-100%]
    dewptf- [F outdoor dewpoint F]
    tempf - [F outdoor temperature] 
     * for extra outdoor sensors use temp2f, temp3f, and so on
    rainin - [rain inches over the past hour)] -- the accumulated rainfall in the past 60 min
    dailyrainin - [rain inches so far today in local time]
    baromin - [barometric pressure inches]
    weather - [text] -- metar style (+RA)
    clouds - [text] -- SKC, FEW, SCT, BKN, OVC
    soiltempf - [F soil temperature]
     * for sensors 2,3,4 use soiltemp2f, soiltemp3f, and soiltemp4f
    soilmoisture - [%]
    * for sensors 2,3,4 use soilmoisture2, soilmoisture3, and soilmoisture4
    leafwetness - [%]
    + for sensor 2 use leafwetness2
    solarradiation - [W/m^2]
    UV - [index]
    visibility - [nm visibility]
    indoortempf - [F indoor temperature F]
    indoorhumidity - [% indoor humidity 0-100]



Example:


    https://weatherstation.wunderground.com/weatherstation/updateweatherstation.php?ID=KCASANFR5&PASSWORD=XXXXXX&dateutc=2000-01-01+10%3A32%3A35&winddir=230&windspeedmph=12&windgustmph=12&tempf=70&rainin=0&baromin=29.1&dewptf=68.2&humidity=90&weather=&clouds=&softwaretype=vws%20versionxx&action=updateraw


##  Citizen Weather Observer Program - CWOP

[http://www.wxqa.com/](http://www.wxqa.com/)
[http://pond1.gladstonefamily.net/aprswxnet.html](http://pond1.gladstonefamily.net/aprswxnet.html)

[http://www.findu.com/citizenweather/citizenweather.html](http://www.findu.com/citizenweather/citizenweather.html)

Sample Python Code to send messages over websockets: [https://github.com/kd7lxl/pywxtd](https://github.com/kd7lxl/pywxtd)



* Create account: [http://www.findu.com/citizenweather/cw_form.html](http://www.findu.com/citizenweather/cw_form.html)
* API: [http://www.wxqa.com/faq.html](http://www.wxqa.com/faq.html)

Communication protocol: WebSocket

#CWOP / APRS Parameters

    APRS_HOST = 'cwop.aprs.net'
    APRS_PORT = 14580
    APRS_USER = 'your DW ID (like EW7667 for our station)'
    APRS_PASS = '*****'
    CALLSIGN = 'your DW ID (like EW7667 for our station)'
    STATION_TYPE = 'IOTWeatherPi'
    ELEVATION = 630 # meters above sea-level
      The format is "ddmm.hhN/dddmm.hhW" without the quotation marks, where d is degrees, m is minutes and h is hundredths of minutes.
    STATIONLATITUDE = '4739.22N'
    STATIONLONGITUDE ='11705.11W'

See more details on message format here: [https://github.com/matthewwall/tide-watcher/wiki/Sensor-Data-Communications#aprscwop](https://github.com/matthewwall/tide-watcher/wiki/Sensor-Data-Communications#aprscwop)

Recent Parsed messages from the Belfast Harbor weather station: [http://www.findu.com/cgi-bin/wx.cgi?call=FW6428&last=240](http://www.findu.com/cgi-bin/wx.cgi?call=FW6428&last=240)

Example of Raw and corresponding Parsed weather message

```
FW6428>APRS,TCPXX*,qAX,CWOP-3:@232320z4425.73N/06900.23W_324/003g005t055r000p000P000h93b10293L000.DsWLL

time (UTC)     | tempF | winddirection | speedMPH | gustMPH | rain 1hrin | rain 24hrin | rain mnin | humidity% | barometermb
20221023232043 | 55    | 324           | 3.0      | 5.0     | 0.00       | 0.00        | 0.00      | 93        | 1029.3 `
```


##  PWS Weather
Update Rate: Max Update Rate:  once per minute


##  UK WOW

When you set up a weather station on the WOW site, you provide information about the stations's location, make/model, etc.  You also provide information that helps determine related to the data quality for your station such as how/where the wind sensors are mounted, whether sensors have been calibrated within the past 10 years or not, etc.

Once the stations is registered, you receive a station ID and an Authentication Key.

You can then use the API to upload weather observation data:
https://wow.metoffice.gov.uk/support/dataformats#automatic

HTTP Request Types: GET or POST

Example GET request:
```
http://wow.metoffice.gov.uk/automaticreading?siteid=123456&siteAuthenticationKey=654321
  &dateutc=2011-02-02+10%3A32%3A55&winddir=230&windspeedmph=12&windgustmph=12&windgustdir=25
  &humidity=90&dewptf=68.2&tempf=70&rainin=0&dailyrainin=5&baromin=29.1&soiltempf=25
  &soilmoisture=25&visibility=25&softwaretype=weathersoftware1.0
```



##  AWEKAS - Automatisches WEtterKArten System
##  Windy


