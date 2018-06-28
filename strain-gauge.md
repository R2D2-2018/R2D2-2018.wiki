Trello board: https://trello.com/c/e1gj2jSa/72-strain-gauge

## Description
This module measures strain. It provides an interface for a flex sensor to detect bending. The module is designed so that other strain gauges / sensors can easily be added. It calculates the amount of resistance and it can calculate this into the amount degrees bent from a set 0-point. Also, it supports a calibration function so the 0-point can be set to derive the amount of bending from.

## Functionalities
`getResistance() : int`<br>
Returns resistance calculated from measured voltage and current.

`getAngle(): int`<br>
Returns amount of degrees bended from the calibrated 0-point.

`calibrate()`<br>
Call this function to calibrate the bending (Flex) sensor. A 0-point will be set so the bending in degrees can be calculated from this point.

`filterReadings()`<br>
Filter several readings to get a more reliable impression.

## Required Hardware
* Arduino Due
* 6" Flex Sensor
   - This sensor was recommended by research team 3: "A Strain gauge is by far the cheapest and can be used for obstacle detection in the near distance of the sensor. A single Strain Gauge cost around 40 euro cent and will probably be the only thing that will be used in this project."
* 47K ohm Resistor

### Pin Layout Diagram
[[img/strain_gauge_pin_layout.png]]
Connect the Flex Sensor to 3.3V and ADC pin A1.
Connect the 47K ohm resistor as pull-down between the ADC pin and ground.

## Software dependencies
- BMPTK++ Arduino build environment

### Install and user Guide
This module uses the default BMPTK++ build environment for Arduino, see the [Development Workflow](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) page for more info.

## Class Diagram
[[img/strain_gauge_class_diagram_sprint_5.png]]

| Element       | Description   |
| :-----------: |---------------|
| StrainGauge Class | This class offers an interface for the strain gauge sensors, it has functionality for returning the measured resistance and calibrating a sensor. The class should be uses by other classes to create a specialization for different types of strain gauge sensors, like the FlexSensor class does. |
| FlexSensor Class | This class is a child of the StrainGauge class and is used as an interface for the 6" flex sensor mentioned in the Required hardware section. It uses the parents methods for calibration and measuring the resistance, but also offers functionality to calculate the angle of the flex sensor |

## Tests

### Unit tests
The unit tests work both locally and on Travis:

Travis:<br>
https://travis-ci.org/R2D2-2018/STRAIN_GAUGE/builds/396464854?utm_source=github_status&utm_medium=notification

Local:<br>
[[img/strain_gauge_unit_tests.png]]

### Monkey tests
Due to the previous teams not having recordings of the working module, and our team not having the correct hardware for the setup (public transport where on strike during this review so we could not get the missing hardware) no working monkey test could be added to the wiki.
However in the sprint review of 18-06-2018 a working demo was given and the previous team guarantees that it works.
A test setup with 5 10k ohm resistors replacing the 47k ohm resistor was made, but this did not result in a working module.

[[img/strain_gauge_setup_1.png]]
[[img/strain_gauge_setup_2.png]]
[[img/strain_gauge_setup_3.png]]
[[img/strain_gauge_setup_not_working.gif]]

# Development Log

## Sprint 6
The last vertical slice was delivered in the previous sprint, meaning we haven't made any functional improvements or changes. The delivered code on the Development branch was pulled to the Master branch which required some minor changes surrounding documentation and datatypes. The class diagram is unchanged (see Sprint 5 for actual class diagram).

## Sprint 5
In this sprint we decided to use a flex sensor instead of the not-arriving strain gauge. The StrainGauge class has been rebuilt a bit to mostly measure resistance and calibrating to a resistance 0 point. A FlexSensor class is inherited by the StrainGauge class and features a getAngle function. Using the measured resistance and mapping it to degrees, the angle of the flex sensor can be measured.
[[img/strain_gauge_class_diagram_sprint_5.png]]

## Sprint 4
In this sprint, a calibration function should have been implemented, however, the required hardware for this module has not yet arrived, so it was unfortunately impossible to do that. A small start was been made though, but that code is not yet complete.
What was added is the getDeltaResistance() function, which returns the resistance difference with the resistance of the strain gauge in unstrained condition.

## Sprint 3
It is now possible to measure the voltage a strain gauge, which can then be used to calculate the resistance and therefore the strain. The structure of the class has changed quite a bit, and can be found below.
Most functions work properly, only the calibrate() function is still empty.
[[img/strain_gauge_class_diagram_sprint_3.png]]

## Sprint 1/2
A strain gauge class has been set up, containing five functions: readSensor(), filterReadings(), convertVoltagetoResistance(int voltage), convertResistanceToX(int resistance).
These functions currently do little to nothing, but they contain a general description of their supposed workings. The convert functions also currently take a parameter, but these will most likely become member variables. Functions like readSensor() and filterReadings also may become private, they would only be run internally.
This is the current class diagram:
[[img/strain_gauge_class_diagram_sprint_1.png]]

## Research Summary
By default, a Strain Gauge with a temperature sensor in the very near distance from it for the best results. If the measurement needs to calculate very light strain or an Analog to digital converter is not available, the Vibrating wire is the good alternative. For long distances measurement or if there’s too much electromagnetic influences. The Fiber Bragg Grating will be the best pick. Only in strange applications Mercury-in-rubber. In general a Strain Gauge without a temperature sensor will be fine for fast changes. A Strain gauge is by far the cheapest and can be used for obstacle detection in the near distance of the sensor. A single Strain Gauge cost around 40 euro cent and will probably be the only thing that will be used in this project.  