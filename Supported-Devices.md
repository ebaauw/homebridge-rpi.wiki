## Raspberry Pi

A Raspberry Pi contains internal sensors for CPU temperature, frequency, voltage.
These sensors are read using the `vcgencmd` command.
The Raspbian Linux operating system provides `date` to read the system time, and `uptime` to read the load average.
homebridge-rpi contains a [script](https://github.com/ebaauw/homebridge-rpi/blob/master/opt/pigpio/cgi/vcgencmd) that executes these commands, saving the output into a file.
homebridge-rpi periodically executes this command, through the `pigpiod` daemon, processing the output.

Each Raspberry Pi is exposed as a HomeKit accessory, with a _Temperature Sensor_ service.
Through this service, the Pi's CPU temperature can be monitored.



The _Temperature Sensor_ contains additional characteristics for CPU frequency, CPU voltage, system load, and whether the system currently has under voltage or throttled the CPU frequency.
As Apple's Home app doesn't support custom characteristics, you need to use another HomeKit app to monitor these.
homebridge-zp also exposes a _History_ service, so
[Eve](https://www.evehome.com/en/eve-app) shows the history for the CPU temperature.

## GPIO Devices

homebridge-rpi supports the following GPIO-connected devices:

Device    | State | HomeKit Service(s) | Description
--------- | ----- | ------- | ----
[`blinkt`](blinkt-device) | n/a<br>n/a<br>n/a<br> | _Lightbulb_<br>...<br>_Lightbulb_ | Pimoroni Blink! or compatible.
[`button`](button-device)  | push | _Stateless Programmable Switch_ | Push button.
[`contact`](contact-device) | push | _Contact Sensor_ | Contact sensor.
[`fanshim`](fanshim-device) | n/a<br>push<br>push | _Lightbulb_<br>_Stateless Programmable Switch_<br>_Contact Sensor_ | Pimoroni FanShim.
[`servo`](servo-device) | poll | _Slat_ | Servo motor.
[`switch`](switch-device) | push | _Switch_ | Generic on/off device.
