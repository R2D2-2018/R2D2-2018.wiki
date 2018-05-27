Trello link: https://trello.com/c/oz1JZAKU/68-camera

Drive link:  https://drive.google.com/open?id=1TplZiOqZuZE6w5JjpI51hNo5luRDwqzc

# Module
## Description
The module needs to be able to return an image of its view according to the different settings. The settings of the camera will be: quality, size and the amount of pictures taken per second. The camera has to have different modes for night and day.
## Functionalities
The module should be able to control the following things:
- Image quality
- Image size
- Day night indicator

and its output should be as followed:
- Digital image from the current view

## Required Hardware
* ov5670 

# Development Log
### Sprint 1
We have chosen for the ov5670 camera to use in this project because it was recommended in the research paper and it was available. there is also a class diagram made. the class diagram give is still really basic.
The camera class is an interface class. for testing there has been made a mock class.
The camera class will make an image. the image is an abstract data type. there are two types of images witch are gray scale and color. the colorImage and grayscale containing color and grayscale pixels.

Class diagram:
https://drive.google.com/file/d/13pGeTbq63rpR53Yi0toKnh9oDpiKbDjs/view?usp=sharing
## Sprint 2 (team 5)
This sprint was used to setup the class sturcture and implementation for a the mock camera. This camera can be used for test when a camera is needed but the hardware is not available. An image consists of either GreyscalePixels or ColorPixels. The mock camera returns a color or greyscale image. A new class that extends the Camera class should be made for the real implementation of the camera. 
![Class diagram](https://i.imgur.com/S7ywbwr.png)

## Sprint 3(team 5)
In this sprint we worked on getting an image from the OV7670. We decided that a YCbCr class was needed because this is the format the OV7670 uses. This is implemented with a possibility to convert this to a greyscale image. An implementation for the operator<< is made so that any image can be send to the cout. Each type of pixel should have it's own implementation for the <<operator. In this sprint it is only implemented so that a greyscale image can be send to the hwlib::cout.


# Research Summary
To aid this module, research was done in the form of a research paper. In it we translated this module into two questions. The questions are as followed: "What characteristics of images are suited for recognising objects of 1dm3 within a 10 meter distance" and "What characteristics of images are suited for object recognition and prediction of fist-sized objects within a 10 meter distance?". 

To answer these questions we researched a variety of camera sensors to find out what characteristics one should watch out for before working on the camera module, as it's closer towards hardware interfacing than software. Along with researching what is required from the hardware output when it is used as input for future usage in object recognition.
The biggest difference would be CSI and CPI, but there were no CPI modules within our selection of camera sensors. What did stand out was the flexibility of the cameras. Flexibility turned out to be quite important for certain applications and uses of said camera, thus the advice is based around this.

All of the camera modules researched in our scope returned bit arrays back and all of them were capable of RGB or YUV(an older PAL format, which can be converted to RGB) color modes.
## Advice
Following the advice, a newer CSI camera sensor would be recommended. the OV5640 sensor in our case. It is highly flexible in terms of quality control and framerate. A cheaper alternative would be the OV7670 which has a set frame rate and quality output that would suffice for most standard applications. It is also recommended to start within the default parameters of video, which is 30fps or 60fps and a decent quality (720p for 30fps, VGA for 60fps) and to build around the subject/context you're trying to record.
There were unfortunately no specific day/night functionality within the cameras based on the research.