# Jeston TX1 Basic Setup (Swap Memory)

## Pre-requirement

* A freshly flashed Jetson TX1 with L4T 24.2.1 (from jetpack 3.0)
* The repository https://github.com/jetsonhacks/postFlashTX1 is available at location `~/postFlashTX1` as described in [[Remove Libre-Office from Jetson|JetsonBasicSetupOffice]]

## Setup SSD as Swap-Memory

* switch off Jetson

* plug SSD into SATA slot on Jetson Board

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/13_jetson_setup.png)

* switch Jetson on

* find device name for SSD:

```
sudo fdisk -l
```

* this should show something like that:

```
Disk /dev/sda: 119.2 GiB, 128035676160 bytes, 250069680 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mmcblk0: 14.7 GiB, 15758000128 bytes, 30777344 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 00000000-0000-0000-0000-000000000000

Device             Start      End  Sectors  Size Type
/dev/mmcblk0p1        34 29360161 29360128   14G Microsoft basic data
/dev/mmcblk0p2  29360162 29364257     4096    2M Microsoft basic data
/dev/mmcblk0p3  29364258 29372449     8192    4M Microsoft basic data
/dev/mmcblk0p4  29372450 29376545     4096    2M Microsoft basic data
/dev/mmcblk0p5  29376546 29388833    12288    6M Microsoft basic data
/dev/mmcblk0p6  29388834 29397025     8192    4M Microsoft basic data
/dev/mmcblk0p7  29397026 29409313    12288    6M Microsoft basic data
/dev/mmcblk0p8  29409314 29413409     4096    2M Microsoft basic data
/dev/mmcblk0p9  29413410 29417505     4096    2M Microsoft basic data
/dev/mmcblk0p10 29417506 29458465    40960   20M Microsoft basic data
/dev/mmcblk0p11 29458466 29589537   131072   64M Microsoft basic data
/dev/mmcblk0p12 29589538 29720609   131072   64M Microsoft basic data
/dev/mmcblk0p13 29720610 29728801     8192    4M Microsoft basic data
/dev/mmcblk0p14 29728802 29732897     4096    2M Microsoft basic data
/dev/mmcblk0p15 29732898 29745185    12288    6M Microsoft basic data
/dev/mmcblk0p16 29745186 29757473    12288    6M Microsoft basic data
/dev/mmcblk0p17 29757474 29761569     4096    2M Microsoft basic data
/dev/mmcblk0p18 29761570 30777310  1015741  496M Microsoft basic data
```

* it means, that the SSD is the device /dev/sda

* format SSD with ext4 filesystem

```
sudo mkfs.ext4 /dev/sda -L jetson
```

* next the SSD must be mounted automatically during start. For the next points the following source has been used: http://www.jetsonhacks.com/2014/10/04/automount-ssd-disk-ubuntu-14-04/

* search for the application "disks" and open it

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/13_jetson_setup.png)

* select the SSD drive and click on the "preferences" Symbol to "Edit Mount Options..."

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/14_jetson_setup.png)

* enable the "Automatic Mount Options"

* enable the option "Mount at startup"

* disable option "Show in user interface"

* on the first text-field add "comment=" directly before "x-gvfs-show"

* use `/media/ubuntu/jetson` as mount point

* select in the third field ("Identify As") the option "UUID=f30faf7b-f052-4c51-ac70-c01cc7b22f8d" (the exact number can be different on other boards and with other SSDs)

* click "Ok"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/15_jetson_setup.png)

* enter root password

* close "disks" application and restart jetson

* check if the SSD is mounted automatically directly after start on the directory `/media/ubuntu/jetson`
 
* create swap file and mount it

```
cd ~/postFlashTX1/
sudo ./createSwapfile.sh -d /media/ubuntu/jetson -s 16 -a
```

* change ownership of jetson SSD:

```
cd /media/ubuntu/jetson/
sudo chown -R ubuntu:ubuntu .
```

## Next Step

* [[Install Tensorflow|JetsonTensorflow]]

