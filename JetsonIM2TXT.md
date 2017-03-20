# Run the im2txt application on Jetson TX1

## Preparation

* if not happened before, clone this repository to the SSD

```
cd /media/ubuntu/jetson/
git clone https://github.com/Netzeband/JetsonTX1_im2txt.git im2txt
```

* install dependencies

```
sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev  
sudo apt-get install tcl8.6-dev tk8.6-dev python-tk
sudo pip install pillow
```

## Run application

* Restart the Jetson TX1 development board. This is necessary to free up the RAM memory, since this application needs almost the full 4GB of RAM. Otherwise the application runs out of memory and crashes.

* Start the application

```
cd /media/ubuntu/jetson/im2txt
./run-im2txt.sh
```

* Press "Pause" to toggle pause mode of the camera image
* Press "Caption" to take an image from the camera and find a caption
* Press "File..." to load a image from a file

![Image](https://raw.githubusercontent.com/wiki/Netzeband/JetsonTX1_im2txt/Images/01_jetson_im2txt.png)

* Use the following shortcuts:
    * _c_ Take an image from the camera and generate caption. 
    * _p_ Toggle pause mode for the camera image.

