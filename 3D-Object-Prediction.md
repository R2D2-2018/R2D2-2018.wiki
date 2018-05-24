Trello link: https://trello.com/c/oz1JZAKU/68-camera

# Module
## Description
This module estimates the nonlinear trajectory of an object in a 3D space.

## Functionalities
The module is able to predict the position of an object traversing a nonlinear path in a 3D space.

## Required Hardware

# Development Log
### Sprint 1 (Team 4)
Sprint 1 was a shorter sprint. Two classes have been made (Calculations and ObjectTrajectoryPredictor), due to different branches. They serve the same purpose and should be merged into a single object in a future sprint. The following functionalities have been added:
* A Vector3D data struct
* Getable position
* Calculable speed between two vector points
* Calculable position in 3D(linear) using xyz location of object

### Sprint 2 (Team 4)
In this sprint the backlog items from vertical slice 1 have been reworked to the definition of ready and definition of done. No additional features have been added.
This is the current class diagram:

![](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/2b8db7220971f17f03c0b52687884555/class_diagram.jpg)



# Research Summary
To predict the trajectory of an object moving in a 3D space, the Unscented Kalman filter will provide the most accurate estimations, thus it is advised to use this algorithm.
