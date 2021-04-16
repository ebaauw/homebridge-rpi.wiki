### `switch` Device

A `switch` device exposes any switchable on/off device connected to a GPIO pin, like a relay, LED, or fan.
Homebridge RPi configures the GPIO pin for output.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The device is exposed as a separate HomeKit accessory, with a _Switch_ service.
Through this service, you can control the GPIO output from HomeKit.

Set `pulse` to make the switch behave like a (stateless) pulse switch, instead of a (stateful) rocker switch.
With this setting, the switch turns off automatically after being turned on from HomeKit.
If you want to turn off the connected device automatically after a longer set duration, use a [`valve`](valve-device) device instead.

The `switch` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. set or report the switch as on when the GPIO state is low instead of high.
`pulse` | integer | The time (between 20ms and 5000ms) after which the switch is turned off automatically.