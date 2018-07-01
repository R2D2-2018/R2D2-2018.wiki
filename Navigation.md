Trello link: https://trello.com/c/vDK4pbjP/95-navigation

## Description

This module requests a general map of the environment and its own current position and that of its destination and a list of coordinates it should take in order to reach its destination. It then determines, based on the data, whether it's idle or should be moving towards the given destination and will generate the commands for the robot to move.

In order to generate the proper commands, it makes use of a navigation sensor, the MPU-9250, which incorporates a gyroscope, an accelerometer and a magnetometer in order to determine velocity, direction and tilt of the vehicle or robot.

## Functionality

### Target functionality

Note: this is the functionality as described in the latest Vertical Slice. The current functionality, however, is more expansive than this list. As such, it is unsure what extra functionality needs to be described here as the target functionality.

`arrayToCoordinate3D(coordinates: int[3])`<br>
Converting an array to a coordinate3D.

`IOInterface(&listener : IOInterfaceListener)`<br>
The interface for the IO listener.

`MPU9250Interface(&scl : hwlib::pin_oc, &sda : hwlib::pin_oc, MPUAddr : const int8_t)`<br>
The interface for the mpu9250

`getAccel()`<br>
Gives back the acceleration from the MPU9250.

`getGyro()`<br>
Gives back the gyro values.

`getMagn()`<br>
Gives back the magnometer values.

`printValuesX_Y_Z(temp[3] : int16_t)`<br>
Prints the values of the given int16_t array in the format "X:% Y:% Z:%"

`printValuesX_Y_Z(temp[3] : int32_t)`<br>
Prints the values of the given int32_t array in the format "X:% Y:% Z:%"

`callibrate()`<br>
Read data from start-up position and callibrate values. These values are saved and printed.

`calculateNextPoint(path : pathId)`<br>
Checks what direction the next point is if the map is a Manhattan Grid according to changes in x and y value.

`sendCommand(command : commandId)`<br>
Prints result of calculateNextPoint.

`checkMovement(start : nodeId, destination : nodeId)`<br>
Checks whether the robot moves in a lineair direction and prints if forward or backwards movement is made.

### Current functionality

`IOInterface(&listener : IOInterfaceListener)`<br>
The interface for the IO listener.

`MPU9250Interface(&scl : hwlib::pin_oc, &sda : hwlib::pin_oc, MPUAddr : const int8_t)`<br>
The interface for the mpu9250

`Coordinate3D getAccelerationCalibrateValues()`<br>
Returns the acceleration calibration values from the MPU9250.

`Coordinate3D getGyroscopeCalibrateValues()`<br>
Returns the gyro calibration values from the MPU9250.

`Coordinate3D getMagnetometerCalibrateValues()`<br>
Returns the magnometer calibration values from the MPU9250.

`Coordinate3D getAccelerationValues()`<br>
Returns the acceleration from the MPU9250.

`Coordinate3D getGyroscopeValues()`<br>
Returns the gyro values.

`Coordinate3D getMagnetometerValues()`<br>
Returns the magnometer values.

`void saveAccelerationValues()`<br>
Saves acceleration values to internal variable

`void saveGyroscopeValues()`<br>
Saves gyroscope values to internal variable

`void printValuesX_Y_Z(Coordinate3D values)`<br>
Prints the values of the Coordinate3D object

`void calibrate()`<br>
Read data from start-up position of the MPU-9250 and calibrate values. These values are saved and printed.

`void printAccelerationGravity()`<br>
Prints values of the accelerationValues Coordinate3D object in gravity(meter/second/100) the format "X:% Y:% Z:%

`void printGyroscopeDegreeSec()`<br>
Prints values of the gyroscopeValues Coordinate3D object in Degrees/sec the format "X:% Y:% Z:%

`void addPathLocation(Vector2f location)`<br>
Adds a Vector2f to the tail of the current path

`Vector2f getNextLocation()`<br>
Returns the Vector2f at the front of the current path.

`int getPathLength()`<br>
Returns the length of the path container

## Required Hardware

For this module, the MPU9250 is used and interfaced. The MPU9250 is a so-called "System in Package", combining two chips: 
* the MPU-6500, which contains a 3-axis gyroscope, a 3-axis accelerometer, and an onboard Digital Motion Processor™
* the AK8963, a 3-axis digital compass. 

For precision tracking of both fast and slow motions, the parts feature a user-programmable gyro full-scale range of ±250, ±500, ±1000, and ±2000°/sec (dps), a user-programmable accelerometer full-scale range of ±2 g, ±4 g, ±8 g, and ±16 g, and compass with a full scale range of ±1200 µT.

[Source](https://www.invensense.com/products/motion-tracking/9-axis/mpu-9250/)

The MPU9250 consumes very little power, is highly accurate and is relatively cheap. Combine that with the raw functionality of the chip, as mentioned above, and it is clear that this chip is an all-round powerhouse.

The data sheet for this piece of hardware can be found [here.](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf).

Besides the MPU9250, only an Arduino Due is necessary.

### Pin Layout Diagram

[[img/navigation_breakout_bb.png]]

As seen in the image;

* SDA: GPIO 20 (sda)
* SCL: GPIO 21 (scl)
* Vcc: 3.3 V
* Gnd: Gnd

## Software dependencies

This module solely requires the Arduino Build Environment as provided by the R2D2 organisation. No extra software is required to build and run this software.

### Install and user Guide

N/a

## Class Diagram

Note: Some of the classes in this diagram aren't fully functional yet.

[[img/Navigation_Class_Diagram.png]]

| Element       | Description   |
| :-----------: |---------------|
|IOInterfaceListener| Abstract interface class for an Interface Listener object|
|IOInterface| Unimplemented|
|Command| Unimplemented|
|NavigationEngine| Unimplemented. This class should act as an engine for the Navigation, cycling through the NavigationPath in order to arrive at a given destination|
|Vector2f| Abstract datatype for a 2d float coordinate|
|PositionModule| Unimplemented|
|NavigationPath| A container class that consists of a vector2f array, signifying the coordinates of the path to be navigated |
|Coordinate3D| Abstract datatype consisting of 3 int16_t variables ( x, y, and z ) used to store positions represented in a 3D space |
|MPU9250Interface| Interface for the MPU-9250, consisting of all methods necessary to read values from the gyroscope and accelerometer. |

## Tests

Before progressing with reading, it should be noted that the Magnetometer is not functional. As such, none of the values actually represented by the sensor can be properly calibrated for drift. As a result, these tests are only indications of how the sensor should work.

### Magnetometer tests

The last developing team for this module could not get the magnetometer to work, so there are no tests documenting its functionality.

### Gyroscope tests

Gyroscopes, or gyros, are devices that measure or maintain rotational motion. [...] gyros are small, inexpensive sensors that measure angular velocity. The units of angular velocity are measured in degrees per second (°/s) or revolutions per second (RPS). Angular velocity is simply a measurement of speed of rotation.

[Source](https://learn.sparkfun.com/tutorials/gyroscope/all)

#### Rotation in degrees/second

A basic gyroscope measures rotation in degrees/second. This functionality is supported by this module, as can be seen [in this video.](https://youtu.be/WlcUlHvNQD4) 

It is clearly visible that rotating the module in a certain direction immediately increases the values measured either positively or negatively. Bringing the module to a stop after rotating, puts these values back to rest at 0 degrees/second.

### Accelerometer tests

Accelerometers are electromechanical devices that sense either static or dynamic forces of acceleration. Static forces include gravity, while dynamic forces can include vibrations and movement.

[Source](https://learn.sparkfun.com/tutorials/accelerometer-basics)

#### Static force of acceleration

For the static force of acceleration, we will demonstrate measuring gravity with the Accelerometer in a still position, using the `MPU9250Interface::printAccelerationGravity();` function call
[The results of this test can be seen here.](https://youtu.be/VikZ36bt3QY)

With the module at rest in a position as level as I could possibly get it, it is clearly visible that a static force is measured at approximately -100m/s/100, or 1m/s on the Z-axis. When the module gets rotated, we can note that the static force exerted upon the module gets shifted to the other axes as well. 

We would expect the initial value read to be around (-)9.8m/s, approximately the gravity on earth, but it is instead at about -1m/s. This might be a slight error in calculation with a slight accuracy error, though. Further development would be required to minimize errors and convert values correctly.

#### Dynamic force of acceleration

Functionality for dynamic force of acceleration has not been implemented yet.

### Unit tests

Several unit tests are run for this module, mostly concerning the Coordinate3D class. These include tests for conversions between coordinates and seperate integer values, operators and getters and setters. Examples containing, but not limited to:

```
TEST_CASE("Coordinates 3D *= operator with integer", "[Coordinate3D]") {
    Coordinate3D coordinates(100, 100, 100);
    int x = 10;

    coordinates *= x;

    REQUIRE(coordinates.getX() == 1000);
    REQUIRE(coordinates.getY() == 1000);
    REQUIRE(coordinates.getZ() == 1000);
}
```
where:
```
Coordinate3D &Coordinate3D::operator*=(const int multiplier) {
    x *= multiplier;
    y *= multiplier;
    z *= multiplier;
    return *this;
}
```
All of these tests pass the Travis CI test, as can be seen in the logs when the following tag is clicked:

[![Build Status](https://travis-ci.org/R2D2-2018/NAVIGATION.svg?branch=master)](https://travis-ci.org/R2D2-2018/NAVIGATION)

More tests, including tests for the NavigationPath class, can be found in the `test_main.cpp` on the repository.

## Development Log

## Sprint 7, team 3 
This sprint has been held in order to finalise the modules.

To finalise this module, some documentation edits were required.
In code:
- Doxygen edits (formatting)
- Removing unnecessary and unused code
- Updating enum to an enum class, added identifiers where necessary

On wiki:
- Updated description
- Formatting
- Added functions to functionality list
- Updated Class Diagram and its description
- Added and conducted tests as documented on wiki
- Reordering of certain segments

## Sprint 6

### Slice 5
[Link to slice](https://trello.com/c/NwSp2TAL/23-vs5-setting-up-the-mpu-data-reading-to-the-correct-registers)

This week we worked on calibrating data we receive from the MPU9250 and reading data from the AK8963 module onboard of the MPU9250. We didn't succeed in doing the latter. We can't seem to get it to work, a possible solution would be to use a different extern magnetometer module.

Halfway during the sprint, we heard we had to create a "Path" class. When we created the Vertical Slice, we were not aware we had to do this. We still put it the time to make it, since we think it's an essential part of this module.

For the next slice, which has been created but not yet been reviewed or approved, the callibration will be completed and the first steps for the actual navigation will be made. Current version for the slice can be found [here](https://trello.com/c/NwSp2TAL/23-vs4-ca

## Sprint 5

### Slice 4
[Link to slice](https://trello.com/c/xhFVjIc9/27-vs4-refactoring-and-calibrating)

The main thing done this sprint was trying to understand the code that was given to us by the other team. We also had to read up on the MPU-9250 sensor. We get how most of it works now. We will learn more about this sensor as we work with it.

We also created a Coordinate3D class, this is a simple class which contains the X, Y and Z values of a coordinate. This works easier than an array.

## Sprint 4

### Slice 3
[Link to slice](https://trello.com/c/S1rU2vir/20-vs3-mpu-calibration)

This slice was about reading and callibrating the data of (almost all) the sensors of the MPU9250. For the magnetometer and accelerometer functions have been added, so they can be callibrated to remove false readings from the sensors. For these sensors, the starting point/position can be saved and used for further navigation. 

There have been functions added that convert the data from each sensor to a value that can be understood/used. The accelerator data is converted to acceleration in m/s2, gyroscope data to rotation in degrees/s and magnetometer in degrees as opposed to the strongest magnetic field (usually North). The part for converting magnometer data has not been completed yet due to issues with getting math.h/cmath to work.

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
