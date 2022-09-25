### `button` Device

A `button` device exposes a push button connected to a GPIO pin.
Homebridge RPi configures the GPIO pin for input.
By default, Homebridge RPi configures the internal pull-up resister for the GPIO pin.
Homebridge RPi configures `pigpiod` to send real-time notifications when the GPIO state changes.
Homebridge RPi debounces the input signal.

All buttons devices for the same host are exposed under a single HomeKit accessory,
each as a separate _Stateless Programmable Switch_ service.
Through this service, you can configure actions in HomeKit,
for _Single Press_, _Double Press_, and _Long Press_.
Apple's Home app shows one tile for all the _Stateless Programmable Switch_ services,
with a separate _Button_ section per service in the _Configuration_ screen to configure the actions.
Note that you need a [home hub](https://support.apple.com/en-us/HT207057) for this.

The `button` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`pull` | string | The configuration of the internal pull-up/pull-down resistor for the GPIO pin: `off`, `down`, or `up` (default).
`reversed` | boolean | The device state is reversed, i.e. report the button as pressed when the GPIO pin is high instead of on low.
`debounceTimeout` | integer | Time in ms to ignore state changes after initial change.  Default 20ms.
`doublePressTimeout` | integer | Time in ms to wait after a release to see if button is pressed again for _Double Press_.  Default 500ms.<br>Set to 0 to disable _Double Press_ altogether.<br>Note that _Single Press_ events are delayed while Homebridge RPi waits for a possible second press.
`longPressTimeout` | integer | Time in ms between button press and release after which a _Long Press_ is issued.  Default: 1000ms.<br>Set to 0 to disable _Long Press_.