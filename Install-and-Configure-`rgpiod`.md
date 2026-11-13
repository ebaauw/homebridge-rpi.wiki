## Installation
The `rgpiod` daemon of the [`lg`](https://github.com/joan2937/lg) package has been part of the Raspberry Pi OS distribution since v12 (bookworm).
However, it isn't installed by default.
To install it, issue:
```bash
sudo apt install rgpiod rgpio-tools
```
After this, `rgs lgv` should work.

On Raspberry Pi OS v11 (bullseye) and earlier, you could download, compile and install `lg`, using [these instructions](https://abyz.me.uk/lg/download.html).
However, this is not for the faint-hearted and requires manual setup of the `rgpiod` service.

## Configuration

### Enable Remote Access and Access Control
Homebridge RPi and `rpi` will work with an unsecured `rgpiod`, but it is recommended to enable access control,
espicially when remote access is enabled.
When access control is enabled, a client needs to authenticate to `rgpiod` with a user and password.

The user and password used by Homebridge RPi can be specified per host in `config.json`.
The user and password used by `rpi` can be specified on the command line, using `-U` and `-P`.
Alternatively, these can be specified through the `$LG_USER` and `$LG_PASS` environment variables.
If none are specified, the user defaults to `homebridge-rpi` and the password defaults to empty.
Note that unlike `rgs`, neither Homebridge RPi nor `rpi` use `~/.lg_secret`.
```bash
export LG_USER=homebridge-rpi
export LG_PASS=MySecretPassword
echo "${LG_USER}=${LG_PASS}" > ~/.lg_secret
chmod 600 ~/.lg_secret
```
On the server side, `rgpiod` needs to be started with `-x` (to enable access control) and without `-l` (so that remote connections are enabled).
See [The rgpiod daemon](https://abyz.me.uk/lg/rgpiod.html) for details.
This is done by editing the service default file, `/etc/default/rgpiod`.

The permissions for the user need to be specified in the `permits` file in the `rgpiod` working directory, `/var/lib/rgpiod`.
The password needs to be specified in the `.lg_secret` file in the same directory.
See [Permissions](https://abyz.me.uk/lg/permits.html) for details.

The following code changes the default file, and overwrites the permissions and passwords:
```bash
sudo sed -i -e 's/^DAEMON_OPTS="-l"$/#&/' -e 's/#\(DAEMON_OPTS="-x"$\)/\1/' /etc/default/rgpiod
sudo sh -c 'cat - > /var/lib/rgpiod/permits' <<+++
[files]
$LG_USER=/tmp/getState.json r:\
/proc/cpuinfo r:\
/sys/devices/platform/cooling_fan/hwmon/hwmon*/pwm1 u:\
/sys/class/leds/PWR/brightness u:\
/sys/bus/usb/drivers/usb/*bind u:\
/sys/bus/w1/devices/28-*/temperature r

[gpio]
$LG_USER=*.*

[i2c]
$LG_USER=*.*

[notify]
$LG_USER=y

[shell]
$LG_USER=y
+++
sudo sh -c "echo '$LG_USER=$LG_PASS' > /var/lib/rgpiod/.lg_secret"
sudo systemctl restart rgpiod
```
After this, `rpi info` should work.

### Install `getState` Script
Homebridge RPi polls the run state of the Raspberry Pi by calling the `getState` script, provided by Homebridge RPi.
This script needs to be installed to the `rgpiod` CGI directory `/var/lib/rgpiod/cgi`:
```bash
sudo mkdir /var/lib/rgpiod/cgi
sudo sh -c 'cat > /var/lib/rgpiod/cgi/getState' <<'+++'
#!/bin/bash
# homebridge-rpi/var/lib/rgpiod/cgi/getState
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
