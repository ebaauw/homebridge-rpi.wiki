### `garage` Device

A `garage` device exposes any switchable on/off device connected to a GPIO pin, like a relay, LED, or fan.
Homebridge RPi configures the GPIO pin for output.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The device is exposed as a separate HomeKit accessory, with a _Garage Door Opener_ service.
Through setting _Target Door State_, you can control the GPIO output from HomeKit.
_Current Door State_ is updated automatically to _Openening_ or _Closing_ when setting _Target Door State_.
After 5000ms, it changes to _Open_ or _Closed_, matching the _Target Door State_.

Set pulse for an electric strike door. With this setting, the door closes automatically after being opened.

The `garage` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. set or report the garage door as open when the GPIO state is low instead of high.
`pulse` | integer | The time (between 20ms and 5000ms) after which the door is closed automatically.
