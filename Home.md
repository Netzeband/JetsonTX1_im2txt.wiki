# How to setup im2txt for Jetson TX1

## Introduction

This is a collection of scripts and tutorials that are useful to to setup the [[Jetson TX1|http://www.nvidia.com/object/embedded-systems-dev-kits-modules.html]] development board from NVIDIA the first time. Furthermore it explains how to install important frameworks like [[Tensorflow|https://www.tensorflow.org/]] and [[OpenCV3|http://opencv.org/]], so the google [[im2txt|https://github.com/tensorflow/models/tree/master/im2txt]] ("show and tell") neural network ([[article|http://arxiv.org/abs/1609.06647]]) can operate on Jetson.

## Index

* Install Jetpack on the Host PC
* Flash the Jetson TX1
* Basic Jetson setup
    * Install Firefox on Jetson
    * Setup VNC for Jetson
    * Setup git and git-lfs for Jetson
    * Remove Libre-Office from Jetson
    * Setup a SSD drive as swap memory
* Install Tensorflow on Jetson
* Install OpenCV3 on Jetson
* Install im2txt on Jetson

## Licenses

Since this is a collection of different tutorials and scripts from different sources, almost every single directory or file has it's own license. The following sources and licences are used:
(`<reprository-root>` is the root directory of this repository)

* `<reprository-root>/post-flash-scripts/*`: [[Source|https://github.com/jetsonhacks/postFlashTX1]], [[License: MIT|https://github.com/jetsonhacks/postFlashTX1/blob/master/LICENSE]]
* `<reprository-root>/opencv3/*`: [[Source|https://github.com/jetsonhacks/postFlashTX1]], [[License: MIT|https://github.com/jetsonhacks/postFlashTX1/blob/master/LICENSE]]

