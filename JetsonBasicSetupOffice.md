# Jeston TX1 Basic Setup (Office)

## Pre-requirement

* A freshly flashed Jetson TX1 with L4T 24.2.1 (from jetpack 3.0)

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

## Nest Step

* [[Setup a SSD drive as swap memory|JetsonBasicSetupSwap]]