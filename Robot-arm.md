Trello link: https://trello.com/c/Y8u6YrSI/62-robot-arm 

# Table of Contents
* [Module](#module)
   * [Description](#description)
   * [Functionality](#functionality)
     * [Target functionality](#target-functionality)
     * [Current functionality](#current-functionality)
   * [Required Hardware](#required-hardware)
   * [Pin layout diagram](#pin-layout-diagram)
* [Software dependancies](#software-dependancies)
   * [install and user guide](#install-and-user-guide)
* [Class diagram](#class-diagram)
   * [Class description](#class-description)
   * [Tests](#tests)
      * [Video demonstration](#video-demonstration)
      * [Unit tests](#unit-tests)
   * [Development Log](#development-log)
      * [Sprint 7, team 2](#sprint-7-team-2)
      * [Sprint 6, team 6](#sprint-6-team-6)
      * [Sprint 5, team 6](#sprint-5-team-6)
      * [Sprint 4, Team 5](#sprint-4-team-5)
      * [Sprint 3, Team 5](#sprint-3-team-5)
      * [Sprint 1/2, Team 5](#sprint-12-team-5)
   * [Research Summary](#research-summary)

# Module
## Description
This module is a robot arm which is able to move in 3 dimensions.  
It should be able to move the arm to a certain 3D coordinate location with a 3D coordinate rotation at a custom speed. This settings are written in a G-Code. G-Code is the language for giving coordinates and a speed to a machine, so it able to move there.
It also needs an emergency stop for safety reasons.

## Functionality

### Target functionality
A robot arm module which is able to move in 3 dimensions.

Moving the arm to a certain 3D coordinate location (if the position is not out of bounds) with a 3D coordinate rotation at a custom speed. Also, the current 3D location of the arm can be received at runtime.

```move(pos: Coordinate3D)```
Move the arm to a new desired position.

```getSpeed(): int```
Get the current speed of the robot arm while moving.

```getPosition(): Coordinate3D```
Return the current position of the robotic arm (while moving) in the form of a Coordinate3D object.

```executeAction(action: Action)```
Execute a predefined action. Available actions: reset arm position.

```determineGCode(const Coordinate3D coordinates, int speed)```
Determine the GCode command to send based on the move action.

```isConnected(): bool```
Check if the arm is connected.

```isValidCoordinate(Coordinate3D: pos)```
Check if the arm is able to reach the desired position.

### Current functionality
The arm can be set on a 3 dimensional coordinate using the object Coordinate3D. The user can send there own defined GCode commands. The commands are send using the UART library. Also, The user can receive the current speed of the motors using the getSpeed() method available in the RobotArm class. We can receive the current position of the arm and display in to a 3 dimensional coordinate object. (class Coordinate3D).

```move(pos: Coordinate3D)```
Move the arm to a new desired position.

```getSpeed(): int```
Get the current speed of the robot arm while moving.

```executeAction(action: Action)```
Execute a predefined action. Available actions: reset arm position.

```determineGCode(const Coordinate3D coordinates, int speed)```
Determine the GCode command to send based on the move action.

```getPosition(): Coordinate3D```
Return the current position of the robotic arm (while moving) in the form of a Coordinate3D object.

```isConnected(): bool```
Check if the arm is connected.

```executeAction(stop)```
We are able to perform a emergency stop at any time.

```isValidCoordinate(Coordinate3D: pos)```                                                                                  
Check if the arm is able to reach the desired position.

## Required Hardware
The following hardware is required/used for this module:
- uArm Swift Pro
- Arduino due
- Some connector cables male to female
- 2 Buttons

## Pin layout diagram
![3d space](https://i.imgur.com/oAptmrg.png)
```
- Arduino TX1(18) -> uArm RX2(D17)
- Arduino RX1(19) -> uArm TX2(D16)
- Arduino GND -> uArm GND
- Arduino GND -> enable emergency button GND
- Arduino D50 -> enable emergency button Positive
- Arduino GND -> disable emergency button GND
- Arduino D12 -> disable emergency button Positive
```

## Software dependancies
The only library currently in use by this module is the HWLIB library.

### Install and user Guide
For general claw assembly I will reffer you to the quick start guide along with the data sheet over [here](https://cdn.sparkfun.com/assets/3/d/3/a/8/uArm-Swift-Pro-Quick-Start-Guide.pdf).

Once assembled and the pins are connected as stated previously and the code has been pulled, make sure the following code is in the main.cpp main() function:

```cpp
    target::pin_in emergencyButton = target::pin_in(target::pins::d50);
    target::pin_in cancelEmergencyButton = target::pin_in(target::pins::d12);

    UARTLib::HardwareUART conn(115200, UARTLib::UARTController::ONE);
    RobotArm::RobotArm uarmSwiftPro(conn, emergencyButton, cancelEmergencyButton);

    ///< Check if the arm is connected.
    if (!uarmSwiftPro.isConnected()) {
        hwlib::cout << "Please connect the uArm Swift Pro" << hwlib::endl;

        ///< Wait until the arm is connected using a UART connection.
        while (!uarmSwiftPro.isConnected())
            hwlib::wait_ms(200);
    }

    hwlib::cout << "uArm Swift Pro is connected!" << hwlib::endl;

    ///< Little delay to let the uArm Swift Pro boot properly.
    hwlib::wait_ms(2000);

    ///< Do some moving.
    uarmSwiftPro.move(RobotArm::Coordinate3D(200, 130, 125), 5000);
    uarmSwiftPro.move(RobotArm::Coordinate3D(20, 290, 150), 5000);
    uarmSwiftPro.move(RobotArm::Coordinate3D(200, 130, 50), 5000);
    uarmSwiftPro.move(RobotArm::Coordinate3D(200, -290, 50), 5000);

    while (true) {
        uarmSwiftPro.loop();
    }
```
This should move the arm up and down.
```RobotArm::Coordinate3D(x, y, z), rate)```
This command should move the arm in the following 3d space:

![3d space](https://i.imgur.com/iIBc2fw.jpg)

A demo video of how this could look like with slight tweaks to the coordinates can be found in the [Tests](#tests) section.

## Class diagram
![Class diagram](https://i.imgur.com/gr597es.png)

### Class description
 Element       | Description   |
| :-----------: |---------------|
| Robot Arm | This is the highest-level class in our module. This class contains an instance of the Type Manipulation and Queue classes. It uses an instances of the UART class for communication with the uArm. |
| Type Manipulation | This class is used for converting types. This class has more versatility than normal static casting. |
| Actions | High level class contains interface for resetting and calibrating the Arm. |
| Coordinate3D | Abstraction for selecting a location in 3D space. Instances are used for directing the Arm to that specific location. |
| Queue | Class implements a queue system. This is a replacement for the normal C++ queue, which uses the heap. |

## Tests
Proof that the arm functions and can move to arbitrary locations.

### Video demonstration
Here is a video demonstrating the uArm functionality:

[![uArm demonstration](https://img.youtube.com/vi/qajW7Y1WAdE/0.jpg)](https://www.youtube.com/watch?v=qajW7Y1WAdE "uArm demonstration")

### Unit tests                                                                                                              
There are several unit tests availible to demonstrate correct code.
All tests have been written using the Catch2 framework and demonstrate expected behavior of the code.
The result from these tests is availible on Travis. _(Click the tag for the full Travis logs)_

[![Build Status](https://travis-ci.org/R2D2-2018/ROBOT_ARM.svg?branch=master)](https://travis-ci.org/R2D2-2018/ROBOT_ARM)

# Development Log
## Sprint 7, team 2
In this last sprint, most of the time has been spend getting the module ready to be delivered. This has succeeded in some ways. The wiki has been revamped to comply with the new template. This means that a video has been added demonstrating a functional arm.

For the last PR there were some changes requested. Upon trying to fix these changes, it was discovered that Travis hadn't been functioning for some time. This led to the discovery that there were quite a few issues, one of which were segfault'ing tests. These issues would require to big of a rewrite of some parts that they couldn't be delivered in time. Some of the fixes are available on the hotfixes branch. These fixes can be build upon in a later vertical slice.

## Sprint 6, team 6
In this sprint Sam made the emergencyStop function. With this function the user can stop the arm with the movement and disable the emergency when the emergency is over. The input validation function is added. This function checks if the XYZ coordinates are within the boundaries. Wiebe implemented the updated UART lib.
Also, we made the arm movement concurrent. In the previous implementation, the arm was moved to the target coordinate immediately. However, we could not immediately stop the arm in case of an emergency. As it turned out the arm do not respond to serial commands while moving.
We've fixed this issue by incrementing the position for each axis by one step every move command. In this way, we are still be able to communicate with the arm, as there are really small delays (< 3 ms) between the move commands. Unfortunately, there were two drawbacks:

1. Arm will not always reach the target position.
2. Arm movement will be a little bit slower. However the arm stopped and started very rapidly, it's less a smooth movement (thus decreasing the velocity).

![Range UArm](https://i.imgur.com/7DsBem6.png)
As seen in the image above the arm has a certain range. This is not unfortunately a simple rectangle. To calculate the max range we missed the needed information. Therefore we restricted the range to a rectangle written the range of the arm. With this rectangle it is now possible to check the user input.

## Sprint 5, team 6
In the fifth sprint, Wiebe worked on clean up the existing uArm codebase and better integration with the UART library ([commit](https://github.com/R2D2-2018/ROBOT_ARM/commit/0438f38e8d607d27ab2c689ca8cde5222757648d)).
Also, we are able to receive the position of the arm expressed in coordinates. To be able to do this, we did parse the GCode responses send from the uArm ([commit](https://github.com/R2D2-2018/ROBOT_ARM/commit/86ac142aa84625d21a05c9683ff0b04f0a08b8b9)).

For example, the Gcode response ```$n ok X100 Y100 Z100\n``` is split into the integers ```x = 100``` ```y = 100``` ```z = 100``` and put into a ```Coordinate3D``` abstract data type (ADT). This involves casting a string type into an integer, [commit](https://github.com/R2D2-2018/ROBOT_ARM/commit/86ac142aa84625d21a05c9683ff0b04f0a08b8b9).

## Sprint 4, team 5
This sprint we worked on creating a char array containing variables for sending to the robot arm. We are now able to send coordinates to the move function and let the move function make the correct g-code. Also is it possible to send actions to the robot arm, like resetting the position.

The following user stories were planned for this sprint:
- Determine G-Codes for desired actions
- Sending variable coordinates to the uArm
- Sending variable actions to the uArm

Finally, a lot of refactoring was done of the existing codebase.

## Sprint 3, team 5
We created additional interface functions for determining the right G-Code for a desired action. The desired action will be saved to a variable. The same goes for a location instead of an action. We also managed to send G-Codes to the uArm over the UART protocol. Sending variable locations to the uArm are planned for the next sprint.

The following user stories were planned for this sprint:
- An interface function for resetting the arm.
- We will be able to accept a 3D coordinate or action, this will be stored.
- Create an interface function for determining the right G-Code for the desired movement or action.
- Sending data to the uArm using the UART protocol.

We succesfully implemented all 4 of these features.

## Sprint 1 + 2, team 5
We made a setup for the code. Created a RobotArm class, a Settings class and a Functions class. We wrote some code for the user stories and to ensure that HWLIB is working in the Development Environment. Aside from that, we also made a class diagram of the current code.

The following user stories were planned for this sprint:
- Configuring the motor speed.
- Pass coordinates.
- Print coordinates.

We succesfully implemented all 3 of these features.

# Research Summary
Referenced chapters can be found in [this research paper.](https://docs.google.com/document/d/1ZKF4Kn5ZfBHX8RTjJ0aVrzu7YdWBvIErPlKSKWbITl4/edit#)

For this module we recommend the usage of the uArm Swift Pro, the smaller size of the arm gives it the freedom to be used in a more diverse use case. The arm is currently available in our company. Our CTO should know the location. The uArm Swift Pro can be controlled with G-Codes. The research includes a table in Appendix B, with an overview of the G-Codes usage. As the table shows the arm can be given an xyz position in millimeters and will move to that given position, but can also be controlled by setting the angle of the joints. When the latter option is chosen the angle of the joints can be determined using inverse kinematics. For the inverse kinematics we recommend the FABRIK option (chapter 4.1 and 4.2 of the research plan). Using inverse kinematics can be more difficult to implement than just giving the xyz position, but it creates more room for abstraction and thus is easier to implement in a way that supports multiple kinds of robot arms including a self made version.


In the research paper multiple methods of obstruction detection are discussed in chapter 4.8. The sensitive skin method with capacitive sensors is recommended due to its robustness. The use of capacitive sensors reduces the complexity of this system, making it more reliable.

Another important thing about the uArm is that the servos are able to give feedback about their current position. And the recommended method for detecting immovable objects uses this feedback from the servos. More on this can be found in chapter 4.8.2.