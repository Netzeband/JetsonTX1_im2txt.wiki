# Jeston TX1 Basic Setup

## Pre-requirement

* A freshly flashed Jetson TX1 with L4T 24.2.1 (from jetpack 3.0)

## General Setup

* Setup resolution, mouse speed and keyboard layout, if needed

## Further Setup Steps

* [[Install Firefox on Jetson|JetsonBasicSetupFirefox]]
* [[Setup VNC for Jetson|JetsonBasicSetupVNC]]
* [[Setup git and git-lfs for Jetson||JetsonBasicSetupGit]]
* [[Remove Libre-Office from Jetson|JetsonBasicSetupOffice]]
* [[Setup a SSD drive as swap memory|JetsonBasicSetupSwap]]

## Next Step

* [[Install Tensorflow|JetsonTensorflow]]

* Install Firefox by doing:
    * open "ubuntu software"
    * search for "firefox"
    * press "install"
    * enter root password (default: `ubuntu` on a fresh jetson linux)

***ToDo: Image: 01a_jetson_setup.png***

## Setup VNC for remote desktop access

### Setup VNC Server on Jetson

* Original Source: http://ubuntuhandbook.org/index.php/2016/07/remote-access-ubuntu-16-04/

* Search for "desktop sharing" in Jetson Ubuntu

***ToDo: Image: 01_jetson_setup.png***

* Launch the utility and set the options
    * "Allow other users to view your desktop"
    * "Allow other users to control your desktop"
    * "Require the user to enter this password:" (set a password for access)

* Press "Close"

***ToDo: Image: 02_jetson_setup.png***

* There is an known bug which caused TigerVNC and TightVNC to not support the encryption of vino. That's why the encryption needs to be deactivated, if those clients are used (for example for Windows).

* open a terminal on jetson and install the dconf Editor:

```
sudo apt-get install dconf-editor
dconf-editor
```

* goto `org/gnome/desktop/remote-access` and disable the "require-encryption" option

***ToDo: Image: 03_jetson_setup.png***

* Close the dconf Editor afterwards

### Setup VNC Client on Windows Host (TigerVNC)

* Install TigerVNC (https://bintray.com/tigervnc/stable/tigervnc/1.7.1)

* Do not enable any Server configuration during installation (we don't want to use VNC server on Windows Host)

***ToDo: Image: 04_jetson_setup.png***

* Start "TigerVNC Viewer" and enter IP address from Jetson board

* Press "Connect"

***ToDo: Image: 05_jetson_setup.png***

* Enter password which was chosen during VNC server setup on Jetson

***ToDo: Image: 06_jetson_setup.png***

### Setup VNC Client on Windows Host (TightVNC)

* Install TightVNC (http://www.tightvnc.com/download.php)

* Select custom installation 

***ToDo: Image: 07_jetson_setup.png***

* Disable VNC Server components and press "Next"

***ToDo: Image: 08_jetson_setup.png***

* Click "Next" on the next screen

***ToDo: Image: 09_jetson_setup.png***

* Click "Install"

***ToDo: Image: 10_jetson_setup.png***

* When the installation is finished, open the TightVNC Viewer

* Enter the IP address of the jetson board and click on "Connect"

***ToDo: Image: 11_jetson_setup.png***

* Enter the password chosen at the VNC Server setup step

***ToDo: Image: 12_jetson_setup.png***

## Install git and git-lfs

* install git on Jetson

```
sudo apt-get install git
```

* install precompiled go language version 1.7.4

```
wget https://github.com/hypriot/golang-armbuilds/releases/download/v1.7.4/go1.7.4.linux-arm64.tar.gz --no-check-certificate
sudo tar -xvzf go1.7.4.linux-arm64.tar.gz -C /usr/local
echo "export PATH=/usr/local/go/bin:$PATH" >> ~/.bashrc
source ~/.bashrc
```

* setup go language

```
echo "export GOPATH=/home/ubuntu/gocode" >> ~/.bashrc
source ~/.bashrc
mkdir ~/gocode
```

* check go version

```
go version
```

* install git-lfs

```
go get github.com/github/git-lfs
sudo cp ~/gocode/bin/git-lfs /usr/local/bin
git lfs install
```

* you should see the text "Git LFS initialized."

## Uninstall Libre-office on Jetson

* clone post-flash repository 

```
git clone https://github.com/jetsonhacks/postFlashTX1.git ~/postFlashTX1
```

* uninstall libre-office

```
cd ~/postFlashTX1/
./uninstallLibreoffice.sh
```

## Setup SSD as Swap-Memory

* switch off Jetson

* plug SSD into SATA slot on Jetson Board

***ToDo: Image: 12_jetson_setup.jpg***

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

***ToDo: Image: 13_jetson_setup.png***

* select the SSD drive and click on the "preferences" Symbol to "Edit Mount Options..."

***ToDo: Image: 14_jetson_setup.png***

* enable the "Automatic Mount Options"

* enable the option "Mount at startup"

* disable option "Show in user interface"

* on the first text-field add "comment=" directly before "x-gvfs-show"

* use `/media/ubuntu/jetson` as mount point

* select in the third field ("Identify As") the option "UUID=f30faf7b-f052-4c51-ac70-c01cc7b22f8d" (the exact number can be different on other boards and with other SSDs)

* click "Ok"

***ToDo: Image: 15_jetson_setup.png***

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



