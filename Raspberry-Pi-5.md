I finally got my hands on the [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/).
I'll try and document my findings here.

## Hardware
For details, see the Raspberry Pi Documentation for the [Raspberry Pi 5](https://www.raspberrypi.com/documentation/computers/raspberry-pi-5.html#fan-case)

### Power LED
The Pi 5 has a single multicoloured LED that combines the power and activity LEDs from previous models.
The LED cannot be controlled (turned on or off).

### Power Button
I have yet to find a way to expose it, if at all possible.

### USB power
Like the Pi 4B, the Pi 5 has no support for cutting power to the USB ports.

### Fan
The Pi 5 needs active cooling.
Both the official [Raspberry Pi Case for Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5-case/)
and the [Raspberry Pi Active Cooler](https://www.raspberrypi.com/products/active-cooler/) connect to the fan header.
This header controls the fan speed through PWM, and reads the fan speed in rpm.
Both can be monitored through `/sys/devices/platform/cooling_fan/hwmon/hwmon2/pwm1` and `/sys/devices/platform/cooling_fan/hwmon/hwmon2/fan1_input` respectively.

### Serial Port
The internal UART on the Pi 5 has a dedicated header, and is not exposed through GPIO 14 and GPIO 15.
As far as I can tell, it's not possible to re-route the UART to the GPIO pins in software.
That means the HATs using the internal UART over GPIO won't work on the Pi 5.
This includes the RaspBee and RaspBee II.

### GPIO
The way the Pi 5 controls the GPIO pins is completely different form previous Pi models.
The GPIO is connected to the RP1 south bridge, instead of directly to the SoC.
Consequently, [`pigpio`](https://abyz.me.uk/rpi/pigpio/) no longer works.

[`lg`](http://abyz.me.uk/lg/index.html) looks promising as alternative, but I still have to look into that.
The `rgpiod` daemon is distributed with Pi OS Bookworm, but not with previous versions of Pi OS.
Also the `rgs` command-line utility is unavailable for installation through `apt` and needs to be compiled from sources.

### RasPiKey
I haven't been able to run 64-but Raspberry Pi OS bookworm from a RasPiKey, see https://www.uugear.com/forums/technial-support-discussion/raspikey-on-raspberry-pi-5/#post-328.

## Software
The Pi 5 requires Raspberry Pi OS [Bookworm](https://www.raspberrypi.com/news/bookworm-the-new-version-of-raspberry-pi-os/).
It won't run earlier Pi OS versions, including Bullseye.

There's no supported way to upgrade Bullseye to Bookwork; you'll need to create a new image and re-install/restore your applications to the new image.

### RealVNC
Bookworm comes with a new graphical system, Wayland.
Currenlty, RealVNC doesn't support Wayland.
To continue to use RealVNC, disable Wayland in favour of classic X11, in `raspi-config` (option _A6_ under _Avanced Settings_).

Alternatively, you could use wayvnc instead of RealVNC, but that requires a new VNC client.
The suggested [TigerVNC](https://tigervnc.org) sucks imho, so I'll stick to X11 for now.

### `syslog`
In bookworm, `syslog` has been replaced by `journalctl`.