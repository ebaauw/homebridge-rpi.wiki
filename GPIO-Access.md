Homebridge RPi doesn't access the GPIO hardware directly.
Instead, it talks to a system service (a daemon) on the Raspberry Pi, which in turn interacts with the GPIO pins.
Unfortunately, there are two versions of this service.
While offering similar functions, they provide a different interface and support different hardware and software.

Historically, this service has been provided by the [`pigpio`](https://github.com/joan2937/pigpio) library, bundled with Raspberry Pi OS.
However, this library doesn't support the Raspberry Pi 5 hardware.
`pigpio` has been succeeded by [`lg`](https://github.com/joan2937/lg), which does support the Raspberry Pi 5 in addition to earlier models.
However, it is bundled only with Raspberry Pi OS as of version 12, bookworm.

Library | Daemon | Port | Command<br>Line Tool | Pi 5<br>and later | Pi 4B<br>and earlier | bookworm<br>and later| bullseye<br>and earlier
-- | -- | -- | -- | -- | -- | -- | --
[`lg`](https://github.com/joan2937/lg) | [`rgpiod`](https://abyz.me.uk/lg/rgpiod.html) | `8889` | [`rgs`](https://abyz.me.uk/lg/rgs.html) | yes | yes | yes | no*
[`pigpio`](https://github.com/joan2937/pigpio) | [`pigpiod`](http://abyz.me.uk/rpi/pigpio/pigpiod.html) | `8888` | [`pigs`](http://abyz.me.uk/rpi/pigpio/pigs.html) | no | yes | yes | yes 

 *Technically, `lg` runs on bullseye, but this requires a manual download, build, and installation. 

Note that bullseye is currently in LTS, until August 2026.