Trello link: https://trello.com/c/CnsA2H3C/80-3d-object-positional-prediction

# Module
## Description
This module estimates the nonlinear trajectory of an object in a 3D space.

## Functionalities
The module is able to predict the position of an object traversing a nonlinear path in a 3D space.

## Required Hardware

## Class diagram
![](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/c5037a2767c7e5002457c451235dc2f1/3dObjectPositionPredictor_(1).jpg)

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

### Sprint3 (Team 4)
This sprint the vertical slices were not approved in time so there has not been much work done. Build files and .vscode files were removed from the repo, and some operators for the Vector3D type were added. Other than that work has been done on the branch feature-accept_and_store_multiple_previous_positions.
We also made the other features even though the first one branch was not yet approved because of some personal errors in the tests. We also decided to drop the feature to accept multiple objects and handle them the same time. To do this the user can create multiple instances of the ObjectTrajectoryPredictor and use several of them.

### Sprint4 (Team 4)
In this sprint the interface of the module has changed. The user can now interact with this module by inserting samples, from which the user can get the speed, and predict positions. Currently the module can hold 10 samples at a time.
ObjectTrajectoryPredictor can now also hold data for more than a single object, as the sample data is now stored in a class ObjectData. We also implemented the use of acceleration in the prediction. What we have to do in the next sprint is take care of the first sample acceleration (which now is equal to the speed of the first sample). Also we postponed the work on the use of gravitational force.

### Sprint5 (Team 3)
In this sprint there has been a new functionality added to the ObjectTrajectoryPredictor class. This function is able to predict the position of the object even it is following a non-linear path. The prediction is now based on the previous 3 inserted samples of an object. It works by taking the second order derivative of the positions (acceleration), and applies that to further predictions, presuming that the acceleration stays the same. Note that this function gets unreliable as the prediction time increases.

# Research Summary
To predict the trajectory of an object moving in a 3D space, the Unscented Kalman filter will provide the most accurate estimations, thus it is advised to use this algorithm.
