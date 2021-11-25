### `lock` Device

A `lock` device exposes any switchable on/off device connected to a GPIO pin, like a relay, LED, or fan.
Homebridge RPi configures the GPIO pin for output.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.

The device is exposed as a separate HomeKit accessory, with a _Lock Mechanism_ service.
Through setting _Lock Target State_, you can control the GPIO output from HomeKit.
_Lock Current State_ is updated automatically, 500ms after the _Lock Target State_ has changed.

Set `pulse` for an electric strike lock.
With this setting, the lock locks automatically after being unlocked from HomeKit.

The `lock` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`pulse` | integer | The time (between 20ms and 5000ms) after which the lock is locked automatically.
`reversed` | boolean | The device state is reversed, i.e. set or report the lock as unlocked when the GPIO state is low instead of high.
