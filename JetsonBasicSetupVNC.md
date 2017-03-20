# Jeston TX1 Basic Setup (VNC)

## Pre-requirement

* A freshly flashed Jetson TX1 with L4T 24.2.1 (from jetpack 3.0)

## Setup VNC Server on Jetson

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


## Setup VNC Client on Windows Host (TightVNC)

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


## Setup VNC Client on Windows Host (TigerVNC)

* Install TigerVNC (https://bintray.com/tigervnc/stable/tigervnc/1.7.1)

* Do not enable any Server configuration during installation (we don't want to use VNC server on Windows Host)

***ToDo: Image: 04_jetson_setup.png***

* Start "TigerVNC Viewer" and enter IP address from Jetson board

* Press "Connect"

***ToDo: Image: 05_jetson_setup.png***

* Enter password which was chosen during VNC server setup on Jetson

***ToDo: Image: 06_jetson_setup.png***

## Nest Step

* [[Setup git and git-lfs for Jetson||JetsonBasicSetupGit]]