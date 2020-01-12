Welcome to the homebridge-rpi wiki!

## Supported Devices

homebridge-rpi supports the following GPIO-connected devices:

Device    | State | HomeKit Service(s) | Description
--------- | ----- | ------- | ----
[`blinkt`](blinkt-device) | n/a<br>n/a<br>n/a<br> | _Lightbulb_<br>...<br>_Lightbulb_ | Pimoroni Blink! or compatible.
[`button`](button-device)  | push | _Stateless Programmable Switch_ | Push button.
[`contact`](#contact-device) | push | _Contact Sensor_ | Contact sensor.
[`fanshim`](#fanshim-device) | n/a<br>push<br>push | _Lightbulb_<br>_Stateless Programmable Switch_<br>_Contact Sensor_ | Pimoroni FanShim.
[`servo`](#servo-device) | poll | _Slat_ | Servo motor.
[`switch`](#switch-device) | push | _Switch_ | Generic on/off device.
