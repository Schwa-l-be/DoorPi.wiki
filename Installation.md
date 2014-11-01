# Installation


***
## Parts
1. Raspberry Pi Model B
2. PiFace
3. Soundcard like this: USB 2.0 Headset-Adapter (http://www.conrad.de/ce/de/product/872300)
4. SD-Card like this: microSDHC-Karte 16 GB Transcend Premium 300x Class 10 UHS-I inkl. SD-Adapter (http://www.conrad.de/ce/de/product/284241)

***

## Install Software

### Install Raspdebian

follow the instructions from http://www.raspbian.org/ to install basic image

### Prepare System

follow the instructions from https://github.com/mpodroid/door-berry/blob/master/doorberry.prepare

the script does the following:

1. Update the existing applications
2. update firmware with script rpi-update (http://goo.gl/1BOfJ)
3. set USB from 2.0 to 1.1 (more stable and prevent further problems)
4. deactivated internal Raspberry Pi sound card
5. reboot system

**_!Don't use NOOBS as operating-system - use really raspdebian!_**

### Install dependencies

follow the instructions from https://github.com/mpodroid/door-berry/blob/master/doorberry.install-dep

for my own project: i don't need to install asterisk and removed it from list (line 4)

### (optional) Install service

follow instructions from https://github.com/motom001/DoorPi/blob/master/docs/install/DoorPi.install

_maybe you have to edit:_

1. edit path @ line 22 in /docs/service/doorpi (https://github.com/motom001/DoorPi/blob/master/docs/service/doorpi)
2. the source path @ line 4 in /docs/install/DoorPi.install (https://github.com/motom001/DoorPi/blob/master/docs/service/doorpi)

