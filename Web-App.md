Our dashboard allows a user to track a person's vitals and environment. It is simple, and is intended to be expanded with more functionalities eventually.

It does not store data. Instead, it relays it on real-time, as it is a welfare check device for the time being.

It shows the following data:

* Connection Status: Whether the web app has connected to the data relay broker using MQTT.
* Last Touch: A timestamp of the last time the touch sensor has been triggered.
* Noise Level: A real-time analysis of the noise in the person's environment.
* Last Noise Time: Intended for the finished product, shows when was the last time an abnormally loud noise was detected.
* Highest Noise Level: To go with the previous datum, shows what was the last abnormally loud noise.
* IR: Person's heartrate.
* RED: Person's blood-oxygen level.
* Temperature: Shows the temperature of the person's environment in Celcius.
* Humidity: Show's the humidity of the person's environment in a percentage.