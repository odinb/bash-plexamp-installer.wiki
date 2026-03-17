## Table of Contents
- [PlexAmp Headless Music-player for Raspberry Pi](#plexamp-headless-music-player-for-raspberry-pi)
  - [Script](#script)
  - [Hardware, sound](#hardware-sound)
  - [Hardware, PSU](#hardware-psu)
  - [Hardware, case](#hardware-case)
  - [Infrared-sensor](#infrared-sensor)
  - [Creating the image, and running the setup script](#creating-the-image-and-running-the-setup-script)

# PlexAmp Headless Music-player for Raspberry Pi
Based on ARM64 HW.

This is assuming the the "Raspberry Pi OS Lite (64-bit)" image.<br />

## Script
The script will install Node.js, configure HiFiBerry-HAT, other supported audio-HAT or USB Audio if you choose to, or set HDMI-as default for audio out, and then installs Plexamp-Linux-headless.
Plexamp will then run headless on the Raspberry Pi.
It can be controlled with a Plexamp client on another device, like your smartphone or desktop computer.

Release-notes:<br /> https://forums.plex.tv/t/plexamp-release-notes/221280/last

Please note, below information is for illustrative purposes only, and was what was used in this project. This is in no way exhaustive, or limiting what you can use for your project.

## Hardware, sound
HifiBerry cards:<br /> https://www.hifiberry.com

[The HifiBerry clone (PiFi Digi+) used for testing:](https://www.aliexpress.us/item/2251832868289924.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DIGI_Plus.jpeg" width="300">
<br /> [Secondary link.](https://www.aliexpress.us/item/3256803412556700.html)
<br /> [Tertriary link.](https://www.aliexpress.us/item/3256809103113216.html)
<br /> 

[Alternative HifiBerry clone (PiFi DAC+) card:](https://www.aliexpress.us/item/3256809534313955.html)
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/DAC_Plus.jpg" width="300">
<br /> [Secondary link.](https://www.aliexpress.us/item/3256809542478873.html)
<br /> [Tertriary link.](https://www.aliexpress.us/item/2251832659544047.html)

[Alternative search on AliExpress for HifiBerry clones:](https://www.aliexpress.us/w/wholesale-PIFI-Digi-DAC%2BHIFI-DAC-Audio-Sound-Card-Module-I2S.html)

More info on the PiFi Digi+ card:<br /> https://web.archive.org/web/20221201230211/http://www.nielsmayer.com/xwiki/bin/view/Raspberry+Pi/Kodi+Audio+Heaven+With+PiFi+Digi+SPDIF+HAT+and+External+DAC

Other supported cards:<br />
Allo Boss DAC cards https://www.allo.com/sparky-dac.html

JustBoom DAC/DIGI cards https://www.seeedstudio.com/JustBoom-Digi-HAT-for-the-Raspberry-Pi-p-2852.html<br />
https://ameridroid.com/products/justboom-dac-universal

Sabre 9038Q2M-based audiophonics cards https://www.audiophonics.fr/en/dac-and-interface-modules/audiophonics-dac-i-sabre-es9038q2m-raspberry-pi-i2s-spdif-pcm-dsd-usb-c-power-supply-p-12795.html

Alterntively, you can try a USB Audio-card, personally this one has been tested:
[S.M.S.L. PO100 2024:](https://www.smsl-audio.com/portal/product/detail/id/903.html), it uses the XMOS XU316 chip for bit-perfect audio with Plexamp Headless.<br />
Amazon should have them: https://www.amazon.com/dp/B09W5NN5WM<br />
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/SMSL_PO100_2024.jpg" width="300">

An optional USB Audio-card could be this one:
[DoukAudio U2 USB to SPDIF Converter & DDC Reclocker:](https://doukaudio.com/products/usb-to-spdif-converter-xmos-xu316-coaxial-optical-toslink-ddc-digital-interface), it also uses the XMOS XU316 chip for bit-perfect audio with Plexamp Headless.<br />
Amazon should have them: https://www.amazon.com/DoukAudio-USB-SPDIF-Converter-Audiophiles/dp/B0FXGLXPM2<br />
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Douk_Audio_U2.jpg" width="300">

## Hardware, PSU
Power-supply used for minimizing noise from power-grid:<br /> <br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_Standard.jpg" width="120">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/ifi_X.jpg" width="120">
<br />
<br /> https://www.amazon.com/iFi-SilentPower-iPower2-Upgrade-Electronics/dp/B08Y57ZPP3
<br /> https://www.amazon.com/iPower-Noise-Power-Supply-Adapter/dp/B0847SVCKT/130-5090343-5619340<br />
<br /> or just the OEM PSU for the RPi5: https://www.raspberrypi.com/products/27w-power-supply/
<br /> or from Microcenter: https://www.microcenter.com/product/671926/27W_USB-C_PSU_-_White<br />
<br /> <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/PSU_RPi5.jpg" width="300">

Supposedldly, for a Pi‑based streamer feeding an external DAC over USB, Toslink, or well‑isolated I2S HAT, many people find the official supply perfectly fine, because the DAC’s own regulation and isolation dominate audible noise.
If your audio chain is well‑designed (galvanic isolation, separate PSU for the DAC/amp), changing the Pi PSU typically yields little or no audible difference.

Basically the theory is, if you use:
- USB DAC with good internal regulation → the official supply is usually fine
- HAT DAC powered directly from the Pi 5 V rail → cleaner PSU can help

Most audible improvements actually come from DAC isolation, not just the PSU.


## Hardware, case
Case used for fan-less design:<br /> <br />
[eBay1](https://www.ebay.com/itm/388518756186) [eBay2](https://www.ebay.com/itm/358135446567): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/s-l500.jpg" width="300">
[Amazon](https://www.amazon.com/Geekworm-Raspberry-Ultra-Thin-Aluminum-Compatible/dp/B07X5Y81C6/): <img src="https://github.com/odinb/bash-plexamp-installer/blob/main/CNC_Heatsink-case.jpg" width="300">
<br />

With additional HAT-cover:<br /> https://www.amazon.com/Raspberry-Universal-Protective-Geekworm-Enclosure/dp/B074T7D1V5<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT.jpg" width="300">
<br />

With additional HAT-cover and doorstop to stop it from moving around/slide off:<br /> https://www.amazon.com/gp/product/B01MFEC211<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp-HAT2.jpg" width="300">

End-result could be something like this:<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp_WiiM_Speaker_A.png" width="500">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Plexamp_WiiM_Speaker_B.png" width="500">

For the Raspberry Pi 5, the [Argon NEO 5 M.2 NVME PCIE Case](https://argon40.com/products/argon-neo-5-m-2-nvme-for-raspberry-pi-5) is really nice:<br /> https://www.amazon.com/Argon-NVME-PCIE-Aluminum-Built/dp/B0CRH8V95R<br />
<br /><img src="https://github.com/odinb/bash-plexamp-installer/blob/main/Argon_NEO_NVME-case.jpg" width="450">

End-result could be something like this:<br />
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/SMSL.jpg" width="500">
<img src="https://github.com/odinb/bash-plexamp-installer/blob/main/SMSL_PO100.jpg" width="500">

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

## Creating the image, and running the setup script.
See instructions here:<br />
https://github.com/odinb/bash-plexamp-installer/blob/main/README.md
