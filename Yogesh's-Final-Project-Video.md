# Overview

This page provides an overview of Yogesh's contribution to AESD final project

# Video Outline

The Video Demonstrates:

[Video Link](https://drive.google.com/file/d/1T5mUo8GQ3G2w0sQvVC03OxtFtn7Hwtwq/view?usp=sharing)

* setup of subsystem 1 (server) - RFID module
* setup of subsystem 2 (Client) - LCD
* connect server to client using socket
* RFID card identification and UID. 
* LCD showing "card valid"


# Challenges

* getting the working wiringPi library installed in the host as well as in the buildroot system (as it is deprecated).
* getting the pn532 working using he pn532 library.
* overcoming the git and buildroot errors
* figuring out the circuits and connections for the devices used

# Lessons Learned

* To get the wiringPi library working on buildroot using the files present in the [this link](https://github.com/ciclonite/wiringPi)
* understanding the pn532 RFID module and programming it using pn532 library.
* increased understanding of the buildroot subsystem and the locations of files present and needed while build.