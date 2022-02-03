# PlexAmp Headless Music-player for Raspberry Pi
Based on armv7l HW.

NOTE!!!

Currently this script is broken due to updates of how the authentication happens with the plex-server, and it does not look like that will be fixed, see more here:
https://forums.plex.tv/t/plexamp-raspberry-pi-certificate-expired/747294

But looks like a new version of this client is in the works:
https://forums.plex.tv/t/future-of-plexamp-on-raspberry-pi/717577

NOTE!!!

This is assuming the the "Raspberry Pi OS Lite" image.<br />
<br />
It has been tested on following images:<br />
"2020-08-20-raspios-buster-armhf-lite"<br />
"2020-12-02-raspios-buster-armhf-lite"<br />
It should also work on the "DietPi_RPi-ARMv6-Buster" image, but cannot be guaranteed.<br />

## Script
The script will install NodeJS 9, configure HiFiBerry-HAT if you choose to, or set HDMI-as default for audio out, and installs Plexamp-v2.0.0-rPi-beta.2.
Plexamp will then run headless on the Raspberry Pi.
It can be controlled with a Plexamp client on another device, like your smartphone or desktop computer.

Release-notes:<br /> https://forums.plex.tv/t/plexamp-for-raspberry-pi-release-notes/368282

Please note, below information is for illustrative purposes only, and was what was used in this project. This is in no way exhaustive, or limiting what you can use for your project.

## Hardware, sound
HifiBerry cards:<br /> https://www.hifiberry.com

[The HifiBerry clone (PiFi Digi+) used for testing:](https://www.fasttech.com/p/5137000)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DIGI_Plus.jpg" width="500">

[Alternative HifiBerry clone (PiFi DAC+) card:](https://www.fasttech.com/p/5136900)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DAC_Plus.jpg" width="230">

More info on the PiFi Digi+ card:<br /> https://www.nielsmayer.com/xwiki/bin/view/Raspberry+Pi/Kodi+Audio+Heaven+With+PiFi+Digi+SPDIF+HAT+and+External+DAC

## Hardware, PSU
Power-supply used for minimizing noise from power-grid:<br /> <br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_PSU.jpg" width="150">
<br />
<br /> https://www.amazon.com/iPower-Supply-International-Travel-Adapters/dp/B01GNNXP0Y/

## Hardware, case
Case used for fan-less design:<br /> <br />
[eBay](https://www.ebay.com/itm/353758317044?hash=item525da389f4:g:TDUAAOSwPmhhgz6Y): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/s-l500.jpg" width="300">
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
