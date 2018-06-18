Trello link: https://trello.com/c/e1gj2jSa/72-strain-gauge

# Module
## Description
This module measures strain gauge pressure and reads the value for potential further processing.
This module could be used to detect if an object is placed on or taken off the robot or for example measuring the amount of strain.
The module should be calibrated. The module needs a calibration function to set its null point. 
## Functionalities

## Required Hardware

# Development Log

## Sprint 1/2
A strain gauge class has been set up, containing five functions: readSensor(), filterReadings(), convertVoltagetoResistance(int voltage), convertResistanceToX(int resistance).
These functions currently do little to nothing, but they contain a general description of their supposed workings. The convert functions also currently take a parameter, but these will most likely become member variables. Functions like readSensor() and filterReadings also may become private, they would only be run internally.
This is the current class diagram:
![Strain gauge class diagram](https://i.imgur.com/mJrNkzN.png)

## Sprint 3
It is now possible to measure the voltage a strain gauge, which can then be used to calculate the resistance and therefore the strain. The structure of the class has changed quite a bit, and can be found below.
Most functions work properly, only the calibrate() function is still empty.

![Strain gauge class diagram](https://i.imgur.com/wlf2yqA.png)

## Sprint 4
In this sprint, a calibration function should have been implemented, however, the required hardware for this module has not yet arrived, so it was unfortunately impossible to do that. A small start was been made though, but that code is not yet complete.
What was added is the getDeltaResistance() function, which returns the resistance difference with the resistance of the strain gauge in unstrained condition.

## Sprint 5
In this sprint we decided to use a flex sensor instead of the not-arriving strain gauge. The StrainGauge class has ben rebuilt a bit to mostly measure resistance and calibrating to a resistance 0 point. A FlexSensor class is inherited by the StrainGauge class and features a getAngle function. Using the measured resistance and mapping it to degrees, the angle of the flex sensor can be measured.

![Class Diagram](https://i.imgur.com/Riwi3y1.png)

# Research Summary
By default, a Strain Gauge with a temperature sensor in the very near distance from it for the best results. If the measurement needs to calculate very light strain or an Analog to digital converter is not available, the Vibrating wire is the good alternative. For long distances measurement or if there’s too much electromagnetic influences. The Fiber Bragg Grating will be the best pick. Only in strange applications Mercury-in-rubber. In general a Strain Gauge without a temperature sensor will be fine for fast changes. A Strain gauge is by far the cheapest and can be used for obstacle detection in the near distance of the sensor. A single Strain Gauge cost around 40 euro cent and will probably be the only thing that will be used in this project.  