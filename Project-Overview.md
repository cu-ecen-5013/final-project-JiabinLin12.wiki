# Overview
The goal of this project is to develop a working prototype for outdoor LED lighting using addressable LEDs attached to multiple synchronized devices, with remote control using WiFi. The motivation behind the project is to delve into several dependent topics (buildroot, socket communication, remote control, boot time optimization, etc), as well as to end with a functional product for actual use.
The high-level system design is as follows:

![](https://github.com/cu-ecen-5013/final-project-JiabinLin12/blob/master/wiki-resources/design/blockdiagram.png)

* Each Raspberry Pi will be connected to an addressable LED string. Using the open-source rpi_ws281x project, the service can control the LEDs over SPI (or GPIO).
* Each Raspberry Pi will run a service for remote control and synchronization, such that all devices configure the addressable LED patterns at the same time. 
* Each Raspberry Pi will use the Azure IoT framework, connecting the service to the Azure back-end, and honoring any commands received as a remote control interface.
# Target Build System
We plan to use buildroot for this project, with separate targets as required for the Raspberry Pi Zero W and Raspberry Pi 3B+. There appears to be sufficient existing documentation in this configuration to have low risk in generating a working image for the Raspberry Pi hardware.


# Hardware Platform
We will be using Raspberry Pi Zero W and Raspberry Pi 3B+. Raspberry Pi is a supported hardware platform for this course. Each variant may require some tweaks, but should be largely identical.

Reference documentation: \
https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki \
https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Wifi-Configuration 

We will acquire one Raspberry Pi 3B+ from the department, and use an additional two Raspberry Pi 3B+ and one Raspberry Pi Zero W that are personally-owned. Additionally, two personally-owned addressable LED strings will be used.


# Open Source Projects Used
[Azure IoT](https://github.com/cu-ecen-5013/yocto-stm32mp1/wiki/Azure-IoT-Setup) \
This library will be used to expose a remote control interface for high-level control of the device. \

[rip_ws281x](https://github.com/jgarff/rpi_ws281x) \
This library will be used for low-level control of the addressable LED strings from our software locally on the Raspberry Pi.

# Previously Discussed Content
We do not intend to use previous assignments as part of the project directly, but we will be using Buildroot for our Raspberry Pi which is part of previously discussed course content. We will also be using a sockets interface, a daemon, init scripts, and other concepts which have been part of the course content - but the prior assignments will not be reused directly.


# New Content
Topics Covered in Coursework	
1. Develop a working buildroot configuration with external tree
1. Create init script to spawn a daemon process
1. Create a socket server for hosting a service

Full Project Content
1. Use buildroot to generate a Raspberry Pi image
1. Develop/build/install software for interfacing with SPI or GPIO to control addressable LED strings
1. Configure WiFi in Buildroot image for headless operation
1. Develop/build/install socket server and client interfaces for synchronization of multiple devices
1. Optimize buildroot image for boot speed
1. Run AMS IoT Core in Buildroot image 
1. Enable remote control of clients using AMS IoT Core


# Shared Material
N/A

# Source Code Organization

Buildroot functionality will be hosted on [github](https://github.com/cu-ecen-5013/final-project-JiabinLin12), containing the external configuration for buildroot and a submodule for buildroot itself.

Application code will be hosted on [github](https://github.com/cu-ecen-5013/final-project-solnus), containing the service for controlling the addressable LEDs and other features.



# Group Overview

## Team project members:


[Steve Rizor](https://github.com/cu-ecen-5013/final-project-solnus) \
Responsible for buildroot image, base service and init script, synchronization mechanism, and boot time optimization 

[Jiabin Lin](https://github.com/cu-ecen-5013/final-project-JiabinLin12) \
Responsible for SPI interface to LED string, help with buildroot image, IoT backend, remote control interface


# Schedule
See the [Project Schedule Page](https://github.com/cu-ecen-5013/final-project-JiabinLin12/wiki/Final-Project-Assignment-Schedule-Page)