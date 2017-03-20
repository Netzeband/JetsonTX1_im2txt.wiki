# Install Jetpack 3.0

## Pre-requirements

* Working Ubuntu Linux 14.04 64 Bit installation ( http://releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso )
    * For example installed on a Virtual Box Machine

## Preparation

* Download Jetpack 3.0 from NVIDIA homepage ( https://developer.nvidia.com/embedded/jetpack )
    * A registration at NVIDIA is needed
* create jetpack directory in home directory:

`mkdir ~/jetpack`

* move downloaded file (JetPack-L4T-3.0-linux-x64.run) to jetpack directory

`mv ~/Downloads/JetPack-L4T-3.0-linux-x64.run ~/jetpack`

* make this file executable

`chmod +x ~/jetpack/JetPack-L4T-3.0-linux-x64.run`

## Installation

* goto directory

`cd ~/jetpack`

* start installer

`./JetPack-L4T-3.0-linux-x64.run`

* press "Next >"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/01_Install_Jetpack.png)

* press "Next >"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/02_install_jetpack.png)

* select Jetson TX1 Developer Kit (64-bit) and Ubuntu Host

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/03_install_jetpack.png)

* provide root password

* select a "full" installation and the option "Automatically resolve dependency conflicts" and press "Next"

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/04_install_jetpack.png)

* accept all licenses

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/05_install_jetpack.png)

* wait until download is complete

* click "Ok" on the note about the command line

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/06_install_jetpack.png)

* wait until installation is complete

* press "Next >" on the installation complete window

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/07_install_jetpack.png)

## Next Step

* [[Flash Jetson TX1|FlashJetson]]