# PlexAmp Headless Music-player for Raspberry Pi
Based on ARM64 HW.

This is assuming the the "Raspberry Pi OS Lite" image.<br />
<br />


## Script
The script will install nodeJS, configure HiFiBerry-HAT or allo-HAT if you choose to, or set HDMI-as default for audio out, and installs Plexamp-Linux-headless.
Plexamp will then run headless on the Raspberry Pi.
It can be controlled with a Plexamp client on another device, like your smartphone or desktop computer.

Release-notes:<br /> https://forums.plex.tv/t/plexamp-release-notes/221280/last

Please note, below information is for illustrative purposes only, and was what was used in this project. This is in no way exhaustive, or limiting what you can use for your project.

## Hardware, sound
HifiBerry cards:<br /> https://www.hifiberry.com

[The HifiBerry clone (PiFi Digi+) used for testing:](https://www.aliexpress.us/item/2251832672966709.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DIGI_Plus.jpeg" width="300">
<br /> [Secondary link.](https://www.aliexpress.us/item/2251832602908689.html)
<br /> 

[Alternative HifiBerry clone (PiFi DAC+) card:](https://www.aliexpress.us/item/32753605687.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DAC_Plus.jpg" width="300">

More info on the PiFi Digi+ card:<br /> https://web.archive.org/web/20221201230211/http://www.nielsmayer.com/xwiki/bin/view/Raspberry+Pi/Kodi+Audio+Heaven+With+PiFi+Digi+SPDIF+HAT+and+External+DAC

https://wiki.geekworm.com/DiGi%2B

Other supported cards:<br />
Allo Boss DAC cards https://www.allo.com/sparky-dac.html

JustBoom DAC/DIGI cards https://shop.justboom.co/collections/justboom

Sabre 9038Q2M-based audiophonics cards https://www.audiophonics.fr/en/dac-and-interface-modules/audiophonics-dac-i-sabre-es9038q2m-raspberry-pi-i2s-spdif-pcm-dsd-usb-c-power-supply-p-12795.html

## Hardware, PSU
Power-supply used for minimizing noise from power-grid:<br /> <br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_Standard.jpg" width="120">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_X.jpg" width="120">
<br />
<br /> https://www.amazon.com/iFi-SilentPower-iPower2-Upgrade-Electronics/dp/B08Y57ZPP3
<br /> https://www.amazon.com/iPower-Noise-Power-Supply-Adapter/dp/B0847SVCKT/130-5090343-5619340


## Hardware, case
Case used for fan-less design:<br /> <br />
[eBay1](https://www.ebay.com/itm/254561936466) [eBay2](https://www.ebay.com/itm/265505256312): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/s-l500.jpg" width="300">
[Amazon](https://www.amazon.com/Geekworm-Raspberry-Ultra-Thin-Aluminum-Compatible/dp/B07X5Y81C6/): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/CNC_Heatsink-case.jpg" width="300">
<br />

With additional HAT-cover:<br /> https://www.amazon.com/Raspberry-Universal-Protective-Geekworm-Enclosure/dp/B074T7D1V5<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT.jpg" width="300">
<br />

With additional HAT-cover and doorstep to stop it from moving around/slide off:<br /> https://www.amazon.com/gp/product/B01MFEC211<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT2.jpg" width="300">

[Alternative case for the HifiBerry clone (PiFi Digi+):](https://www.aliexpress.us/item/2251832808898257.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/pifi-case-alt.jpg" width="500">

End-result could be something like this:<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp_WiiM_Speaker_A.png" width="500">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp_WiiM_Speaker_B.png" width="500">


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
