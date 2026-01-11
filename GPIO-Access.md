Homebridge RPi doesn't access the GPIO hardware directly.
Instead, it talks to a system service (a daemon) on the Raspberry Pi, which in turn interacts with the GPIO pins.
In addition to accessing the GPIO hardware, the service provides access to files and scripts.
Homebridge RPi uses these features to monitor remotely Raspberry Pi hardware and OS.

Unfortunately, there are two versions of this service.
While offering similar functions, they provide a different interface and support different hardware and software.

Historically, this service has been provided by the [`pigpio`](https://github.com/joan2937/pigpio) library, bundled with Raspberry Pi OS.
However, this library doesn't support the Raspberry Pi 5 hardware and is no longer bundled with Raspberry Pi OS v13 (trixie).
`pigpio` has been succeeded by [`lg`](https://github.com/joan2937/lg), which does support the Raspberry Pi 5 in addition to earlier models.
However, `lg` is bundled only with Raspberry Pi OS as of v12 (bookworm).

Library | Daemon | Port | Command<br>Line Tool | Pi 5<br>and later | Pi 4B<br>and earlier | trixie<br>and later| bookworm | bullseye<br>and earlier
-- | -- | -- | -- | -- | -- | -- | -- | --
[`lg`](https://github.com/joan2937/lg) | [`rgpiod`](https://abyz.me.uk/lg/rgpiod.html) | `8889` | [`rgs`](https://abyz.me.uk/lg/rgs.html) | yes | yes | yes | yes | no 1)
[`pigpio`](https://github.com/joan2937/pigpio) | [`pigpiod`](http://abyz.me.uk/rpi/pigpio/pigpiod.html) | `8888` | [`pigs`](http://abyz.me.uk/rpi/pigpio/pigs.html) | no | yes | no 2) | yes | yes

1) Technically, `lg` runs on bullseye, but this requires a manual download, build, and installation.
2) Technically, `pigpio` runs on trixie, but this requires a manual download, build, and installation.

Note that bullseye is currently in LTS, until August 2026.

Homebridge RPi v1 works exclusively with `pigpio`.
Homebridge RPi v2 works with both `lg` and `pigpio`.
It uses the port to determine to which service to connect; when no port has been specified, it defaults to `lg`.

In summary: for Homebridge RPi v2, you want to use `lg`, unless running Pi OS v11 (bookworm) or earlier.

- For `lg`, see [Install and Configure `rgpiod`](Install-and-Configure-%60rgpiod%60)
- For `pigpio`, see [Install and Configure `pigpiod`](Install-and-Configure-%60pigpiod%60)
