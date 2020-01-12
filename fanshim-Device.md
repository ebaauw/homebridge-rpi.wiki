### `fanshim` Device

A `fanshim` device exposes a Pimoroni [Fan SHIM](https://shop.pimoroni.com/products/fan-shim).
The Fan SHIM contains the following devices:
- A LED on GPIOs 14 and 15.  This is exposed as a [`blinkt`](blinkt-device);
- A button on GPIO 17.  This is exposed as a [`button`](button-device);
- A fan on GPIO 18.  This is exposed as a [`switch`](switch-device).

Instead of specifying a single `fanshim` device, you can instead specify the LED, button, or fan separately.
This is useful when you want to use custom device names,
or when you don't want to expose all the Fan SHIM's devices.

The `fanshim` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.

