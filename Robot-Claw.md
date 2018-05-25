Trello link: https://trello.com/c/udvTGTKz/89-robot-claw 

# Module
## Description
A robot claw, capable of opening and closing by moving its fingers outwards and inwards respectively. The fingers all move at the same time; they can not be controlled individually. These fingers should be equipped with sensors, which are used to check if an object is grabbed. 

## Functionalities
- Open and close on command
- Detect whether the claw is holding something

## Required Hardware
- uArm Swift Pro
- uArm metallic gripper accessory

# Development Log
## Current state

## Sprint 2, team 6 (14-5-18 to 18-5-18)
In the second sprint, we made the UART communication library. With the use of the dedicated UART controller, it is possible to achieve a baudrate of 115200 bits per second. We looked at the option of using a bit banged solution. The problem with this solution is that it is to slow. 
We decided to use a Gcode parser. The Uarm uses Gcode commands for the various function of the arm and gripper. For the gripper, there are two commands: open/close and the status of the gripper. In the Gcode command open/close, it is possible to switch between a zero and a one. This is implemented in the open en close function in the ```Claw``` class. With the status command, it's possible to receive the state of the gripper. You will receive: ```0``` for stop, ```1``` for working or ```2``` for grabbing things. This will be implemented in the next sprint.

## Sprint 1, team 6 (7-5-18 to 13-5-18)
In the first sprint we built a class architecture. We built three classes, The Claw class, The ClawSensing class and the UARTCommunication class. We are using the uArm Swift Pro. On the uArm it is possible to attach a gripper. The gripper works with UART, therefore we implemented a UART class. For now in this first sprint it's just a mock class with a text output. The Claw sensing is a zero version of the code. The Claw class contains the first couple of functions. These functions are mock functions but can be worked on. For the dedicated UART controller there must be software written to achieve a baudrate of 112500. This is required for the uArm.

Created the initial class architecture

![](https://i.imgur.com/LDu41Lt.png)

# Research Summary
Referenced chapters can be found in [this research paper.](https://docs.google.com/document/d/1ZKF4Kn5ZfBHX8RTjJ0aVrzu7YdWBvIErPlKSKWbITl4/edit#)

Since we recommend using the uArm Swift Pro for the robot arm module (Chapter 4.3), the uArm metallic gripper accessory is our recommendation for the robot claw. This gripper can be controlled with G-Codes. An overview of the G-Code commands can be found in the table in chapter 4.4.1 and for the extensive version page 41 of the [quick start guide](https://cdn.sparkfun.com/assets/3/d/3/a/8/uArm-Swift-Pro-Quick-Start-Guide.pdf)

When trying to detect whether you’re holding an object, we recommend to use piezoelectric sensors. These sensors are cheap, very small/thin and can even detect vibration on their surface so that we can even detect if the object is slipping out of our grasp.
