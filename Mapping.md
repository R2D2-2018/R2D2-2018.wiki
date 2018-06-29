# 1: Module Mapping

## 1.1: Description
This module gives its user the capability of mapping a three-dimensional space onto a two-dimensional plane by using a distance measuring sensor on top of a moving platform in conjunction with a servo to spin said sensor around. In doing so, by passing this module the distance sensor's data, its (relative) position in space and the angle at which the servo is rotated, we are able to utilise this information to construct a two-dimensional grid map.

### 1.1.1: Location mapping
Mapping surroundings from a single point of view can be quite tough, so the robot needs to be able to move around. This can be achieved using the Moving Platform module. The robot also needs to be able to rotate its sensor around independently. This can best be accomplished by using a servo motor, since it allows the robot to know the exact angle of rotation of the sensor. Last but not least, interfacing with the LIDAR-sensor is a must but this can easily be achieved by utilising the Distance module library.
A robot running this module will map its surroundings by moving about and rotating its LIDAR-sensor around to measure distances in every direction. In doing so it will create a two-dimensional grid map for itself comprising of its surroundings. Furthermore, the module should be capable of converting that two-dimensional map  to the graph data type that is used by the Path-finding module so that said robot may also prevent itself from hitting obstacles in said surroundings.


## 1.2 Trello link: https://trello.com/c/bw7AYhT7/66-mapping

## 2: Functionalities

## 2.1: Target Functionality
* The robot can move around in order to map and maintain its exact location (pref. using moving platform).
* The robot can rotate around its sensor in order to take measurements over 360 degrees.
* The robot reads out the sensor data and creates a two-dimensional map from it.
* The map can be converted into the graph format used by path finding.

## 2.2: Current Functionalities
At its current state, this module is able to maintain a map in memory and fill in detected obstacles, provided that the (relative) position and the angle of the sensor are known.

* `createNewMap(sizeX: int, sizeY: int, scale: int)`
This function creates a new grid map of the given dimensions. The scale value determines how many real life centimeters will be represented by a single grid point.
Not fully implemented yet!

* `move(angle: Angle, distance: int)`
This function needs to be called when the sensor is moved to a different location (by a moving platform for example). Angle is an absolute angle to a default 0 (This angle will also be applied to the sensors rotation). The distance is the number of centimetres the robot moved.
Not fully implemented yet!

* `getMap(): Map2D`
This function returns the generated grid map.

* `getGraph(): Graph`
This function returns a dummy instance of the Graph format.

## 2.3: Link Functions
* `const &getGrid() : const std::array<std::array<bool, X>, Y>`
Returns the map as read-only nested array. A grid point is true when it is set as an obstacle and false otherwise.

* `setRelativePointAsImpassable(Angle angle, double distance) : void`
This function sets a relative point (defined by its relative angle and distance from the sensor) as 'impassable'; meaning it updates the grid map with a point which we count as obstruction.

* `pointWithinMap(const Vector2D &point) : bool`
Returns whether or not the given vector point is within the boundaries of the generated map.

* `setSensorPosition(Vector2D newPosition) : void`
Sets the absolute position of the sensor in the map to the vector given in the parameter.

* `moveSensorCm(Angle angle, double distance, bool setRotation = false) : void`
Move the sensor in the given direction (comprised of an angle and a distance). This method, in contrast with the last one, moves the sensor on the map by delta (relative) position instead of absolute. It also converts real-life data directly into data usable in the two-dimensional grid map.

* `rotateSensor(Angle delta) : void`
Rotates the sensor's locally saved angle when given a relative angle to move to.

* `setSensorRotation(Angle angle) : void`
Rotates the sensor's locally saved angle to the given absolute angle.

* `clear(): void`
Clears the entire map.

# 3: Required Hardware
* Hardware: [TFMini LIDAR](https://github.com/SeeedDocument/Grove-TF_Mini_LiDAR/raw/master/res/DE-LiDAR%20TFmini%20Datasheet-V1.7-EN.pdf)

# 4: Pinout diagram
![htb1cxkrbnqwbknjszfxq6aplpxao](https://user-images.githubusercontent.com/31725766/41976417-63d3dcba-7a1d-11e8-8cd7-3b72f354abf3.jpg)

# 5: Software Dependencies
* [Development Workflow dependencies](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) 
* [Build environment dependencies](https://github.com/R2D2-2018/Build-environment)
* Custom Math library -> Pre-packaged with module. This module has been written before the R2D2 project started and thus is not subject to requirements in code standards made during this project. It should be taken as an external library. (NOTE: This library uses floating-point operations for some calculations, especially those pertaining to angles. Feel free to change this to fixed-point operations in the future).

## 5.1 Install guide
* No additional software required

## 6: Class diagrams
Initial Class Diagram:
![initial class diagram mapping](https://user-images.githubusercontent.com/22615455/41938738-2815bc54-7994-11e8-98c2-2077825607d6.png)

Complete Class Diagram:
![class diagram mapping](https://user-images.githubusercontent.com/22615455/41938737-27f78612-7994-11e8-991b-dc43af3778cc.png)

Download link: [drive folder](https://drive.google.com/open?id=1FHsst7wN4EBR5vUG4AsSunOXeoOZVOpN)

| Element       | Description   |
| :-----------: |---------------|
| Graph | This class is used as a mock class to represent a graph with nodes. The user can insert a list of nodes with their belonging edges. This class requires the Node class to function.|
| Nodes | This class is used as an `ADT` to represent a node. Each node consists of an id with a pointer to its adjacent nodes |
| Map2D | This is the highest level control class which uses a template instance to specify the size of the grid. It is dependent on the `Graph class` and `Round library`. It also uses the The `Angle` and `Vector2D` ADT classes; these are used for computational purposes. |
| Angle | This class is used as an ADT to represent an angle. It can either be represented in radial or degree units, determined by the `AngleType` enumerator value. Support for negative and closed loop values is also implemented | 
| Vector2D | This class is used as an ADT to represent a two dimensional vector. It contains all basic arithmetic operators (+, -, ==, *, and all corresponding assignment operators) as well as a length function. It also uses the math library for computational purposes |


# 7: Tests
As of the time of writing this, three individual tests have been made for this module. Namely a test for the Vector2D class, a test for the Map2D class and a test for the Angle class. The Vector2D unit test showcases the Vector2D class' capabilities (specifically the '+'-operator and the length() function). The Map2D unit test emulates a robot moving through the physical world and checks the error handling of the Map2D class. The Angle unit test verifies the Angle class' capabilities in converting between radian and degrees, handling negative angles and handling addition. All tests pass correctly as is proven by the following screenshot:
![test_mpping](https://user-images.githubusercontent.com/31725766/41976351-377c2bf4-7a1d-11e8-997b-a578fbc8cca0.jpg)

# 8: Development Log
## 8.1: Sprint 1 (scrum team 3)
A lidar class has been added, that is able to read from an arduino pin according to the UART protocol, and construct and return the distance and signal strength data. At its current state however there is no controlled delay between the readings of the pin. This needs to be implemented to match with the sensor's baud rate (see datasheet). This can be done in the function `Lidar::getPin()`.
There is a limit to the number of attempts to find the frame header (start byte). If there is no such byte found within the specified number of pin readings, an exception should be thrown. In the current implementation, the function `Lidar::waitForStart()` checks this number, and returns normally when the limit is reached. This results into undefined behavior. To avoid that, an exception should be thrown at line 96 in file `src/Lidar/lidar.cpp`. The exception class is not implemented yet.
**This sprint is not merged, because it contains a (bad) implementation of the UART protocol. This slice needs to be redone using the UART library provided by R2D2.**

## 8.2: Sprint 2 (scrum team 3)
The map class and its helper classes are added. The map class can be used to save the layout of the location (obstacles and walls). This is done by giving it the measured distance, the position and the rotation of the sensor.
Here is the class diagram of all the classes involved:
![img](https://image.ibb.co/g2BrmT/Classdiagram1.png)

## 8.3: Sprint 3 (scrum team 3)
Unfortunately the board could not manage to check the slices in time, so there is no further progress made in terms of coding. However we reached out to the team that is responsible for path finding, and discussed a few things about the used map data types. They use a graph data type for their path finding algorithm to operate on. (This can be found here: https://github.com/R2D2-2018/PATHFINDING/blob/development/src/graph.hpp) We agreed that we will first try to convert the grid map into their format, and if it fails, they will redesign their algorithm to work with a grid.
One important thing is, that there are limitations to the number of graph nodes that the algorithm can handle without becoming too slow to be usable. So a direct conversion from every grid point to a node is not the way to go. Instead, forming bigger regions by merging neighbor points, and then operate on those regions seems to be a viable solution to overcome efficiency problems.

## 8.4: Sprint 4 (scrum team 3)
In this sprint we worked on the map class, that has been redesigned quite a bit since the last sprint. Now it has almost all its functions fully implemented, and the strange bug with math.h is solved (by using another library instead.) The map function that is responsible for mapping the location from a single point of view, is added, and a dummy implementation of the function that converts the grid map to a graph has been made.
![classdg4](https://image.ibb.co/ktLeiJ/Classdiagram1.png)

Some of the classes wouldn't compile in the test environment, so they are not officially tested yet. (However they did just fine when used in the main project. This is definitely some issue with the test build environment.)

## 8.5: Sprint 5 (scrum team 4)
In this sprint we've studied the mapping and pathfinding modules for the getGraph function. We've brainstormed for idea's for the efficient conversion from a map to a graph and we've fixed the build environment, travis and tests. 

The algorithm idea can be found [here](https://drive.google.com/open?id=1zVcEepVKYYUdD6-D3jX5NrETVicKI_dKHfjeW5CF_9c).

## 8.6: Sprint 6 (scrum team 4)
In this sprint some safety checks have been added to the following methods:
* `setRelativePointAsImpassable`
* `setSensorPosition`
* `moveSensorCm`

The safety guards prevent the map class from writing outside the boundaries of its internal map, or setting the sensorPosition outside of the internal map.
Two private methods have been added to achieve this without code duplication:
* `pointWithinMap`
* `calculateRelativePosition`

# 9: Research Summary
In our research we found that the best best way for scanning with a camera, is the combination of a distance measuring sensor like a lidair with a camera. What the right camera to use is, depends on distance of the area because for the fastest and most accurate results the minimal resolution is needed. With a triangulation calculation using the lidar data and the edge detection of the angle the dimensions of the area can be calculated. 

After that a 2d coloured map will be generated were you only put in the objects or areas the robot can’t drive. Using SLAM to map would be faster but because we will probably work on an embedded platform that does not have the computer power to use a SLAM algorithm.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y


# 10: Algorithm
## 10.1: Introduction
Besides the safety checks, we've worked on the implementation of the map-to-graph conversion algorithm. Due to the size of the algorithm, a new class called 'MapToGraphConverter' has been created.

The assumptions are:
* The start coordinates are given.
* Recursion may not be used.
* The map matrix may not be changed.
## 10.2: Details 
The algorithm starts at the given point and moves across the grid depending on the values in its 4-connected neighborhood. 
The values are translated to a binary value which is then stored in a byte. 
Below is an example of the translated bits when the algorithm needs to move up.

<table>
<thead>
<tr>
<th>0</th>
<th>0</th> 
<th>0</th>
<th>0</th>
<th>UP</th> 
<th>RIGHT</th>
<th>DOWN</th>
<th>LEFT</th> 
</tr>
</thead>
<tbody>
<tr>
<td align="center">0</th>
<td align="center">0</th> 
<td align="center">0</th>
<td align="center">0</th>
<td align="center">1</th> 
<td align="center">0</th>
<td align="center">0</th>
<td align="center">0</th> 
</tr>
</tbody>
</table>

## 10.3: Implementation
Implementing directions this way allows for efficient detection of corners, branches and intersections, manipulation using bitwise operators and storage.
A stack is used for the temporary storage of branches and intersections. Once all bits are unset (no more direction to go into), the stack object can be popped to return to a previous position.

With this algorithm, far less nodes are required which allows us to store larger maps.

Due to time constraints, we've been unable to implement the edges.

The algorithm idea can be found [here](https://drive.google.com/open?id=1zVcEepVKYYUdD6-D3jX5NrETVicKI_dKHfjeW5CF_9c).

# 11: Future scope
The function Map2d::map() uses code from two different modules. First, the sensor needs to be rotated around by using a servo motor. This will be made by the team responsible for the motor controller. For every angle of rotation, the distance value of the lidar sensor needs to be read out. This will be done using the lidar library of the module distance measurement. Furthermore, Map2D::getGraph() function needs to be fully implemented. This should produce a Graph object based on the grid map. The exact data type can be found in the path finding repo. Unfortunately, it wasn't possible to link it, since it uses a different platform (it is made for desktop at the moment, but it will change). There has been made a mock class of the Graph to allow us to begin the integration of the code, but this is not the actual code that is being worked on by the path finding team, just a current state copy-paste. Therefore it is important to keep updating it whenever the original code changes.

# 12: Advice 
## 12.1: software:
- Triangulation calculations to process the data form the distance measuring sensor and the camera.
- Use the 2d coloured mapping method 

## 12.2: Advice hardware:
- Use a lidar sensor
- Camera with a resolution sufficient to do edge detection with the formula.
Right solution = Smallest detail / constant analysing method, so the distance from measurement impact the resolution.
- Embedded system with sufficient capabilities for calculating a 2d coloured map.
