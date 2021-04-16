### `button` Device

A `button` device exposes a push button connected to a GPIO pin.
Homebridge RPi configures the GPIO pin for input.
By default, Homebridge RPi configures the internal pull-up resister for the GPIO pin.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.
Homebridge RPi debounces the input signal; currently this is hard-coded to 20 msec.

All buttons devices for the same host are exposed under a single HomeKit accessory,
each as a separate _Stateless Programmable Switch_ service.
Through this service, you can configure actions in HomeKit,
for _Single Press_, _Double Press_, and _Long Press_.
Apple's Home app shows one tile for all the _Stateless Programmable Switch_ services,
with a separate _Button_ section per service in the _Configuration_ screen to configure the actions.
Note that you need a [home hub](https://support.apple.com/en-us/HT207057) for this.
Currently, the timings for _Double Press_ and _Long Press_ are hard-coded to 500 msec and 1000 msec.

The `button` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`pull` | string | The configuration of the internal pull-up/pull-down resistor for the GPIO pin: `off`, `down`, or `up` (default).
`reversed` | boolean | The device state is reversed, i.e. report the button as pressed when the GPIO pin is high instead of on low.