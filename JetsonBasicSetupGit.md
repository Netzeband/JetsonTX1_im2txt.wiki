# Jeston TX1 Basic Setup (Git-LFS)

## Pre-requirement

* A freshly flashed Jetson TX1 with L4T 24.2.1 (from jetpack 3.0)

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

## Nest Step

* [[Remove Libre-Office from Jetson|JetsonBasicSetupOffice]]