### `doorbell` Device

A `doorbell` device exposes a door bell connected to a GPIO pin.
homebridge-rpi configures the GPIO pin for input.
Currently, homebridge-rpi is hard-coded to configure a pull-up resister for the GPIO pin.
homebridge-rpi configures `pigpiod` to send real-time notifications when the GPIO state changes.
homebridge-rpi debounces the input signal; currently this is hard-coded to 20 msec.

The device is exposed as a separate HomeKit accessory, with a _Doorbell_ service.
Home and Siri only support a _Doorbell_ service on a video doorbell accessory, so this accessory is somewhat weird.
The accessory won't show in Home, but when the doorbell is pressed, Home does issue a notification.
This notification cannot be disabled, as the accessory and the _Doorbell_ service aren't visible in Home.
In other HomeKit apps, Through this service, you can configure actions in HomeKit, for _Single Press_.
Apple's Home app shows one tile for all the _Stateless Programmable Switch_ services,
with a separate _Button_ section per service in the _Configuration_ screen to configure the actions.
Note that you need a [home hub](https://support.apple.com/en-us/HT207057) for this.
Currently, the timings for _Double Press_ and _Long Press_ are hard-coded to 500 msec and 1000 msec.

The `button` device uses the following config.json keys:

key | type | Description
--- | ---- | -----------
`name` | string | The name for the device in HomeKit.
`gpio` | integer | The GPIO pin.
`reversed` | boolean | The device state is reversed, i.e. report the door bell as pressed when the GPIO pin is high instead of on low.