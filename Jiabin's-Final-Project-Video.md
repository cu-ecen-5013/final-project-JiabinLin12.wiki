# Overview

This page provide's an overview of <studentname's> contribution to the AESD Final Project <Projectname>

# Video Outline
See <[Link To Video](https://youtu.be/QyzAN4lS4Hg)>

The video demonstrates:
* Azure IoT communication on Buildroot
* Custom web app 
* Sending command from web app to Azure cloud
* Receiving command in target
* LED effects 

## Challenges
My most difficult challenge when implementing this project were:
* **Building Azure library to our code in both target and host.** I am having some trouble finding good instruction about this aspect. 
* **Debugging in the target system.** The LED light strip library we used are required to run in RPI, otherwise the init step will fail. I solved this by downloading ubuntu 18.04 in RPI, and debug everything in RPI.

## Lessons Learned
The most important topics I learned from this project were:
* **Azure IoT.** This project definitely help me get familiar with IoT and the potential things I can do with Azure IoT. 
* **Python Kivy GUI.** Although we are not using this as our final project, I still get a lot of experience trying to implement this. I also gained some knowledge on deploying an application in IOS. 
* **Web app.** I did not have too much experience working with website, and had a lot of trouble when trying to implement the web app. I can not say I fully understand how this work, but I definitely know a lot more than before. 
* **Cross Compile.** I did not fully understand how cross compile work when I was doing the assignment. However, doing this project and with Steve's help, I understand this area a lot better now.


