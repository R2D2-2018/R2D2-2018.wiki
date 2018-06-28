Trello link: https://trello.com/c/udvTGTKz/89-robot-claw 

# Module
## Description

A robot claw, capable of opening and closing by moving its fingers outwards and inwards respectively. The fingers all move at the same time; they can not be controlled individually. These fingers should be equipped with sensors, which are used to check if an object is grabbed. The 'hand' where the fingers are mounted on can rotate around it's yaw axis to increase efficiency when picking up objects.

## Functionalities
### Target functionality

`open() : void`<br>
Open the robot claw.

`close() : void`<br>
Close the robot claw.

`setAngle(rotation: int) : void`<br>
Rotate the claw around its yaw.

`getAngle(): int`<br>
Get the current yaw rotation.

`getState(): ClawState`<br>
Get the current claw state.

`isConnected(): bool`<br>
Check if the uArm Swift Pro is connected.

`decodeGcodeResponse(): ClawFeedback`<br>
Decodes Gcode response into an OK or an Error code.

### Current functionality

`open() : void`<br>
Open the robot claw.

`close() : void`<br>
Close the robot claw.

`setAngle(rotation: int) : void`<br>
Rotate the claw around its yaw.

`getAngle(): int`<br>
Get the current yaw rotation.

`getState(): ClawState`<br>
Get the current claw state.

`isConnected(): bool`<br>
Check if the uArm Swift Pro is connected.

`decodeGcodeResponse(): ClawFeedback`<br>
Decodes Gcode response into an OK or an Error code.

### Documentation
The documentation for the claw is located in the same document as the documentation for the uArm:
[Documentation](https://cdn.sparkfun.com/assets/3/d/3/a/8/uArm-Swift-Pro-Quick-Start-Guide.pdf) (Please see page 41 for details about the actual commands).

As it turns out, the documentation is flawed. The error responses are not what they should be according ot the documentation. The error codes are listed on page 44, with a description about their meaning. The issue is, that this isn't actually what is returned. The uArm doesn't just return codes, it returns error messages. These full statements are much harder to catch and handle, since they are full sentences.

_Note: More research is necessary to fully confirm this flaw_

## Required Hardware
- uArm Swift Pro
- uArm metallic gripper accessory

The Uarm and the arduino should be connected in the following way:

- Arduino TX1(18) -> uArm RX2(D17) 
- Arduino RX1(19) -> uArm TX2(D16) 
- Arduino GND     -> uArm GND

An extra sensor is added in the claw to detect whether the claw is fully closed. These are simple conductors which will let the current through as soon as the claw is closed. This is measured with an internal pull-up resistor on the Arduino board. Connect the pins as following:
- Red wire   -> Arduino D13
- Black wire -> Arduino GND

### Pin Layout Diagram
[[img/robot_claw_pin_layout.png]]

## Software dependencies
This module doesn't have any software dependencies outside of the R2D2 build environment.

### Install and user Guide
N/A

## Class Diagram
[[img/robot_claw_class_diagram.png]]

## Tests

Because the robot claw module is primarily hardware, we've filmed the tests.

* [Movement test](https://youtu.be/h1_u9KulZsM)
* [Claw test](https://youtu.be/sOAZoIqqzv0)
* [Object detection test](https://youtu.be/cY-I5xbKZ_Q)

## Development Log

### Sprint 6, team 2 (18-06-18 to 26-06-18)
In the sixth sprint, the module has been developed to a point where it could be marked as complete.
The error detection has been finished. For both debug mode and normal use. A lot of tests have been written to confirm correct behaviour.

### Sprint 5, team 2 (04-06-18 to 18-06-18)
In the fifth sprint, this module has been moved from team 6 to team 2. We have set out this sprint to implement a way for the claw itself to rotate.
We haven't been successful in this. The claw can be rotated with servo 3. Sadly when we ask the arm to move this servo, nothing happens. We wanted to find out why this happend, but as it turned out, there is no propper error catching yet for the uArm. This will be implemented in VS6.

Detecting objects that are smaller 2 centimeters was a backlog item for this sprint. We haven't been able to figure out a way to get this to work properly. We will continue working on it.

### Sprint 4, team 6 (28-05-18 to 01-06-18)
In the fourth sprint, we have researched methods to further improve the reliability of the gripper. As it turned out, the uArm Swift Pro claw enables the user to receive three position states of the claw:
- Moving
- Open
- Grabbed object

We are able to receive the states ([commit](https://github.com/R2D2-2018/ROBOT_CLAW/commit/e3ba7d179eae82d5481c8c23198fcd3c24088668)), but the precision can use some improvements. The uArm only detects items that were larger than approximately 2 centimeters. It would be favourable to detect objects which are smaller than 2 centimeters. To achieve this we came up with the following concept explained below.

**Concept: Improved claw object detection**

To improve the precision of object detection within the claw, a concept was developed. The requirement of the concept is that we are able to detect objects smaller than two centimeters. 

[[img/robot_claw_object_detection_concept.png]]

The proposed solution is to attach two jumper wires to both sides of the claw to act as a button. If the circuit is closed (the contacts touch each other), we will know that there isn't any (non-conductive) material in the claw and thus no object has been grabbed. If the circuit is open, we are certain that an object has been grabbed.
Important to note is that the object detection provided by the claw interally will get higher priority. If the internal object detection of the uArm reports that an object has been grabbed, we **always** conclude that the object has been grabbed. Please refer to the table below for more information.

### Sprint 3, team 6 (21-5-18 to 25-5-18)
In the third sprint, the UART communication library was intergrated as a composition within the existing software/class architecture created in the first sprint. A lot of testing and troubleshooting was done to fix various problems, such as:
- Enabling the second serial port on the uArm Swift Pro was a rather complicated process, involving to send a command from a other client (like a PC), a modified firmware was flashed (created by Jeroen).
Guideline creating a modified firmware:
```
If it’s not convenient for your project, please try to modify the source code following the
steps below (handed by uArm):
1. Download the Arduino source file in Github.
2. Find the file named uArmSerial.cpp and modify the code in line 16 from _serial=&serial; to
_serial=&serial2; .
3. Find the file named uArmService.cpp and modify the code in line 693 from
commSerial.setSerialPort(&Serial); to commSerial.setSerialPort(&Serial2); .
4. Rebuild the files and download the code to uArm.
```
- Receiving strings which are send from the uArm. It was a difficult task to determine where the received string would end (character to be found: \n), while maintaining a receive buffer. Further parsing has to be done to extract data like the claw position, or return for example the current firmware version.

We still aren't able to receive the claw position. Also, we aren't able to determine if an item has been grabbed or released. These subjects should be extensively developed in further sprints.

To finish, the existing class diagram was modified significantly to make a better integration with the UART library.
 
### Sprint 2, team 6 (14-5-18 to 18-5-18)
In the second sprint, we made the UART communication library. With the use of the dedicated UART controller, it is possible to achieve a baudrate of 115200 bits per second. We looked at the option of using a bit banged solution. The problem with this solution is that it is to slow. 
We decided to use a Gcode parser. The Uarm uses Gcode commands for the various function of the arm and gripper. For the gripper, there are two commands: open/close and the status of the gripper. In the Gcode command open/close, it is possible to switch between a zero and a one. This is implemented in the open en close function in the ```Claw``` class. With the status command, it's possible to receive the state of the gripper. You will receive: ```0``` for stop, ```1``` for working or ```2``` for grabbing things. This will be implemented in the next sprint.

### Sprint 1, team 6 (7-5-18 to 13-5-18)
In the first sprint we built a class architecture. We built three classes, The Claw class, The ClawSensing class and the UARTCommunication class. We are using the uArm Swift Pro. On the uArm it is possible to attach a gripper. The gripper works with UART, therefore we implemented a UART class. For now in this first sprint it's just a mock class with a text output. The Claw sensing is a zero version of the code. The Claw class contains the first couple of functions. These functions are mock functions but can be worked on. For the dedicated UART controller there must be software written to achieve a baudrate of 112500. This is required for the uArm.

Created the initial class architecture.

[[img/robot_claw_initial_class_architecture.png]]

### Research Conclusion
Referenced chapters can be found in [this research paper].(https://docs.google.com/document/d/1ZKF4Kn5ZfBHX8RTjJ0aVrzu7YdWBvIErPlKSKWbITl4/edit#)

Since we recommend using the uArm Swift Pro for the robot arm module (Chapter 4.3), the uArm metallic gripper accessory is our recommendation for the robot claw. This gripper can be controlled with G-Codes. An overview of the G-Code commands can be found in the table in chapter 4.4.1 and for the extensive version page 41 of the [quick start guide].(https://cdn.sparkfun.com/assets/3/d/3/a/8/uArm-Swift-Pro-Quick-Start-Guide.pdf)

When trying to detect whether you’re holding an object, we recommend to use piezoelectric sensors. These sensors are cheap, very small/thin and can even detect vibration on their surface so that we can even detect if the object is slipping out of our grasp.

#### States

TRUE -> Object detected

FALSE -> No object detected

| uArm internal detection         | Conductive button detection    | Object detected? |
| ------------- |:-------------:| -----:|
| TRUE      |  TRUE | **YES** |
| TRUE      | FALSE      |   **YES** |
| FALSE | FALSE      |    **NO** |
| FALSE | TRUE | **YES** |