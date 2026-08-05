## Installation
The `pigpiod` daemon of the [`pigpio`](https://github.com/joan2937/pigpio) package was part of the Raspberry Pi OS distribution until v12 (bookworm).
It should be installed and enabled automatically.
To verifiy, run `pigs hwver`.

Note that `pigpio` doesn't support the Raspberry Pi 5, because it has different GPIO hardware than earlier models.
When run on a Raspberry Pi 5, `pigpiod` exits with an error and `pigs hwver` will report `socket connect failed`.

When needed, `pigpiod` can be installed and enabled manually:
To install it, issue:
```bash
sudo apt install pigpiod pigpio-tools
sudo systemctl enable pigpiod
sudo systemctl start pigpiod
```
After this, `pigs hwver` should work.

On Raspberry Pi OS v13 (trixie) and later, you could download, compile and install `pigpio`, using [these instructions](https://abyz.me.uk/rpi/pigpio/download.html).
However, this is not for the faint-hearted and requires manual setup of the `pigpiod` service.

## Configuration

### Enable Remote Access and Access Control
On the server side, `pigpiod` needs to be started without `-l` (so that remote connections are enabled).
See [pigpio daemon](https://abyz.me.uk/rpi/pigpio/pigpiod.html) for details.
This can be done through `sudo raspi-config`, under _3 Interface Options_, _18 Remote GPIO_.
This creates a drop-in configuration in `/etc/systemd/system/pigpiod.service.d/public.conf`, removing the `-l` option.

The permissions to access files need to be specified in the `access` file in the `pigpiod` working directory, `/opt/pigpiod`.

The following code creates the drop-in and configures file access:
```bash
sudo mkdir /etc/systemd/system/pigpiod.service.d
sudo sh -c 'cat - > /etc/systemd/system/pigpiod.service.d/public.conf' <<+++
[Service]
ExecStart=
ExecStart=/usr/bin/pigpiod
+++
sudo sh -c 'cat - > /opt/pigpiod/access' <<+++
/proc/cpuinfo r
/tmp/getState.json r
/sys/class/leds/PWR/brightness w
/sys/bus/usb/drivers/usb/unbind w
/sys/bus/usb/drivers/usb/bind w
/sys/bus/w1/devices/28-*/temperature r
+++
sudo systemctl daemon-reload
sudo systemctl restart pigpiod
```
After this, `rpi info` should work.

### Install `getState` Script
Homebridge RPi polls the run state of the Raspberry Pi by calling the `getState` script, provided by Homebridge RPi.
This script needs to be installed to the `pigpiod` CGI directory `/opt/pigpiod/cgi`:
```bash
sudo mkdir /opt/pigpiod/cgi
sudo sh -c 'cat > /opt/pigpio/cgi/getState' <<'+++'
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
sudo chmod 755 /opt/pigpio/cgi/getState
```
After this, `rpi state` should work.
