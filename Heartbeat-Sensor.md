The heartbeat sensor, a MAX30100, tracks the user's vitals in real-time using infrared light. The user simply has to touch the sensor at the correct place, which is where the red and IR led are, and it measures their heartrate.

The sensor we used connects to the Raspberry Pi using a i2c connection, and sends two signals (as well as a timestamp and an ID of the sensor).

* Red: This is the measurement obtained by the red led. This helps measure oxygen levels in the blood.
* IR: This is the measurement obtained by the IR led. This measures the person's heartrate.