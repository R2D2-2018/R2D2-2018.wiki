Trello link: https://trello.com/c/vDK4pbjP/95-navigation

# Navigation
## Description
This module primarily asks for it's own posission and data about it's environment and determines whether it should be moving, reached its destination or is in an idle state.

This module requests a general map of the environment and it's own current position and that of its destination and a list of coordinates it should take in order to reach its destination. It then determines, based on the data, whether it's idle or should be moving towards the given destination and will generate the commands for the robot to move.

## Functionalities

## Required Hardware
The following link shows an image of the hardware set-up of the module with the MPU9250.

[Hardware Set-up](https://drive.google.com/file/d/1wQxpbYsVgPVTHbo6SCbI-sWJjII_ip0v/view?usp=sharing)

[Datasheet](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf)

# Class Diagram
![](https://i.gyazo.com/c4d7530a1a62c19131b2858e4cda4f90.png)

# Development Log

## Sprint 1/2/3
- Base repository has been created.

### Slice 1
[Vertical slice 1](https://trello.com/c/KNALZKBp/2-vs1-initial-slice)

The first two sprints are described as one, as they are done by the same group. The first slice is small due to technical problems with the workspace. 

The chosen sensor for the navigation is a MPU9250, which is represented as a class. Slice 1 is finished and the results are seen in the UML and the development branch of the module. The code currently consists of an abstract interface and returns a vector as dummy starting coordinate.

### Slice 2
[Vertical slice 2](https://trello.com/c/fcLwPy7y/13-vs2-abstract-sensor-path-class) 

In this slice we have connected the MPU9250 to the arduino, and can read and print the data. All of the sensor data can be requested individually in (X,Y,Z) format.

It is also possible to add and remove locations from a path using uart.

## Sprint 4

### Slice 3
[Link to slice](https://trello.com/c/S1rU2vir/20-vs3-mpu-calibration)

This slice was about reading and callibrating the data of (almost all) the sensors of the MPU9250. For the magnetometer and accelerometer functions have been added, so they can be callibrated to remove false readings from the sensors. For these sensors, the starting point/position can be saved and used for further navigation. 

There have been functions added that convert the data from each sensor to a value that can be understood/used. The accelerator data is converted to acceleration in m/s2, gyroscope data to rotation in degrees/s and magnetometer in degrees as opposed to the strongest magnetic field (usually North). The part for converting magnometer data has not been completed yet due to issues with getting math.h/cmath to work.

## Sprint 5

### Slice 4
[Link to slice](https://trello.com/c/xhFVjIc9/27-vs4-refactoring-and-calibrating)

The main thing done this sprint was trying to understand the code that was given to us by the other team. We also had to read up on the MPU-9250 sensor. We get how most of it works now. We will learn more about this sensor as we work with it.

We also created a Coordinate3D class, this is a simple class which contains the X, Y and Z values of a coordinate. This works easier than an array.

## Sprint 6

### Slice 5
[Link to slice](https://trello.com/c/NwSp2TAL/23-vs5-setting-up-the-mpu-data-reading-to-the-correct-registers)

This week we worked on calibrating data we receive from the MPU9250 and reading data from the AK8963 module onboard of the MPU9250. We didn't succeed in doing the latter. We can't seem to get it to work, a possible solution would be to use a different extern magnetometer module.

Halfway during the sprint, we heard we had to create a "Path" class. When we created the Vertical Slice, we were not aware we had to do this. We still put it the time to make it, since we think it's an essential part of this module.


## Pin setup:

As seen in the image under **Required Hardware**;

* Sda: GPIO 20 (sda)
* Scl: GPIO 21 (scl)
* Vcc: 3.3 V
* Gnd: Gnd

For the next slice, which has been created but not yet been reviewed or approved, the callibration will be completed and the first steps for the actual navigation will be made. Current version for the slice can be found [here](https://trello.com/c/NwSp2TAL/23-vs4-ca

# Research Summary

In our research we found that the best way for locating a robot on a map in a larger room, is using triangulation with leds. You should use triangulation combined with the time difference of arrival method to calculate the location of the robot. Because triangulation has a high accuracy of an accuracy below 15 centimeters, it would be sufficient enough to determine the destination. Odometry is also a viable choice but gets less accurate the longer you use it so this method is only advised in smaller areas.

The ANN method can be used to generate the angels the robot needs to drive. This method can’t be used if the area can change. If changes to the area can occoure ANFIS or MANFIS can be used. 

We can’t be sure about the reliability of the choice of ANN because the person who wrote it has been removed from the R2D2 project at the end of the research fase.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y
## Advice Software:
- Use triangulation.
- Use time difference on arrival for the triangulation.
- Use ANN.
## Advice Hardware:
- Use Led signals for the triangulation method. (If this is not possible because of light obstruction other kinds of signals can be used like wifi.)
