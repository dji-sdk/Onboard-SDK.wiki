Recently, there have been some queries regarding the reference that we use for Altitude in topics such as `TOPIC_BARO_FUSED`, `TOPIC_ALTITUDE_FUSIONED`,`TOPIC_GPS_FUSED` and `TOPIC_GPS_DETAILS`. Users were noticing relatively large negative values when the aircraft is on the ground. This post is the clarify the reference being used in these topics. 

###  ICAO

`
TOPIC_ALTITUDE_BAROMETER
`
`
TOPIC_GPS_FUSED
`
`
TOPIC_ALTITUDE_FUSIONED
`

The altitude value from the above 3 topics make use of the standard ICAO model to calculate the Altitude in meters. In addition to using the ICAO model, TOPIC_ALTITUDE_FUSIONED also makes use of onboard sensors to fuse the output. 

The ICAO model gives an MSL altitude of 1013.25mBar at 15 degree C and a temperature lapse rate of -6.5 degree C per 1000m. In your case, it may be possible that the take off altitude of the aircraft is recording a higher pressure than 1013.25mBar. Let's take an example - a weather station shows that SFO (San Francisco International Airport) had recently recorded a pressure of 1027.1mBar. SFO is 4m above MSL, yet, if you calculate the Pressure Altitude using the ICAO model, it relates to -114m. You can use an online calculator to similarly calculate the Pressure Altitude in your area. 

Quite often, a negative value is seen when reading Altitude from the above mentioned topics. You can read more about ICAO [here.](https://en.wikipedia.org/wiki/International_Standard_Atmosphere#ICAO_Standard_Atmosphere)

Also keep in mind that Pressure altitude is prone to discrepancies between sensors and you will not be able to record the same pressure altitude at a location between two aircrafts. 

We recommend using TOPIC_ALTITUDE_FUSIONED if you would like to track the Altitude of the aircraft. We will be updating ROS "local position" to track this topic. Furthermore, we are working on exposing a TOPIC that will allow you to track the Homepoint Altitude. This will eventually allow you to calculate the height of the aircraft above takeoff point. 

### WGS84

`
TOPIC_GPS_POSITION
`

The above topic uses WGS84 Altitude reference. 


