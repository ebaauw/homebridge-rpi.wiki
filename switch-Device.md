### `switch` Device

A `switch` device exposes any switchable on/off device connected to a GPIO pin, like a relay, LED, or fan.
homebridge-rpi configures the GPIO pin for output.

The device is exposed as a separate HomeKit accessory, with a _Switch_ service.
Through this service, you can control the GPIO output from HomeKit.
homebridge-rpi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The `switch` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.