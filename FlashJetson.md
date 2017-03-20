# Flash Jetson TX1

## Pre-requirements

* Jetpack 3.0 must be installed on Host
* The installation is finished and the jetpack installation application ask for connecting the Jetson TX1

## Preparation

* Connect Jetson TX1 Development board to 
    * Ethernet
    * HDMI
    * Keyboard/Mouse
    * Host PC (USB midi)
    * Power

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/01_jetson_connections.png)

## Flash the Jetson 3.0

* select the the option "Device accesses Internet via router/switch" and press "Next >"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/02_flash_jetson.png)

* select "eth0" and press "Next >"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/03_flash_jetson.png)

* press "Next >"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/04_flash_jetson.png)

* start device in recovery mode by doing:
    * power down Jetson TX1
    * connect Host PC via USB midi connector
    * switch Jetson TX1 on
    * press "Force Recovery" button
    * press and release "Reset" button
    * wait 2 seconds
    * release "Force Recovery" button

* on Virtual Box setup only:
    * the device "Devices/USB/NVIDIA Corp APX" must be connected to Guest OS
    * for this the Virtual Box extension must be installed on Host and Guest
    * see: http://www.htpcbeginner.com/access-usb-drive-in-virtualbox-guest-os

* enter `lsusb` in a new terminal window
    * there must be an entry called "NVidia Corp."

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/05_flash_jetson.png)

* press Enter in "Post installation" console

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/06_flash_jetson.png)

* wait until flashing is finished (around 15 min)

* press enter when flashing is finished (maybe press enter several times, if nothing happens)

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/07_flash_jetson.png)

* Press "Finish" on JetPack L4T installation window

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/08_flash_jetson.png)

* reset Jetson TX1 by pressing "reset" to start the flashed Ubuntu on it

## Next Step

* [[Setup Jetson TX1|JetsonBasicSetup]]