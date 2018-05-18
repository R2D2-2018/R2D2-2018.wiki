Trello link: https://trello.com/c/oz1JZAKU/68-camera

# Module
## Description
This module estimates the nonlinear trajectory of an object in a 3D space.

## Functionalities
The module is able to predict the position of an object traversing a nonlinear path in a 3D space.

## Required Hardware

# Development Log
### Sprint 1
Sprint 1 was a shorter sprint. Two classes have been made (Calculations and ObjectTrajectoryPredictor), due to different branches. They serve the same purpose and should be merged into a single object in a future sprint. The following functionalities have been added:
* A Vector3D data struct
* Getable position
* Calculable speed between two vector points
* Calculable position in 3D(linear) using xyz location of object

### Sprint 2
This is the current class diagram:

![](https://lh6.googleusercontent.com/tgqtu95RXYoQsF5D1fXpc1OT7yE9a8-EsJy5XD9hD9XQG4d6HBCQzrFxBImppDxxGPU98jYhzY4B0bT9LvsD=w1920-h925)

# Research Summary
To predict the trajectory of an object moving in a 3D space, the Unscented Kalman filter will provide the most accurate estimations, thus it is advised to use this algorithm.
