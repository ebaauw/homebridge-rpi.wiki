Welcome to the homebridge-rpi wiki!

## Supported Devices

homebridge-rpi supports the following GPIO-connected devices:

Device    | State | HomeKit Service(s) | Description
--------- | ----- | ------- | ----
[`blinkt`](#blinkt-device) | n/a<br>n/a<br>n/a<br> | _Lightbulb_<br>...<br>_Lightbulb_ | Pimoroni Blink! or compatible.
[`button`](#button-device)  | push | _Stateless Programmable Switch_ | Push button.
[`contact`](#contact-device) | push | _Contact Sensor_ | Contact sensor.
[`fanshim`](#fanshim-device) | n/a<br>push<br>push | _Lightbulb_<br>_Stateless Programmable Switch_<br>_Contact Sensor_ | Pimoroni FanShim.
[`servo`](#servo-device) | poll | _Slat_ | Servo motor.
[`switch`](#switch-device) | push | _Switch_ | Generic on/off device.

### `blinkt` Device

A `blinkt` device exposes a Pimoroni [Blinkt!](https://shop.pimoroni.com/products/blinkt) or compatible device,
like the LED of the Pimoroni [Fan SHIM](https://shop.pimoroni.com/products/fan-shim).
These devices control a series of individually addressable LEDs, using two GPIO pins: one for the clock signal and one for the data signal.

The device is exposed as a separate HomeKit accessory, with a _Lightbulb_ service per LED.
Through this service, the LEDs brightness and colour can be controlled from HomeKit.
Note that the actual state of the LEDs cannot be obtained; HomeKit simply shows the latest state set through homebridge-rpi.
Any change made to the LEDs through another programme will not be reflected in HomeKit.

The `blinkt` device uses the following config.json keys:

key | type | B* | F* | Description
--- | ---- | - | - | -----------
`name` | string | | | The name for the device in HomeKit.
`gpioClock` | integer | 24 | 14 | The GPIO pin for the clock signal.
`gpioData` | integer | 23 | 15 | The GPIO pin for the data signal.
`nLeds` | integer | 8 | 1 | The number of LEDs.

*) **B**: Value for Blinkt!; **F**: Value for Fan SHIM.

### `button` Device

### `contact` Device

### `fanshim` Device

### `switch` Device
