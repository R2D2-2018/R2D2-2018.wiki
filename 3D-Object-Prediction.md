Trello link: https://trello.com/c/CnsA2H3C/80-3d-object-positional-prediction

# Description
This module is used to predict the next position of an object in 3D space based on a sample history. It should be possible to predict positions of multiple objects with a single interface, by addressing them with an ObjectId. The calculations should also be done using the unscented kalman filter.

## Does
This module can calculate the position for multiple objects travelling in a straight line and store that data.

## Should do
This module is used to predict the next position of an object in 3D space based on a sample history. It should be possible to predict positions of multiple objects with a single interface, by addressing them with an ObjectId. The calculations should also be done using the unscented kalman filter.

## Current functions
```
addSample(samplePos: Vector3D, objectId: int, timeDelayMs: int): void
```
Add a sample to the sample list of an object. More samples will be saved.
Object id can be inserted

```
predictPosition(objectId: int, timeMs: int): Vector3D
```
Calculate the position where an object will be after a certain amount of milliseconds.

```
getSpeed(objectId : int) Vector3D
```
This method will return the latest speed for the given objectId

```
clearSamples(objectID int): void
```
After this slice this method be a dummy and do nothing yet.

## Required Hardware
- Arduino due
### Pin layout diagram

## Software dependencies
### Install guide

## Class diagram
![cd](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/8521bcdb8fba524c051239d3b34e8a7d/3dObjectPositionPredictor.jpg)

## Uitleg van classe diagram

## Development Log

### Sprint 6 (Team 3)
During this last sprint there have been no extra functionalities added to the existing ones. What we did was mostly minor changes to the code to match the standards or other requirements of the leads. For example namespace has been added, because it was missing from the entire module. The class ObjectTrajectoryPredictor became a template class, so the user can set the (maximum) number of objects that can be tracked. This allows for more memory efficiency. To make the code even more memory efficient, ObjectData now only stores the last 3 samples of position instead of the previously used 10. The other samples weren't used for anything at all, so they could get removed without consequences. The interface of the prediction method has also been unified, merging the two prediction functions (one for linear path, one for curved) together into one definitive method.

### Sprint 5 (Team 3)
In this sprint there has been a new functionality added to the ObjectTrajectoryPredictor class. This function is able to predict the position of the object even it is following a non-linear path. The prediction is now based on the previous 3 inserted samples of an object. It works by taking the second order derivative of the positions (acceleration), and applies that to further predictions, presuming that the acceleration stays the same. Note that this function gets unreliable as the prediction time increases.
There are some tests we made that show how the new prediction function works. The first 3 data points (blue line) are the provided samples with the known position. The following curve (orange line) represents the predictions for the coming 4 seconds, based on the provided positions.
![predictions](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/44c20877e7353e02819503d603aadd99/predictions.PNG)

### Sprint 4 (Team 4)
In this sprint the interface of the module has changed. The user can now interact with this module by inserting samples, from which the user can get the speed, and predict positions. Currently the module can hold 10 samples at a time.
ObjectTrajectoryPredictor can now also hold data for more than a single object, as the sample data is now stored in a class ObjectData. We also implemented the use of acceleration in the prediction. What we have to do in the next sprint is take care of the first sample acceleration (which now is equal to the speed of the first sample). Also we postponed the work on the use of gravitational force.

### Sprint 3 (Team 4)
This sprint the vertical slices were not approved in time so there has not been much work done. Build files and .vscode files were removed from the repo, and some operators for the Vector3D type were added. Other than that work has been done on the branch feature-accept_and_store_multiple_previous_positions.
We also made the other features even though the first one branch was not yet approved because of some personal errors in the tests. We also decided to drop the feature to accept multiple objects and handle them the same time. To do this the user can create multiple instances of the ObjectTrajectoryPredictor and use several of them.

### Sprint 2 (Team 4)
In this sprint the backlog items from vertical slice 1 have been reworked to the definition of ready and definition of done. No additional features have been added.
This is the current class diagram:
![](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/2b8db7220971f17f03c0b52687884555/class_diagram.jpg)

### Sprint 1 (Team 4)
Sprint 1 was a shorter sprint. Two classes have been made (Calculations and ObjectTrajectoryPredictor), due to different branches. They serve the same purpose and should be merged into a single object in a future sprint. The following functionalities have been added:
* A Vector3D data struct
* Getable position
* Calculable speed between two vector points
* Calculable position in 3D(linear) using xyz location of object

# Research Summary
To predict the trajectory of an object moving in a 3D space, the Unscented Kalman filter will provide the most accurate estimations, thus it is advised to use this algorithm.
