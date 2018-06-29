
Trello link: https://trello.com/c/Q4Z5RcuN/60-moving-platform

## Description
This module is the controller for a moving platform. A platform can hold other modules and move them around together. The module will store the speed, direction, wheelSize and smoothing factor. It will have an interface to rotate the platform, move a certain distance and an emergencyStop. The module is not responsible for calling the motors directly, but it will use the MotorController module. 

## Functionality
This module was completely delivered. All core commands are implemented successfully and the moving platform is functional.

* Move in a direction (forward or backward) for a distance in cm.
* Adjust smoothing factor
* Adjust speed
* Rotate the platform for a certain degrees.

`emergencyStop(): void`<br>
Call the motorcontroller submodule to stop everything it is doing to stop the platform as quick as possible.

`getSmoothing(): int`<br>
Get the smoothing rate.

`getSpeed(): int`<br>
Get the current speed of the platform.

`getWheelSize(): int`<br>
Get the wheel size in millimeter.

`move(distance: int, direction: enum): void`<br>
Call the submodule motorcontroller interface to move the motors in  _direction_  for  _distance_  amount of cm.

`rotate(angle: int): void`<br>
Call the submodule motorcontroller interface to turn the platform a certain angle. The range is between -360 and 360.

`setSmoothing(newSmoothing: int): void`<br>
Set the smoothing rate.

`setSpeed(newSpeed: int): void`<br>
This function sets the speed of the platform. The range is between 0 and 255.

`setWheelsize(newWheelsize: int): void`<br>
Set the wheel size in millimeter.

## Required Hardware

* Mounting platform
* LiPo batterij 11,1V 3300 mAh met Dean connector
* Wheel kit 125 mm with DC motor and mounting bracket. Set of 2
* swivel skate wheels. Set of 2
* Powerbank for the extern modules
* Arduino due for the motor controller
* Various jumper cable to connect everything  
* Qik 2S12V10 motor controller (This is an other option besides the motor controller submodule.)

#### Qik 2S12V10 motor controller
As addition to the Motor Controller submodule, you can use the Qik 2S12V10 motor controller.  
This is a dual H-bridge motor controller chip that is simple to use yet very powerful. A basic interface class has been made that can communicate with the chip and control the two attached motors.  

To setup the Qik 2S12V10, you can hook up any DC power source to the + and - pins. Then you hook up the two pins of each motor to M0 and M1 pins. (You might need to flip two wires if a motor turns in the opposite direction you want)  
The communication of the chip goes via a serial connection, for which you have to use the tx and rx pins on your chip and your arduino. Make sure the tx goes into the rx and vice versa.  
To initialize the motor controller in your code, you first have to define UARTLib::UARTConnection and two pins for the hall sensor. Then you can use these to initialize the motor controller itself. e.g. `MovingPlatform::Platform platform(uartConnection, hallSensorPinA, hallSensorPinB);

### Pin Layout Diagram
![Moving Platform Hardware Schematic](img/moving-platform-hardware-schematic.png)
<sup>Pin Layout Schematic Explaining the Hardware of the Moving Platform</sup>

| Element | Description |
| :-------------: | ------------ |
| Arduino | MCU of the moving platform. The Arduino in this project is an Arduino Due, all software is flashed onto this block. |
| Motor with Hall Sensor | DC motor with a hall sensor mounted on its axis. The hall sensor is triggered multiple times during a full rotation of the motor. |
| Qik 2S12V10 | UART DC motor controller. This hardware block turns serial commands into DC voltages being ran over the motors. |

## Software Dependencies
**R2D2-2018 Arduino Build Environment**<br>
Link: https://github.com/R2D2-2018/Build-environment

**R2D2-2018 UART_LIB**<br>
Link: https://github.com/R2D2-2018/UART_LIB

**R2D2-2018 hwlib**<br>
Link: https://github.com/R2D2-2018/hwlib

**R2D2-2018 Motor Controller**<br>
Link: https://github.com/R2D2-2018/MOTOR_CONTROLLER

### Install and user guide
#### Motor controller submodule
The moving platform uses the [motor controller module](https://github.com/R2D2-2018/R2D2-2018/wiki/Motor-Controller) as a submodule so that it can directly embed the motor interface.  
When you pull the repository, you can pull the submodule by executing the following command: `git submodule update --init --recursive`  
Make sure to keep the submodule up to date by using `git pull origin master` inside the submodule, or using `git submodule foreach git pull origin master` in the moving platform repo.  
For this to work, some cmake have been modified, so when updating the build environment, make sure to do the following:  
In the `BuildModule.cmake`, make sure to include `include_directories (modules/MOTOR_CONTROLLER/src/)`  
In the `TestModule.cmake`, make sure to include `modules/MOTOR_CONTROLLER/src/` in the `include_directories`  
And lastly the right files have to be included in the `Sources.cmake` from the submodule, for example `modules/MOTOR_CONTROLLER/src/motor_interface.cpp`  
If this all works correctly you should be able to include the motor controller like normal `#include "motor_interface.hpp"`

## Class Diagram
![](https://trello-attachments.s3.amazonaws.com/5af15ad1c2321085d8c1cad9/5b266f998ea9b6a6341c1a95/9b6f2565401a13df6e8703a0354720da/classDiagram.jpg) 

Link to the class diagram on draw.io, editable for everyone: 

https://drive.google.com/file/d/1FBoHjlTP7IrSLqvJDskM-EGZDYgGyu2Z/view?usp=sharing

## Tests
TODO

## Development Log
### Sprint 6 (scrum team 4)
This week was spent on implementing a motor interface into the moving platform.  
We decided to use the Qik2S12V10 in addition to the existing motor interface because we already had one laying around in the Techlab which we could use and we needed something to invest our time into.  
The development of the interface for this motor controller went smoothly, but during the implementation of it into our moving platform we ran into a big problem however. To figure out how far we've driven, we need to keep track of the hall sensor on the motor, but this means that while you're doing this, you can't do anything else.  
A way to solve this would have been to use something like RTOS from Wouter van Ooijen, but we didn't have enough time to implement this.

### Sprint 5 (scrum team 4)
This sprint the interface of the module has been changed a bit (see new class diagram). The module MotorController has been added to the git repo as a submodule. Unfortunately our module uses the master branch on the MotorController module, and the pull request for that module to master had not been approved. This sprint all the methods showed in the class diagram have been defined but they print dummy messages, or do nothing, instead of calling the MotorController submodule.

### Sprint 4
initial and [Class diagrams updated](https://drive.google.com/drive/folders/1NZhU3ccgfOVbSlD_LO_iXxuo5rymHLcw)

Completed cards:
- VS1 https://trello.com/c/Avnecwds/5-vs1-classes-and-functions

### Sprint 3
initial and [Class diagrams](https://drive.google.com/drive/folders/1NZhU3ccgfOVbSlD_LO_iXxuo5rymHLcw)

Completed cards:
 \-

Note:
Waiting for motor module for the implementation of movement. (again) (again)

### Sprint 2
Recreating slices and backlog according to new plan
Had our slices reviewed Sunday

Completed cards:
\- 

Note:
Waiting for motor module for the implementation of movement. (again)

### Sprint 1
Completed cards:
- [Base Platform] Scaled image to represent a platform (https://trello.com/c/t1D3120W/3-base-platform)

Pre-work:

Initialize files
Created Class diagram 
https://drive.google.com/open?id=1bOqnTbRCmP82yZ8PjrWOyqQvkEFAZJeT

Note:
Waiting for motor module for the implementation of movement.

# Research Summary

### Configuration
For a small platform, two small motors (i.e. servo, stepper or DC motor) should be enough. When wanting a bigger platform that could support more weight we recommend using four omni-directional wheels, with four wheel drive. By using separate motors to control the individual wheels the platform will become more agile and could turn 360 degrees. To ensure stability ball casters should be used to evenly distribute the weight.

Since there are too many variables to consider there is not one recommendation to make. All possible choices are completely dependent on the requirements for the platform.
The recommendations that fit will all and any platform are omni-directional wheels, ball casters, an emergency break within the software and a light but sturdy material like plastic or aluminium. 

### Stabilization and handling
There are two platform stabilization methods. Only one is relevant for our scope and project, which is piston suspension. The method uses two piston for left-to-right and up-down movement of the platform. A special sensor measures the roll and pitch of the platform and raises and lower the platform until there is no offset from the stable threshold. The frame beneath the platform which houses the motors is light and wider than its length to for a lower centre of mass for better handling. The weight of the object on the frame are placed in the center for better centre of gravity height. A can be used for steering to precisely rotate the wheelbase a certain degrees around the axis. If high torque (for larger platforms) is required a stepper motor is a better option.

A technique called ESC can be utilized for better yaw stability on the road. This ensures the motors “drive more in a straight line”. To ensure the motor power is divided evenly, the platform should be 4WD. Better shock stabilization (suspension pitch) when driving on a bumpy road can be realised by using polyurethane bushing for wheel shafts in combination with coil overs and wider tires.
