# Overview
The goal of the project is to send a Radio Frequency Identification (RFID) reader data from the server to the client. The RFID reader sends the unique electronic information of a tag, when tag is tapped on the reader, to the server. The server then sends the information (data) further to the client using the socket. The client matches the information with the saved information and if the match is found, it provides access by displaying "card valid" on the LCD connected to it through GPIO. The server and client communication is done using socket programming and both are connected through ethernet cables via router. The communication between RFID reader and the server is achieved using I2C communication protocol. GPIO pins are used to connect LCD to the client. Following is the block schematic diagram of the system:

![](https://github.com/cu-ecen-aeld/final-project-yogesh-1303-buildroot/blob/main/AESD_project_bd_2.PNG)



Below is the diagram showing RFID mechanism:



![](https://github.com/cu-ecen-aeld/final-project-yogesh-1303-buildroot/blob/main/Functioning-Principle-of-RFID-Device.png)

The tag sends the unique data in the form of EM waves which are read by the reader.



# Target Build System
I am using Buildroot for both server and the client as the target build system.

# Hardware Platform
I am using two Raspberry pi's, one for server and other for client.

# Open Source Project Used
I am using the Buildroot github repository as a submodule.

# Previously Discussed Content
I am using socket programming for data transfer between server and the client. Also, I am using buildroot target system. Both of these topics are covered in the course. I am also planning to use the sockettest.sh script provided in assignment 5 to test my socket implementation.


# New Content
I will be using I2C for the communication between RFID reader and server so will have to enable I2C in the buildroot.

# Shared Material
I have used [Raspberry pi I2C hardware hints](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c) for enabling I2C on buildroot.

Pn532 Library: https://github.com/soonuse/pn532-lib

WiringPi: https://github.com/WiringPi/WiringPi

I have also used [Rpi Hardware Support Page](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support) for buildroot setup

# Source Code Organization
Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-yogesh-1303-buildroot.git

Application Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-yogesh-1303-app.git

# Group Overview
N/A

# Schedule Page
[Link to Schedule Page](https://github.com/cu-ecen-aeld/final-project-yogesh-1303-app/wiki/Final-Project-Schedule-Page)

# Future Work
N/A

# Student Video Demo

[Link to the Demo Outline Page](https://github.com/cu-ecen-aeld/final-project-yogesh-1303-app/wiki/Yogesh's-Final-Project-Video)
