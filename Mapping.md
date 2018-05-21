Trello link: https://trello.com/c/bw7AYhT7/66-mapping

# Mapping
## Description
Using a camera and computer vision to map a indoor space. The robot will detect walls and possible obstructions and will transfer the data of the space to a map.

## Functionalities

## Required Hardware
Hardware: TFMini Micro LIDAR
datasheet: https://github.com/SeeedDocument/Grove-TF_Mini_LiDAR/raw/master/res/DE-LiDAR%20TFmini%20Datasheet-V1.7-EN.pdf
# Development Log
## Sprint 1
A lidar class has been added, that is able to read from an arduino pin according to the UART protocol, and construct and return the distance and signal strength data. At its current state however there is no controlled delay between the readings of the pin. This needs to be implemented to match with the sensor's baud rate (see datasheet). This can be done in the function Lidar::getPin().
There is a limit to the number of attempts to find the frame header (start byte). If there is no such byte found within the specified number of pin readings, an exception should be thrown. In the current implementation, the function Lidar::waitForStart() checks this number, and returns normally when the limit is reached. This results into undefined behavior. To avoid that, an exception should be thrown at line 96 in file src/Lidar/lidar.cpp. The exception class is not implemented yet.
**This sprint is not merged, because it contains a (bad) implementation of the UART protocol. This slice needs to be redone using the UART library provided by R2D2.**
## Sprint 2
The map class and its helper classes are added. The map class can be used to save the layout of the location (obstacles and walls). This is done by giving it the measured distance, the position and the rotation of the sensor.
Here is the class diagram of all the classes involved:
![img](https://image.ibb.co/g2BrmT/Classdiagram1.png)
# Research Summary
In our research we found that the best best way for scanning with a camera, is the combination of a distance measuring sensor like a lidair with a camera. What the right camera to use is, depends on distance of the area because for the fastest and most accurate results the minimal resolution is needed. With a triangulation calculation using the lidar data and the edge detection of the angle the dimensions of the area can be calculated. 

After that a 2d coloured map will be generated were you only put in the objects or areas the robot can’t drive. Using SLAM to map would be faster but because we will probably work on an embedded platform that does not have the computer power to use a SLAM algorithm.

Full research: https://drive.google.com/open?id=1OyJS0S9BCHFEy3T-DO8l6Lx9GXlpzbkKvEKSrfv_P2Y

## Advice software:
- Triangulation calculations to process the data form the distance measuring sensor and the camera.
- Use the 2d coloured mapping method 

## Advice hardware:
- Use a lidar sensor
- Camera with a resolution sufficient to do edge detection with the formula.
Right solution = Smallest detail / constant analysing method, so the distance from measurement impact the resolution.
- Embedded system with sufficient capabilities for calculating a 2d coloured map.
