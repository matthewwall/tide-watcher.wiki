Options for integrating data into the town web site.

There are three types of data to distribute:
* current conditions
* history
* forecast

This applies to both weather and tide.  The specific observations include:
* wind speed and direction
* temperature
* humidity
* barometer
* rainfall
* tide height

## Option A: embedded

Embed data directly into the town website.

<table>
<tr>
<td>
<a href="town/current.png"><img src="town/current.png" width="200"/></a><br/>
Current Conditions<br/>
</td>
<td>
<a href="town/history.png"><img src="town/history.png" width="200"/></a><br/>
History<br/>
</td>
<td>
<a href="town/forecast.png"><img src="town/forecast.png" width="200"/></a><br/>
Forecast<br/>
</td>
</tr>
</table>

## Option B: publish to existing services

Perhaps the easiest destinations for the data are Weather Underground and Twitter.  These are well established and fairly well known, and there are uploaders for each in the `weewx` software.

Weather underground will receive weather data, but has no provisions for tide data.

Posts to twitter could include current conditions, including tide.  Twitter posts could also be made to notify when wind speeds or tide height exceed a certain threshold.

Sample weather underground page:

![wu-for-250-main](https://user-images.githubusercontent.com/6115213/198110720-d5a9885f-9055-4887-84d1-73bdddbfb0bd.png)
