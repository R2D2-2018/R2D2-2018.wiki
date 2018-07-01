# Description
This module enables detecting obstacles in the near range of the system. Obstacles should be detected when they are either touching or standing close to the system. This would, for instance, prevent the a robot from driving in to things or pushing objects accidentally. Mapping, navigating and object recognition are no parts of this module.

The module has some overlap with the Distance module because the HC-SR04 Ultrasonic Distance sensor is also integrated in that module. This was badly announced and implemented much later than in this module, however it might be more fitting for the Distance module. Currently, both implementations will continue to exist, but later in the project when linking the modules one implementation might change to working with the Distance module's functions.

Trello (SCRUM board): https://trello.com/b/Rv8wbg2Z/obstacle-detection

Trello (Project board): https://trello.com/c/sUkpdIXk/91-pressure-obstacle-detection

Github: https://github.com/R2D2-2018/OBSTACLE_DETECTION

# Functionalities
## Target
This module features distance and pressure sensors and a warning function.
* The module uses a distance sensor to warn about a possible incoming colission.
Using a HCSR04 distance sensor
A configurable distance value when the module has to warn

* The module uses a pressure sensor to notify about a colission.
Using a flex sensor

The module can be placed on the robot to notify about incoming colissions and/or an actual colission.
* `ObstacleDetection::getState()` : Returns either true or false based on if the module detects an obstacle nearby.
* `ObstacleDetection::getDistanceThreshold()` : Returns the value the distanceThreshold variable contains.
* `ObstacleDetection::getPressureThreshold()` : Returns the value the pressureThreshold variable contains.
* `ObstacleDetection::setDistanceThreshold(int distanceThreshold)` : Sets the distance threshold variable to the given value.
* `ObstacleDetection::setPressureThreshold(int pressureThreshold)` : Sets the pressure threshold variable to the given value.
* `FlexSensor::getState()` : Uses FlexSensor::getValue() internally and returns either true or false based on if a colission has happened.
* `FlexSensor::read()` : Returns value based on the angle of the sensor.
* `FlexSensor::calibrate()` : This function calibrates the sensor.
* `FlexSensor::reset()` : Reset the sensor's internal variables. Calibration needs to be preformed again.
* `DistanceSensor::getState()` : Uses DistanceSensor::getDistance() internally and returns either true or false based on if a colission is incoming.
* `DistanceSensor::getDistance()` : Returns an integer distance value the sensor has measured.
* `DistanceSensor::setDistanceWarningValue(distance: int)` With this function, the edge value in centimeters to obstacle is set for the warning state to turn to true.
* `DistanceSensor::getZone()` : Returns an integer of the zone where the object is.
* `DistanceSensor::getSpeed()` : Returns a float of how fast a object is coming to the robot.
* `DistanceSensor::getTimeOfArival()` : Return an integer of the prediction when the object will hit the robot in ms.
* `DistanceSensor::getActiveZone()` : Returns an integer of the zone where the object is.
* `DistanceSensor::getSpeed()` : Returns a float of how fast a object is coming to the robot.
* `DistanceSensor::setZone(int begin, int end)` : Sets the end and begin value of a zone.
* `SensorInterface::getPressureState()` : Returns the state of the pressure sensor. Returns true when sensing pressure, false when not sensing pressure.
* `SensorInterface::getDistanceState()` : Returns the state of the distance sensor as centimeters to most nearby obstacle in an integer variable.
* `SensorInterface::setDistanceWarningValue(const int &distance)` : Sets the edge value in centimeters for when the warning state must be set to true.
* `SensorInterface::getWarningState()` : Returns the state of the warning function.

## Current
* `ObstacleDetection::getState()` : Returns either true or false based on if the module detects an obstacle nearby.
* `ObstacleDetection::getDistanceThreshold()` : Returns the value the distanceThreshold variable contains.
* `ObstacleDetection::getPressureThreshold()` : Returns the value the pressureThreshold variable contains.
* `ObstacleDetection::setDistanceThreshold(int distanceThreshold)` : Sets the distance threshold variable to the given value.
* `ObstacleDetection::setPressureThreshold(int pressureThreshold)` : Sets the pressure threshold variable to the given value.
* `FlexSensor::read()` : Returns value based on the angle of the sensor.
* `FlexSensor::calibrate()` : This function calibrates the sensor.
* `FlexSensor::reset()` : Reset the sensor's internal variables. Calibration needs to be preformed again.
* `DistanceSensor::getDistance()` : Returns an integer distance value the sensor has measured. This should eventually use the `Distance` module instead of having it's own implementation.
* `SensorInterface::getPressureState()` : Returns the state of the pressure sensor. Returns true when sensing pressure, false when not sensing pressure.
* `SensorInterface::getDistanceState()` : Returns the state of the distance sensor as centimeters to most nearby obstacle in an integer variable.
* `SensorInterface::setDistanceWarningValue(const int &distance)` : Sets the edge value in centimeters for when the warning state must be set to true.
* `SensorInterface::getWarningState()` : Returns the state of the warning function.


# Required Hardware
* Ultrasonic Distance Sensor: HC-SRO4 (Owned by Wouter)
* Pressure Sensor: Flex Sensor 2.2" (Owned by Wouter)

# Pin layout diagram
The module consists of an Arduino Due board, an Ultrasonic sensor (HCSR04) and a pressure sensor (Flex Sensor 2.2").
![pinout](https://trello-attachments.s3.amazonaws.com/5a76de4b47c358d40b3b1370/5a81a7594bfdb02544e44fb2/471127abcb188e6b3c71024d405eef11/Pinout.png)

# Software Dependencies
There is no additional software required for this module to work other than the build-environment. This module runs on arduino.

# Class Diagram
![cd](https://trello-attachments.s3.amazonaws.com/5a76de4b47c358d40b3b1370/5a81a7594bfdb02544e44fb2/a29fc7c09d3b732b53cf4935870663b4/Classdiagram2.png)

| Element       | Description   |
| :-----------: |---------------|
|DataCommunication| Unimplemented|
|FlexSensor| FlexSensor class which, containing functions to control the FlexSensor pressure sensor|
|DistanceSensor|DistanceSensor class which, containing functions to control the HC-SR04 distance sensor|
|ObstacleDetection|Class that acts as an interface for the FlexSensor and DistanceSensor for the sake of obstacle detection|
|SensorInterface|Interface that acts as the location to request the state of the different sensors|

# Tests

## Unit tests

There are a fairly limited amount of units test available for this module, mostly because of being hardware heavy. For the existing unit tests the hardware data needed to be mocked in order to simulate real results.

[![Build Status](https://travis-ci.org/R2D2-2018/OBSTACLE_DETECTION.svg?branch=master)](https://travis-ci.org/R2D2-2018/OBSTACLE_DETECTION)

![](https://image.ibb.co/czBqwd/Capture.png)

## Flex sensor tests

### Raw value
In this test we look at the values provided by the flex sensor. As seen in the video the sensor sometimes provides a very high value and is not very accurate.
[Flex sensor raw value](https://youtu.be/zhoBoLeiy6s)

### Threshold test
In this test we look at the thresholds you can provide the flex sensor and test its ability to detect obstacles.

Flex sensor test with a threshold of 15. This threshold value is too low, resulting in many obstacles not being detected.
[Flex sensor threshold 15](https://youtu.be/6dHEMMEQC_8)

Flex sensor test with a threshold of 20. This threshold value seems about right, missing a few obstacles but being very accurate in general.
[Flex sensor threshold 20](https://youtu.be/Cu4rp7UcLXw)

Flex sensor test with a threshold of 45. This threshold value is too high, resulting in many false positives. It detects obstacles in almost any state the flex sensor is in.
[Flex sensor threshold 45](https://youtu.be/uQuVHHsCIkg)


## Distance sensor 

### Raw value
In this test we look at the values provided by the distance sensor. The sensor seems very responsive and accurate. It detects obstacles very well at a distance.
[Distance sensor raw data](https://youtu.be/PsHOc6iZGiI)

# Development Log

## Sprint 7, team 3 
This sprint has been held in order to finalise the modules.

To finalise this module, some documentation edits were required.
On wiki:
- Formatting
- Added functions to functionality list
- Updated description of Class Diagram
- Added and conducted tests as documented on wiki
- Reordering of certain segments

## Sprint 5
* Vertical slice (https://trello.com/c/UpB1QBFo/28-vs3-flexsensor-4)

- Flex Sensor class has been added. 
- Distance Sensor class has been added.
- Obstacle Detection class has been added.

## Sprint 4

* Vertical Slice: [Trello](https://trello.com/c/iRs98uCv)

In this sprint, the vertical slice #2 is completed. Catch tests are written, documentation is improved, and a function is added to filter out wrong sensor measurements. Also, the distance update function is added to the warning function. Warnings can now be set and used correctly. This adds a great functionality: the user only has to set a warning edge value (the maximum distance to an obstacle) in centimeters and the getWarningState function will always return TRUE when an obstacle is within this range or touching the pressure sensor.

The class ObstacleDetection is renamed to SensorInterface to clarify what it contains and does.

An empty class called DataCommunication is added. This class will contain the necessary features for communication with other modules.

In main.cpp a simple demo is written. An instance of SensorInterface is made with hwlib::target pins as parameters. The setWarningState is set to 20cm and getWarningState is called. With the correct hardware set-up (see [Hardware Setup](https://github.com/R2D2-2018/R2D2-2018/wiki/Pressure-Obstacle-Detection#hardware-set-up)) the warning state will be printed continuously, being 1 when the pressure button is pressed or the distance sensor measures an obstacle within the predefined distance (20 cm).

Now the hardware and software is working internally, the module only needs to be soldered together and a data communication feature must be added to link this module to other modules.

## Sprint 3

* Vertical Slice: [Trello](https://trello.com/c/iRs98uCv)

In this sprint, the distance sensor interface was created. The module is able to measure the distance to the nearest obstacle. The distance is returned a an integer by the function. So far, this is printed on the serial bus.

Unfortunately, technical issues prevented Catch tests to be written. There needed to be a way to simulate hardware (pin_in, pin_out) which was existent but not working properly. Thus, the vertical slice could not be delivered yet.

## Sprint 1+2

* Vertical Slice: [Trello](https://trello.com/c/6cAb7BBT)

Due to some technical issues the development of code on this module started late in the first sprint. Because of having the same scrum team and developer, sprint 1 and 2 will be documented in one section.

During this time a class structure has been created for the Pressure and Distance sensors, as well as a warning signal functionality. The class features functions that return the sensor values and the warning function state, and set the warning function's edge value for distance-to-obstacle warnings. The pressure sensor is working. The hardware is present and works fluently with the software.



# Research Summary
For the Pressure/Obstacle Detection module we researched what the most common methods of application were for electronic/robotic solutions. From that research we conclude the following advice:

Obstacle detection is best done using a combination of vision based and range based methods. Vision based methods use one or more cameras and image processing techniques to recognize shapes and objects from the frames. Range based simply put send out and reflect a signal off the surrounding area and upon receiving that signal back an obstacle has been detected. By using a combination of these methods obstacles can more completely and accurately be detected while potentially offering additional information such as object recognition and tracking, mapping and distance measurement. Below advice for each method is given.

Vision based: For this project, considering the scope and budget, a monocular camera setup is advised. While stereo vision is more accurate, capable of providing more information about obstacles and the environment, it is also much more resource intensive, processing and money wise. As such while a monocular camera only offers 2d image drawing of the environment, using image processing techniques and smart algorithms to detect and track feature points it should more than suffice to be able to detect most obstacles.

Range based: For the range based method two solutions deserve due consideration. Infrared and ultrasonic obstacle detection methods. Of the two infrared is the cheapest and offers the ability to detect even the smallest of obstacles. However it has limited range, suffers from daylight and other infrared sources interference and not all available sensors offer distance measurements. Ultrasonic is another fairly cheap solution with more range than the infrared methods and suffers less from background interference. Its drawback however is that due to sound having much higher wavelengths than light, oddly shaped or small obstacles might be missed.

In addition, the product owner requested research on obstacle detection through pressure detection. It should be noted that obstacle detection through pressure detection is always slower to detect obstacles than obstacle detection through vision or rangefinding methods. If, however, it is still deemed necessary, it is advised to use electromechanical pressure sensors, specifically Force Sensitive Resistors or Flex sensors. These sensors can be adhered to the surfaces where pressure needs to be detected and can detect pressure at low impact speeds. Other electromechanical pressure sensors, such as load cells, are still interesting, but not for this purpose.

Conclusion: Both a combination of a monocular camera and an infrared sensor or a monocular camera and ultrasonic sensors are advisable. The choice between the two depends on choices made for resource allocations, size of obstacles that wish to be detected and confidence in programming the camera module. In addition, if obstacle detection through pressure detection is still required, it is advised to use either Force Sensitive Resistors or Flex Sensors. 

More information can be found at: https://docs.google.com/document/d/13k0kE_yh__Vn90LT3I58n4K5GSMPq61SdYCr6KeKTC0/edit#