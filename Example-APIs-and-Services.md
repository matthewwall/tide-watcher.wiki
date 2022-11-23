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

### CoCoRaHS



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


[http://cocorahs.blogspot.com/](http://cocorahs.blogspot.com/)

Originated by the Colorado Climate Center at Colorado State University in 1998 after a major flood event in Ft. Collins in the previous year.

Entirely based on manual data capture using standardized and accurate 4” rain gauges.

Focus on educating participating members on how to accurately capture and record the data.

[https://www.cocorahs.org/Content.aspx?page=education](https://www.cocorahs.org/Content.aspx?page=education)

[https://www.cocorahs.org/Content.aspx?page=training_slideshows](https://www.cocorahs.org/Content.aspx?page=training_slideshows)

Examples of recent reports include both qualitative and quantitative information.

[https://www.cocorahs.org/ViewData/ListDailyPrecipReports.aspx](https://www.cocorahs.org/ViewData/ListDailyPrecipReports.aspx)

[https://www.cocorahs.org/ViewData/ListconditionmonitoringReports.aspx](https://www.cocorahs.org/ViewData/ListconditionmonitoringReports.aspx)

Observations submitted via email or ios/Android apps.  [Link to ios app](https://apps.apple.com/us/app/cocorahs-observer/id827714558)

“_When you have made 100 daily precipitation observations (multi-day reports not included) the data from your station becomes part of the CoCoRaHS data archived by the National Centers for Environmental Information (NCEI). Daily CoCoRaHS observations are ingested into the Global Historical Climate Network-Daily archive, the data set that includes all daily data from U.S. Cooperative network stations, airport weather stations, and CoCoRaHS. CoCoRaHS is the largest source of daily precipitation observations in the U.S., so you can see how important CoCoRaHS and your observations are to painting the national picture of precipitation throughout the United States. Precipitation normals are also calculated for CoCoRaHS stations based on their longevity and consistency of observations, a valuable addition to the climatology of precipitation across the country_.”


### 


### NWS Cooperative Observer Network

[https://www.weather.gov/coop/overview](https://www.weather.gov/coop/overview)

Formed in 1890.


    “_The National Weather Service (NWS) Cooperative Observer Program (Coop) is truly the Nation's weather and climate observing network of, by and for the people. More than 8,700 volunteers take observations on farms, in urban and suburban areas, National Parks, seashores, and mountaintops. The data are truly representative of where people live, work and play._”


    “_Observers generally record temperature and precipitation daily and electronically send those reports daily to the NWS and the National Climatic Data Center (NCDC). Many cooperative observers provide additional hydrological or meteorological data, such as evaporation or soil temperatures. Data is transmitted via telephone, computer or, in special cases, by mail. Equipment used at NWS cooperative stations may be owned by the NWS, the observer, or by a company or other government agency, as long as it meets NWS equipment standards._”


## Weather Underground API

Uploading weather data example:


```
    Payload = {'dateutc': 'now',
        'ID': 'YOURSTATIONIDHERE',
        'PASSWORD': 'YOURPASSWORDHERE',
        'tempf': Fahrenheit,
        'humidity': Humidity,
        'dewptf': DewPoint,
        'baromin': Mercury,
        'action': 'updateraw',
        'reamtlime': 1,
        'rtfreq': 540
        }


    try:
    requests.get('http://rtupdate.wunderground.com/
    weatherstation/updateweatherstation.php', params=Payload)
    except:
        sys.exit(-1)
```



## Hohonu

Ultrasonic Tide Level sensors with Solar and Cell/Satellite data comm.

[https://dashboard.hohonu.io/map-page?station=node-10076](https://dashboard.hohonu.io/map-page?station=node-10076)


## Obscape

Makes (Radar) Tide Level, Weather, Wave, Camera, etc  sensors with solar power and cellular/satellite data links.  We’re going to be installing one in Belfast (Level, Weather, Camera)

[Product Sheet for Water Level Sensor, Radar based](https://d3pcsg2wjq9izr.cloudfront.net/files/113707/download/1026350/113707_19_20210526083053677734.pdf)

[Data Portal Info](https://obscape.com/site/wp-content/uploads/2019/09/Obscape-Data-Sheet-DataPortal.pdf)

[Sample Report from Level Sensor](https://obscape.com/site/wp-content/uploads/2021/11/Sample_levelgauge_report.pdf)

[App Note on Tide Level Sample Averaging Optimization](https://obscape.com/portal/files/Obscape_ApplicationNote_LevelGauge_averaging.pdf)

Option for HTTP or JSON data fowarding


## DELFT-FEWS

FEWS: [Flood forecasting and Emergency Warning System](https://www.deltares.nl/en/software/flood-forecasting-system-delft-fews-2/)

Water Data collection and forecasting

[Obscape Weather/Level Import to DELFT-FEWS](https://publicwiki.deltares.nl/display/FEWSDOC/Obscape+Import) with field names

[IOC Sea Level Monitoring Import to DELFT-FEWS](https://publicwiki.deltares.nl/display/FEWSDOC/IOCSeaLevelMonitoring) station info + water level


## UNESCO Sea Water Level Station Monitoring Facility

IOC = Intergovernmental Oceanographic Commission

[http://www.ioc-sealevelmonitoring.org/index.php](http://www.ioc-sealevelmonitoring.org/index.php)

[Portland Maine NOAA Station](http://www.ioc-sealevelmonitoring.org/ssc/stationdetails.php?id=SSC-ptme)

[RLR (Revised Local Reference) Diagram for Portland Maine Station](https://psmsl.org/data/obtaining/rlr.diagrams/183.php)

[Meta Info for Portland](https://uhslc.soest.hawaii.edu/rqds/atlantic/doc/qa252a.dmt) (Quality Assessment from Univ of Hawaii)


