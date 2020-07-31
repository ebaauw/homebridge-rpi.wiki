### `light` Device

A `light` device exposes a PWM light connected to a GPIO pin.
homebridge-rpi configures the GPIO pin for output.
Currently, homebridge-rpi is hard-coded to use `pigpiod`'s default frequency and range for PWM.

The device is exposed as a separate HomeKit accessory, with a _Lightbulb_ service.
Through this service, you can control the brightness from HomeKit.

The `light` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.