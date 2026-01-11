Homebridge RPi doesn't access the GPIO hardware directly.
Instead, it talks to a system service (a daemon) on the Raspberry Pi, which in turn interacts with the GPIO pins.
This also has the advantage that Homebridge RPi doesn't need any special privileges.

The system service can be configured for remote access, so Homebridge RPi can control GPIO devices connected to a remote Raspberry Pi.
In addition to accessing the GPIO hardware, the service provides (remote) access to files and scripts.
Homebridge RPi uses these features to monitor remotely the Raspberry Pi hardware and OS.
This also has the advantage that Homebridge RPi can run on any Homebridge supported system.

Unfortunately, there are two versions of this system service.
While offering similar functions, they provide a different interface and support different hardware and software.
In summary:
- For Homebridge RPi v2, you want to [Install and Configure `lg`](Install-and-Configure-%60rgpiod%60), unless your Raspberry Pi is running Raspberry Pi OS v11 (bullseye) or earlier.
- For Homebridge RPi v1, you need to [Install and Configure `pigpio`](Install-and-Configure-%60pigpiod%60), without support for the Raspberry Pi 5 (and later) nor for Rapberry Pi OS v13 (trixie) or later.

## Details

Historically, the system service was provided by the [`pigpio`](https://github.com/joan2937/pigpio) library, bundled with Raspberry Pi OS before v13 (trixie).
However, this library doesn't support the Raspberry Pi 5 hardware.
`pigpio` has been succeeded by [`lg`](https://github.com/joan2937/lg), which does support the Raspberry Pi 5 in addition to earlier models.
However, `lg` is bundled with Raspberry Pi OS only as of v12 (bookworm).

Homebridge RPi v1 works exclusively with `pigpio`.
Homebridge RPi v2 works with both `lg` and `pigpio`.
It uses the port to determine to which service to connect; when no port has been specified, it defaults to `lg`.


The following table compares `lg` versus `pigpio`.

. | [`lg`](https://github.com/joan2937/lg) | [`pigpio`](https://github.com/joan2937/pigpio)
-- | -- | --
Daemon | [`rgpiod`](https://abyz.me.uk/lg/rgpiod.html) | [`pigpiod`](http://abyz.me.uk/rpi/pigpio/pigpiod.html)
Port | `8889` | `8888`
Command-line tool | [`rgs`](https://abyz.me.uk/lg/rgs.html) | [`pigs`](http://abyz.me.uk/rpi/pigpio/pigs.html) 
Raspberry Pi 5<br>_(and later)_ | yes | no
Raspberry Pi 4B<br>_(and earlier)_ | yes | yes
Raspberry Pi OS v13 (trixie)<br>_(and later)_ | yes | no
Raspberry Pi OS v12 (bookworm) | yes | yes
Raspberry Pi OS v11 (bullseye)<br>_(and earlier)_ | no | yes
Homebridge RPi v2 | yes* | yes
Homebridge RPi v1 | no | yes
Setup Instructions | [Install and Configure `rgpiod`](Install-and-Configure-%60rgpiod%60) | [Install and Configure `pigpiod`](Install-and-Configure-%60pigpiod%60)

 *Work in progress