Trello link: https://trello.com/c/bw7AYhT7/66-mapping

# Mapping
## Description
Using a camera and computer vision to map a indoor space. The robot will detect walls and possible obstructions and will transfer the data of the space to a map.

## Functionalities

## Required Hardware

# Development Log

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
