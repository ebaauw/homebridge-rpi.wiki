### `smoke` Device

A `smoke` device exposes a smoke, fire, or heat sensor connected to a GPIO pin.
homebridge-rpi configures the GPIO pin for input.
Currently, homebridge-rpi is hard-coded to configure a pull-up resister for the GPIO pin.
homebridge-rpi configures `pigpiod` to send real-time notifications when the GPIO state changes.
homebridge-rpi debounces the input signal; currently this is hard-coded to 20 msec.

The device is exposed as a separate HomeKit accessory, with a _Smoke Sensor_ service.
Through this service, you can monitor the smoke sensor state in HomeKit, or even configure HomeKit push notifications.

The `smoke` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. report smoke when the GPIO pin is high instead of low.