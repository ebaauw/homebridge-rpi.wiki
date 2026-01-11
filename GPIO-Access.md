Homebridge RPi doesn't access the GPIO hardware directly.
Instead, it talks to a system service (a daemon) on the Raspberry Pi, which in turn interacts with the GPIO pins.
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
It uses the port to determine to which daemon to connect; when no port has been specified, it defaults to `lg`.

In summary: for Homebridge RPi v2, you want to use `lg`, unless running Pi OS v11 (bookworm) or earlier.

- [Install and Configure `rgpiod`](Install-and-Configure-%60rgpiod%60)
- [Install and Configure `pigpiod`](Install-and-Configure-%60pigpiod%60)

## Install and Configure `rgpiod`

### Installation
The `rgpiod` daemon of the `lg` package is part of the Raspberry Pi OS distribution since v12 (bookworm), but not installed by default.
To install it, issue:
```bash
sudo apt install rgpiod rgpio-tools
rgs lgv
```

On Raspberry Pi OS v11 (bullseye) and earlier, you could download, compile and install `lg`, using [these instructions](https://abyz.me.uk/rpi/pigpio/download.html).
However, this is not for the faint-hearted and requires manual setup of the `rgpiod` service.

### Configuration

#### Enable Access Control
Homebridge RPi and `rpi` will work with an unsecured `rgpiod`, but it is recommended to enable access control.
When enabled, a client needs to authenticate to `rgpiod` using a user and password.

The user and password used by Homebridge RPi can be specified per host in `config.json`.
The user and password used by `rpi` can be specified on the command line, using `-U` and `-P`.
Alternatively, these can be specified through the `$LG_USER` and `$LG_PASS` environment variables.
If none are specified, the user defaults to `homebridge-rpi` and the password default to empty.
Note that unlike `rgs`, neither Homebridge RPi nor `rpi` use `~/.lg_secret`.
```bash
export LG_USER=homebridge-rpi
export LG_PASS=secret_password
```
On the server side, `rgpiod` needs to be started with `-x` (to enable access control) and without `-l` (so that remote connections are enabled).
See [The rgpiod daemon](https://abyz.me.uk/lg/rgpiod.html) for details.
This is done by editing the service default file, `/etc/default/rgpiod`.

The permissions for the user need to be specified in the `permits` file in the `rgpiod` working directory, `/var/lib/rgpiod`.
The password needs to be specified in the `.lg_secret` file in the same directory.
See [Permissions](https://abyz.me.uk/lg/permits.html) for details.

The following code changes the default file, and overwrite the permissions and passwords:
```bash
sudo sed -i -e 's/^DAEMON_OPTS="-l"$/#&/' -e 's/#\(DAEMON_OPTS="-x"$\)/\1/' /etc/default/rgpiod
sudo sh -c 'cat - > /var/lib/rgpiod/permits' <<+++
[files]
$LG_USER=/tmp/getState.json r:\
/proc/cpuinfo r:\
/sys/devices/platform/cooling_fan/hwmon/hwmon*/pwm1 u:\
/sys/class/leds/PWR/brightness u:\
/sys/bus/usb/drivers/usb/*bind u

[gpio]
$LG_USER=*.*

[i2c]
$LG_USER=*.*

[notify]
$LG_USER=y

[shell]
$LG_USER=y
+++
sudo sh -c "echo 'homebridge-rpi=$LG_PASS' > /var/lib/rgpiod/.lg_secret"
sudo systemctl restart rgpiod
```
After this, `rpi info` should work.

#### Install `getState` Script
Homebridge RPi polls the run state of the Raspberry Pi by calling the `getState` script, provided by Homebridge RPi.
This script needs to be installed to the `rgpiod` CGI directory `/var/lib/rgpiod/cgi`:
```bash
sudo mkdir /var/lib/rgpiod/cgi
sudo sh -c 'cat > /var/lib/rgpiod/cgi/getState' <<'+++'
#!/bin/bash
# homebridge-rpi/opt/pigpio/cgi/getState
# Copyright © 2019-2026 Erik Baauw.  All rights reserved.
#
# Homebridge plugin for Raspberry Pi.

umask 022
exec 2> /dev/null
exec > /tmp/getState.json

cat - <<+
{\
"date":"$(date -uIseconds)",\
"boot": "$(uptime -s)",\
"fan": "$(cat /sys/devices/platform/cooling_fan/hwmon/hwmon?/pwm1)",\
"freq":"$(vcgencmd measure_clock arm)",\
"load":"$(uptime)",\
"powerLed": "$(cat /sys/class/leds/PWR/brightness)",\
"swap": "$(swapon --show=size,used --noheadings --bytes)",\
"temp":"$(vcgencmd measure_temp)",\
"throttled":"$(vcgencmd get_throttled)",\
"volt":"$(vcgencmd measure_volts)"\
}
+
+++
sudo chmod 755 /var/lib/rgpiod/cgi/getState
```
After this, `rpi state` should work.

## Install and Configure `pigpiod`
