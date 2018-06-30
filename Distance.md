## Description

This module measures the distance to an object. The module supports the use of distance sensors HCSR04 (ultrasonic) and TF Mini LiDAR to measure distance.

## Functionality

* Return the distance to an object in centimetres;
* Choose between the two distance sensors (ultrasonic and lidar);
* Filter measurements with a median, FIR or averaging filter.

## Required Hardware

* TF Mini LiDAR sensor;
* HC-SR04 Ultrasonic Distance sensor;
* Arduino Due board.

### Pin Layout Diagram

![Hardware Layout](https://camo.githubusercontent.com/d68c65d71d27ebb52f1b753669a64a8a1fa41773/68747470733a2f2f707265766965772e6962622e636f2f6933456963642f53637265656e73686f745f312e706e67)

## Software dependencies

This part describes what extra software is necessary to use the module, i.e. OpenCV, but should also describe which version of the Build Environment should be used (Arduino, PC, etc.).

### Install and user Guide

This subparagraph should describe how and where this extra software should be installed, and how it should be set up to work with the module. If this requires special interaction with the build environment (i.e. different commands to generate the build files) this should be mentioned here as well.

## Class Diagram

This paragraph shows the class diagram, up to date with the functionality described earlier. It should contain a description of the class diagram, much like the one currently on [the Pathfinding wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Pathfinding#class-diagram). If more diagrams are or should be made, they can be placed on the wiki under a new, seperate header specifying the type of diagram.

## Tests

This paragraph showcases all tests that prove that the current fuctionality works. For hardware tests, this could mean photos and/or videos, as can be seen on [the Temperature wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Temperature#evaluation). For logic tests, code snippets and links to Travis logs should be enough.

## Development Log

This is where the development log should go, followed by the Research Conclusion. Note that the order of the development log should be from newest to oldest sprint.