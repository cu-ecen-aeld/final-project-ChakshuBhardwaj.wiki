# Overview
This page provides an overview of Chakshu Bhardwaj's contribution to the AESD Final Project.

# Video Outline
[Here](https://drive.google.com/file/d/1mTBDUdWgdez6VClXX4S6u-3HuIPUhxfO/view?usp=sharing) is the link to the video.

The video demonstrates:

* The bootup of the device.
* The media player app deployment.
* Connect USB and read data written on it via the app.
* Play audio and images on the display using the media player application.

# Challenges

* Building the initial B2qt image as the yocto build for that needed more RAM than my PC had so I updated it.
* Using Systemd to setup startup service which auto runs the app on boot up.
* Writing a script that automatically detects when a USB gets plugged in and copies the media to root directory.

# Lessons Learned

* Build the B2qt image with atleast 16GB of RAM.
* Using systemd service is better than making a script and running the application.
* B2qt has a special appcontroller which is used to launch apps on bootup which can be configured from the source.