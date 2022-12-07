# Overview

This page provides an overview of Pranav Bharadwaj's contribution to the ECEN 5713 AESD Final Project Crash Detection and Notification system.

# Video Outline
Find video [Here](https://youtu.be/mTGUq02k_nE)

## The video demonstrates:
* Operation of crash detection system, from initiating crash event to notification received on known mailbox.
* Obtaining acceleration data over I2C bus.
* Operation of ThingSpeak cloud server, from incoming data interpretation to notification system.

## Challenges
My most difficult challenges when implementing this project were:
* Reliably determine crash from acceleration data, as raw input data was highly variant. Scaling and normalizing was necessary
* Establish connection to ThingSpeak cloud server using C, as obtaining known reliable libraries for performing RESTful API writes were difficult. 

## Lessons Learned
The most important topics I learned from this project were:
* Setting up development environment for Beaglebone Black, which involved setting up cross-compiler and SSH access to root filesystem on the board. This was invaluable, as professional development usually follows the same path. 
* Scrum practices and management and issue tracking, as this was a true multi-individual contribution project, requiring co-ordination and synchronization among the 3 members.
* Debugging I2C peripherals using Linux i2c tools, which was invaluable in bringing up the accelerometer. It also introduced me to various other peripheral debugging tools and techniques, similar to i2c-tools.




