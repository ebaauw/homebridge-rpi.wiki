### `lock` Device

A `lock` device exposes a relay connected to a GPIO pin as lock.
Homebridge RPi configures the GPIO pin for output.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The device is exposed as a separate HomeKit accessory, with a _Lock Mechanism_ service.
Through this service, you can control the GPIO output from HomeKit.

The `lock` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. set or report the lock as closed when the GPIO state is low instead of high.
