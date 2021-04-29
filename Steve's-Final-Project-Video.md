# Overview

This page provide's an overview of Steve's contribution to the AESD Final Project.

# Video Outline
See <[Project Source Overview](https://drive.google.com/file/d/1CPgtpMNLcJyZ4L26uJrU8Rv_R9yLN612/view?usp=sharing)> and <[Hardware Demo](https://drive.google.com/file/d/1NlBqz0URqzvJRc_eEIZGh14q4K_6JqNY/view?usp=sharing)>

The video demonstrates:
* The project's buildroot setup
* Buildroot configurations for Raspberry Pi 3 and Raspberry Pi Zero W
* Wifi and network configuration in buildroot
* Service application build environment, including Azure and rpi_ws281x libraries
* Service application code
* Demo of LED control using the GUI

## Challenges
My most difficult challenge when implementing this project were:
* Configuring buildroot to properly cross-compile the rpi_ws281x library using SCONS 
* Configuring buildroot to properly link against the Azure SDK libraries, and also supporting building outside buildroot 

## Lessons Learned
The most important topics I learned from this project were:
* Furthering my buildroot understanding past what was done in prior assignments
* Learning about Azure IoT framework
* Learning about Node.js as a self-contained web application framework

