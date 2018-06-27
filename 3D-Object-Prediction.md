Trello link: https://trello.com/c/CnsA2H3C/80-3d-object-positional-prediction

## Description
This module is being used to predict the next position of a moving object in a 3D space. Based on an object’s moving history, this module can calculate its next position. The algorithm used to do this is the `unscented Kalman filter`.  

## Functionality
### Target functionality
This module will be used to predict the next position of an object in a 3D space based on sample history. A single interface of this module should be able to identify multiple object and predict their positions. The calculated data can be stored locally.

- addObject(objectID int, objectWeight int): void
This method can store a new object with it's weight.

- deleteObject(objectID int): void
This method can delete a stored object based on its objectID.

- retrieveObjects(): struct
This method returns the struct of objects.

### Current functionality
This module is currently able to calculate the position for multiple objects travelling in a straight or a curved line. Objects can also be removed based on their ObjectID.

- addSample(samplePos: Vector3D, objectId: int, timeDelayMs: int): void

This method adds a new sample of an object based on its objectID. This is done by shifting the new sample into the sample array and the measurementDelay array. When accesed the arrays use the first in first out principle.

- clearSamples(objectID int): void

This method clears the stored samples for the given object based on its objectID.

- predictPosition(objectId: int, timeMs: int): Vector3D

This method calculates the position after given ms, using the interal stored samples of the previous path of the give object based on its objectID.

- getSpeed(objectId : int) Vector3D

This method will return the latest speed of the given object based on its objectID.

- clearSamples(objectID : uint8_t): void

This function clears the stored samples out of the sample array for the given object based on its objectID.

## Required Hardware
Even though this is a purly software logical/alogatimic module the code still needs to flash on an arduino to run in the current state of the module.

- Arduino due

### Pin layout diagram
There is no pinlayout appart form connecting the arduino to power(and a laptop if flashing is still needed).

## Software dependencies
The only software dependencie is the basic build enviorment with the standered liberaries.

When the code is copied and the module is created and generated with bmptk++, the arduino option has to be chosen for the code to work.

If git clone is used, which we recommend, the arduino build files will be used by default.

## Example code
```
auto nextPosition = PositionPrediction::Vector3D();
auto predictor = PositionPrediction::ObjectTrajectoryPredictor<1>();
predictor.addSample(PositionPrediction::Vector3D(0, 0, 0), 0, 0);
predictor.addSample(PositionPrediction::Vector3D(0, 0, 0), 0, 0);
predictor.addSample(PositionPrediction::Vector3D(10, 2, 5), 0, 100);
nextPosition = predictor.predictPosition(0, 
hwlib::cout << "X: " << nextPosition.getX() << " | Y: " << nextPosition.getY() << " | Z: " << nextPosition.getZ();
```

## Install guide
https://github.com/R2D2-2018/R2D2-2018/wiki/VS-code-setup-guide

## Class diagram
![cd](https://trello-attachments.s3.amazonaws.com/5af03650684eac01f20b7e94/5afeb9d1555eb8dda240f3c0/8521bcdb8fba524c051239d3b34e8a7d/3dObjectPositionPredictor.jpg)


| Element       | Description   |
| :-----------: |---------------|
| ObjectTrajectoryPredictor Class | This class is the interface that will be used. This class contains an array of ObjectData objects. These objects have samples used to calculate the predictions. |
| ObjectData Class | This class contains all information for objects of which the next position should be predicted. It has Set and Get functions to acces the data.|
| Vector3D Class | This class is a datastructure that contains X, Y and Z values of the object. It has Set and Get functions to acces the data.|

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
