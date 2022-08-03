# PlexAmp Headless Music-player for Raspberry Pi
Based on ARM64 HW.

This is assuming the the "Raspberry Pi OS Lite" image.<br />
<br />
It has been tested on following images:<br />
"2022-04-07-raspios-bullseye-arm64-lite"<br />
It should also work on the "DietPi_RPi-ARMv6-Buster" image, but has not been tested/cannot be guaranteed.<br />

## Script
The script will install nodeJS.v12, configure HiFiBerry-HAT if you choose to, or set HDMI-as default for audio out, and installs Plexamp-Linux-headless.
Plexamp will then run headless on the Raspberry Pi.
It can be controlled with a Plexamp client on another device, like your smartphone or desktop computer.

Release-notes:<br /> https://forums.plex.tv/t/plexamp-release-notes/221280/46

Please note, below information is for illustrative purposes only, and was what was used in this project. This is in no way exhaustive, or limiting what you can use for your project.

## Hardware, sound
HifiBerry cards:<br /> https://www.hifiberry.com

[The HifiBerry clone (PiFi Digi+) used for testing:](https://www.aliexpress.com/item/32998739264.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DIGI_Plus.jpeg" width="300">

[Alternative HifiBerry clone (PiFi DAC+) card:](https://www.aliexpress.com/item/2255800477664436.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DAC_Plus.jpg" width="300">

More info on the PiFi Digi+ card:<br /> https://www.nielsmayer.com/xwiki/bin/view/Raspberry+Pi/Kodi+Audio+Heaven+With+PiFi+Digi+SPDIF+HAT+and+External+DAC

## Hardware, PSU
Power-supply used for minimizing noise from power-grid:<br /> <br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_Standard.jpg" width="120">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_X.jpg" width="120">
<br />
<br /> https://www.amazon.com/iFi-SilentPower-iPower2-Upgrade-Electronics/dp/B08Y57ZPP3
<br /> https://www.amazon.com/iPower-Noise-Power-Supply-Adapter/dp/B0847SVCKT/130-5090343-5619340


## Hardware, case
Case used for fan-less design:<br /> <br />
[eBay1](https://www.ebay.com/itm/264431697093) [eBay2](https://www.ebay.com/itm/175277183588): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/s-l500.jpg" width="300">
[Amazon](https://www.amazon.com/Geekworm-Raspberry-Ultra-Thin-Aluminum-Compatible/dp/B07X5Y81C6/): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/CNC_Heatsink-case.jpg" width="300">
<br />

With additional HAT-cover:<br /> https://www.amazon.com/Raspberry-Universal-Protective-Geekworm-Enclosure/dp/B074T7D1V5<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT.jpg" width="300">
<br />

With additional HAT-cover and doorstep to stop it from moving around/slide off:<br /> https://www.amazon.com/gp/product/B01MFEC211<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT2.jpg" width="300">

## Infrared-sensor
Optional, not part of script:<br />
Both of these clone PiFi-cards come with IR-sensor that works with lirc. However, there's GPIO conflicts by default.<br />
To disable/remove conflict: in /etc/modprobe.d/raspi-blacklist.conf, add:<br />
`blacklist lirc_rpi`<br />
To enable: in /boot/config.txt, for Wheezy and older, add:<br />
`dtoverlay=lirc-rpi,gpio_in_pin=26`<br />
To enable: in /boot/config.txt, for Jesse and newer, add:<br />
`dtoverlay=lirc-rpi:gpio_in_pin=26`<br />

Please remember, GPIO-number is not same as PIN-number, see image below.

<img src="https://raw.githubusercontent.com/odinb/bash-plexamp-installer/main/GPIO.png" width="800">

## Burning the image, and running the setup script.
See instructions here:<br />
https://github.com/odinb/bash-plexamp-installer/blob/main/README.md
