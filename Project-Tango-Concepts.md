## Overview
Brings new kind of spatial perception to the Android device by adding:
* advanced computer vision
* image processing
* specialized sensors.

Project Tango devices are designed to track the full 3D motion of the device in soft realtime while simultaneously learning areas it travels through.

## Concepts

### Motion Tracking
A Project Tango device can track its own movement and orientation through 3D space. Complete 6 degrees of freedom using **visual-inertial odometry**.

Visual-inertial odometry:
* Visual odometry uses camera images to determine a change in position by looking at the relative position of different features in those images.
* Visual-inertial odometry supplements visual odometry with intertial motion sensors capable of tracking a device's rotation and acceleration.
    
Limitations:
* Accumulations of small errors can cause measurements to "drift".
* Motion tracking does not understand the actual area around it.

Both of these limitations are addressed by the next core technology, area learning.

### Area Learning

### Depth Perception

## References
[https://developers.google.com/project-tango/developer-overview](https://developers.google.com/project-tango/developer-overview)