Welcome to our IoT-Challenge wiki!
We made FamiLink, a device that seeks to provide a means to interact and check-up on distant, isolated relatives, in order to remind them that you still care about them, and despite the distance and hardship, you're still with them.

Our proof-of-function demonstration shows our device's check-up capabilities, which is:
1. Checking the person's environment:
> * By monitoring the [noise levels](https://github.com/DaddyShortMember/IoT-Challenge/wiki/Noise-Sensor) in their environment.
> * By monitoring the [humidity and temperature](https://github.com/DaddyShortMember/IoT-Challenge/wiki/Humidity-and-Temperature-Sensor) of their environment.
2. Checking the person's health:
> * Using a [heart rate sensor](https://github.com/DaddyShortMember/IoT-Challenge/wiki/Heartbeat-Sensor), we can obtain and transmit the person's vitals.
3. By allowing the person to interact with the device:
> * The person can [touch a sensor](https://github.com/DaddyShortMember/IoT-Challenge/wiki/Touch-Sensor) in the device, which transmits a 'touch' signal at will.

The data is sent to our [privately-owned webserver](https://github.com/DaddyShortMember/IoT-Challenge/wiki/Web-App), which collects the data and shows it to a user of our services.