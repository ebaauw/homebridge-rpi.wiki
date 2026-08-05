## Raspberry Pi

Each Raspberry Pi is exposed as a HomeKit accessory, with a _Temperature Sensor_ service, a _Lightbulb_ service, and a _Smoke Sensor_ service.
Through the _Temperature Sensor_ service, the Pi's CPU temperature can be monitored.
The _Lightbulb_ service provides control for the Pi's power LED.
The _Smoke Sensor_ triggers when the CPU frequency is throttled or when the Raspberry Pi experiences under voltage.
The _Temperature Sensor_ contains additional characteristics for CPU frequency, CPU voltage, whether the system currently has under voltage or has throttled the CPU frequency, system time, and system load.
As Apple's Home app doesn't support custom characteristics, you need to use another HomeKit app to monitor these.
Homebridge RPi also exposes a _History_ service, so
[Eve](https://www.evehome.com/en/eve-app) shows the history for the CPU temperature.

By default, HomeKit will send a push notification when the _Smoke Sensor_ triggers, but these can be configured in the Home app.
By setting `noSmokeSensor` in config.json, you can prevent Homebridge RPi from exposing the smoke sensor.
By setting `noPowerLed` in config.json, the _Lightbulb_ service can be suppressed.

### Polling

A Raspberry Pi contains internal sensors for CPU temperature, frequency, voltage.
These sensors are read using the `vcgencmd` command, see [Hardware Monitoring](https://github.com/ebaauw/homebridge-rpi/wiki/Hardware-Monitoring).
For the local Raspberry Pi, Homebridge RPi simply executes this command periodically.
Note that the user running Homebridge needs to be a member of the `video` group, to be allowed to run `vcgencmd`.

For a remote Raspberry Pi, Homebridge RPi contains a [script](https://github.com/ebaauw/homebridge-rpi/blob/master/opt/pigpio/cgi/getState) that executes these commands, saving the output into a JSON file.
Homebridge RPi periodically executes this script, and reads the output file, through the `pigpio` connection.

The rate for polling can be adjusted through the _Heartrate_ characteristic.
To prevent Homebridge RPi from polling the Raspberry Pi altogether, set `hidden` config.json.
With this setting, no _Temperature Sensor_ nor _Smoke Sensor_ service will be exposed.
Note that this will result in a _Not Supported_ accessory in Apple's Home app.

### USB Power
Raspberry Pi models with four USB 2.0 ports (the B+, 2B, 3B, and 3B+) support cutting power to the USB ports.
This might be used to control a USB fan or reading light.
Note however, that this works on all four ports at the same time, and that this also cuts the power to the LAN port.
Make sure to enable WiFi on the Pi, before trying this.
Note that there is no feedback from the Pi to report the actual USB power state.

To control the power to the USB ports from HomeKit, you need to:
- Set `usbPower` in config.json to expose an _Outlet_ service on the Raspberry Pi accessory;
- Make sure you have enabled and configured the `pigpiod` service on the local or remote Raspberry Pi, as described in the README under [Local Raspberry Pi Configuration](https://github.com/ebaauw/homebridge-rpi#local-raspberry-pi-configuration) or [Remote Raspberry Pi Configuration](https://github.com/ebaauw/homebridge-rpi#remote-raspberry-pi-configuration);
- Whitelist the files to control the power to the USB ports, so they can be accessed through `pigpiod`:
  ```bash
  sudo sh -c 'cat - > /opt/pigpio/access' <<+
  /proc/cpuinfo r
  /tmp/getState.json r
  /sys/class/leds/PWR/brightness w
  /sys/bus/usb/drivers/usb/unbind w
  /sys/bus/usb/drivers/usb/bind w
  +
  ```

## GPIO Devices

Homebridge RPi supports the following GPIO-connected devices:

Device    | State | I/O | HomeKit Service(s) | Description
--------- | ----- | --- |------- | ----
[`blinkt`](blinkt-device) | n/a<br>n/a<br>n/a<br> | out<br>out<br>out<br> | _Lightbulb_<br>...<br>_Lightbulb_ | Pimoroni Blink! or compatible.
[`button`](button-device)  | push | in | _Stateless Programmable Switch_ | Push button.
[`carbonmonoxide`](carbonmonoxide-device) | push | in | _Carbon Monoxide Sensor_ | CO sensor.
[`contact`](contact-device) | push | in | _Contact Sensor_ | Contact sensor.
[`dht`](dht-device) | poll | in/out | _Temperature Sensor_<br>_Humidity Sensor_ | DHTxx temperature/humidity sensor.
[`doorbell`](doorbell-device) | push | in | _Doorbell_ | Door bell.
[`ds18b20`](ds18b20-device) | poll | in | _Temperature Sensor_ | DS18B20 temperature sensor.
[`fan`](fan-device) | poll* | out | _Fan_ | Speed-controlled fan (using PWM).
[`fanshim`](fanshim-device) | n/a<br>push<br>push | out<br>in<br>out | _Lightbulb_<br>_Stateless Programmable Switch_<br>_Switch_ | Pimoroni FanShim.
[`garage`](garage-device) | push* | out | _Garage Door Opener_ | Garage door.
[`leak`](leak-device) | push | in | _Leak Sensor_ | Water leak sensor.
[`light`](light-device) | poll* | out | _Lightbulb_ | Dimmable light (using PWM).
[`lock`](lock-device) | push* | out | _Lock Mechanism_ | Lock.
[`motion`](motion-device) | push | in | _Motion Sensor_ | Motion sensor.
[`p9813`](p9813-device) | n/a<br>n/a<br>n/a<br> | out<br>out<br>out<br> | _Lightbulb_<br>...<br>_Lightbulb_ | Chain of P9813 LED Controllers.
[`servo`](servo-device) | poll* | out | _Switch_+ | Servo motor.
[`smoke`](smoke-device) | push | in | _Smoke Sensor_ | Smoke sensor.
[`switch`](switch-device) | push* | out | _Switch_ | Generic on/off device.
[`valve`](valve-device) | push* | out | _Valve_ | Generic valve device.

*) `lg` doesn't support shared access to (output) GPIOs, so the state reflects the last state set through Homebridge RPi.<br>
+) With added _Current Tilt Angle_ and _Target Tilt Angle_ characteristics.

`pigpiod` monitors the state of the GPIO pins, sending notifications on state changes.
For the binary devices, Homebridge RPi subscribes to these notifications.
Homebridge RPi polls the state of "level" devices, like `light` and `servo`.
The state of devices that are controlled using a serial signal cannot be retrieved.
For these devices, like the `blinkt`, Homebridge RPi echoes the state last set.
This might not be the actual state, when other programmes change the state as well, bypassing Homebridge RPi.

### Device State
For input devices, Homebridge RPi configures the corresponding GPIO pin to use the internal pull-up resistor.
This is appropriate in most cases, when the GPIO is connected to ground when the sensor detects something.
This means that the GPIO pin is high by default, and low on input.
To reverse this logic, set `reversed` in config.json.
<br>Set `pull` to `down` to configure the GPIO pin to use the internal pull-down resistor.
This is appropriate when the GPIO is connected to 3.3V when the sensor detects something.
Do not ever connect the GPIO to higher voltages, at the pain of frying the GPIO block on the Raspberry Pi.
As now the GPIO pin is low by default, and high on input, you might need to set `reversed` as well.
<br>Set `pull` to `off` to configure the GPIO pin without any internal resistor.
In this case, you (i.c. your sensor) needs to provide an external pull-up or pull-down resistor, or Homebridge RPi will see the input changing continuously.

For output devices, Homebridge RPi maps the device state to off when the corresponding GPIO pin is low; and to on when the pin is high.
To reverse this logic, set `reversed` in config.json.
In this case, you might want to set the pin to high when the Raspberry Pi boots, so the device is off by default.
This is best done in through [GPIO Control in `/boot/config.txt`](https://www.raspberrypi.com/documentation/computers/config_txt.html#gpio-control).
