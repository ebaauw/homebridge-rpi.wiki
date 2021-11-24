### `lock` Device

A `lock` device exposes any switchable on/off device connected to a GPIO pin, like a relay, LED, or fan.
Homebridge RPi configures the GPIO pin for output.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The device is exposed as a separate HomeKit accessory, with a _Lock Mechanism_ service.
Through setting _Lock Target State_, you can control the GPIO output from HomeKit.
Note that the `lock` device doesn't support feedback from the actual lock.
_Lock Current State_ is updated automatically, 500ms after the _Lock Target State_ has changed.

The `lock` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. set or report the lock as closed when the GPIO state is low instead of high.
