# i: OV5650 / OV7670 arduino camera is not being used anymore, please ignore: 
* Development log items Sprint 1 to 5
* Research Summary

# 1: Module Raspberry Pi Camera

## 1.1: Description
The module needs to be able to return an image of its view according to the different settings. The settings of the camera will be: folder path, size and the amount of pictures taken per second. The camera has to also be able to convert a recording to a mp4 file using the MP4Box library. At last the camera needs to able to record in a live video feed and translate frame data to base64 code

### 1.1.1: Reading data
the camera has a build in library called `raspistill` and `raspivid`. These library can be called inside a terminal in the form of a commando. Data can either be read in the form of a pipeline output or a image file can be made directly 

## 1.2: Trello link: https://trello.com/c/oz1JZAKU/68-camera

# 2: Functionalities
## 2.1: Basic description:
The module should be able to control the following things:
- Frame size
- Folder location
- FPS
- base64 encoding 
- live (local) transition 

and its output should be as followed:
- Digital image from the current view
- Digital video file
- Frame data
- Encoded base64 frama data

## 2.2: Functions:

`takeImage(name: const char*, fileType: const char*)`
* creates a image with a user specified name and filetype

`takeVideo(name: const char*, durationMS: unsigned int)`
* creates a mp4 video with a user specified name

`startVideoFrame(processingTask: std::function<bool(std::string&)&> )`
* is used as a link function enable the user to retrieve encoded frame data and perform a processingtask inside the main thread

# 3: Required Hardware
* Raspberry pi Noir camera [link](https://www.conrad.nl/p/raspberry-pi-camera-module-raspberry-pi-622959?WT.mc_id=gshop&gclid=Cj0KCQjwpcLZBRCnARIsAMPBgF1JqfrjKHnO4d5PaCi86CPEat-KYuAwlzrjKQ1bdZ8gumylLrMz1XEaAqZfEALw_wcB&tid=958584211_49293497018_pla-374549779363_pla-622959&WT.srch=1&vat=true&insert_kz=8J)
* Raspberry pi 3b
* sd card with at least 8gb of storage

# 4: Pinout diagram
![connetion](https://user-images.githubusercontent.com/22615455/41874047-07eb1848-78c7-11e8-9311-a2ad73d63c48.jpg)

# 5: Software dependencies:
* Python3+ 
* MP4Box
* Raspbian OS

## 5.1 Install guide:
**Installing Raspbian:**
[click here](https://www.raspberrypi.org/documentation/setup/)

**Setting up Noir camera**
[click here](https://thepihut.com/blogs/raspberry-pi-tutorials/16021420-how-to-install-use-the-raspberry-pi-camera)

**Installing MP4Box:**

Install gpac:
* `cd /home/pi/{direction of R2D2 folder}`
* `sudo apt-get install subversion`
* `svn co https://svn.code.sf.net/p/gpac/code/trunk/gpac gpac`

Configure MP4Box
* `cd gpac`
* `./configure --disable-opengl --use-js=no --use-ft=no --use-jpeg=no --use-png=no --use-faad=no --use-mad=no --use-xvid=no --use-ffmpeg=no --use-ogg=no --use-vorbis=no --use-theora=no --use-openjpeg=no`
* `make`
* `make install`
* `cp bin/gcc/libgpac.so /usr/lib`

Check if MP4Box is installed correctly
* `MP4Box -version`

# 6: Class diagrams
Initial Class Diagram:
![initial class diagram](https://user-images.githubusercontent.com/22615455/41874146-4c6f7c48-78c7-11e8-8e01-d31da13e9ae0.png)

Complete Class Diagram:
![class diagram](https://user-images.githubusercontent.com/22615455/41909923-84d4d7be-7948-11e8-88bb-9fd1cf1a05ce.png)

Download link: 
[drive folder](https://drive.google.com/open?id=17PsNjcpsa9KgfKAkutmYzL_XAc7A8wkN)

# 7: Tests
- To ensure the camera works we took an image and looked if it could be found in the specified image path
- To ensure the base64 encoder works we translated a raw image to a base64 string: 
![test](https://user-images.githubusercontent.com/22615455/41909280-eccd0f82-7946-11e8-9fb0-57e4f846badc.jpeg) 

# 8: Development Log
## 8.1: Sprint 1
We have chosen for the ov5670 camera to use in this project because it was recommended in the research paper and it was available. there is also a class diagram made. the class diagram give is still really basic.
The camera class is an interface class. for testing there has been made a mock class.
The camera class will make an image. the image is an abstract data type. there are two types of images witch are gray scale and color. the colorImage and grayscale containing color and grayscale pixels.

### 8.1.1: Class diagram:
https://drive.google.com/file/d/13pGeTbq63rpR53Yi0toKnh9oDpiKbDjs/view?usp=sharing

## 8.2: Sprint 2 (team 5)
This sprint was used to setup the class sturcture and implementation for a the mock camera. This camera can be used for test when a camera is needed but the hardware is not available. An image consists of either GreyscalePixels or ColorPixels. The mock camera returns a color or greyscale image. A new class that extends the Camera class should be made for the real implementation of the camera. 
![Class diagram](https://i.imgur.com/S7ywbwr.png)

## 8.3: Sprint 3(team 5)
In this sprint we worked on getting an image from the OV7670. We decided that a YCbCr class was needed because this is the format the OV7670 uses. This is implemented with a possibility to convert this to a greyscale image. An implementation for the operator<< is made so that any image can be send to the cout. Each type of pixel should have it's own implementation for the <<operator. In this sprint it is only implemented so that a greyscale image can be send to the hwlib::cout.
the OV7670 class has also been made what can capture one line of pixels and put it in an array but there was some trouble reading the senor data from the camera. the clocks from the camera are not working fine. The clock signal are connected to an oscilloscope but the didn`t apear i clear signal. there was only noise. also with cout on the arduino due the signals didn`t change.
![](https://imgur.com/RgPRg6N.png)
![](https://imgur.com/Ij4e2hh.png)
![](https://i.imgur.com/ekEUuWQ.png)

## 8.4: Sprint4(team 5)
This sprint we worked on writing the hardware interface for the OV7670. Due to some issues with the hardware we could not get a working product. The problem was that we could not get a signal from the PCLK pin. This pin determins when the individual data pins could be read, therfore it is not possible to read data from those pins. It is not possible to read a image from the sensor. ![Signal Timing](http://2.bp.blogspot.com/-K-OIuy-inUU/UA2gp3SYgYI/AAAAAAAAAPg/Gure3RWI8G4/s320/href.png)

This sprint we had some discussions with other teams that worked on other modules that can use a input image. They pointed out that they could not use a camera connected to the arduino and would rather have a cammera connected to the Raspberry Pi. This in combination with the OV7670 being a sensor that is dificult to use leads to our advice to use the Raspberry Pi camera module for the implementation of the camera module. 

We did some research to the Raspberry Pi camera module. This module can be used in combination with opencv that the some other modules are using. This would lead to a camera module that is easier for the other modules to use than the OV7670. The Raspberry Pi camera module also has a higher quality the OV7670. The downside is that the price of the Raspberry Pi camera module is a lot higher then that of the OV7670. But we would suggest to use the Raspberry pi module for the implementation of this module.

## 8.5: Sprint5(team 6)
With the knowledge of the previous team (team5) we figured out that the OV7670 required a hardware interrupt to be functional. The register REG_PIOC_PDSR is responsible for the IO of the xCLK pin that is connected to the camera. The pin will provide a 12bit value which is stored insides this register. The first 4 bits are used as a status indicator (image has been taken, corrupt image, etc..). For some reason it is not possible to read the first 4 bits out of the register. This causes the output result to the default of (ASCII 129). See end result:
![fail 1](https://user-images.githubusercontent.com/22615455/41534426-d73e32ca-72fe-11e8-806a-11a9ac4c4c17.jpeg)

You also need a hardware interrupt on the falling edge of the pxCLK to ensure the VSYNC task does not intervene with the buffer write task of the camera. `HWLIB` does not provide the functionality of a hardware interrupt.

We also tested the register to see if we are not experiencing an hardware failure. We used a register/hardware test from a [webblog](http://privateblog.info/chtenie-registrov-arduino-due-i-ov7670/). The results are as followed: 
![fail2](https://user-images.githubusercontent.com/22615455/41534463-f012abc8-72fe-11e8-9d2c-f6e1ad5bc68e.jpeg)
     
As you can see from the results, the registers on the OV7670 can not be addressed which means the camera is likely broken. This can be because of the high clock frequency of 10Mhz which was required by the datasheet, but discouraged by multiple sources on arduino and mbed forums.  

## 8.6: Sprint6 (Team 6)
Due to hardware failures in sprint 5 we decided to switch over to the Raspberry Noir Pi camera. This is a digital camera which connects to the CSI Camera Port. By using the standalone raspivid/raspistill library you are able to capture video frames or images. This is done in the form of a terminal command. To ensure the library works we first made a python mock class which runs commandos hard coded.  

After we managed to make it work, we decided to port it over to C++. We encountered some unexpected difficulties with setting up the makefile. To ensure we do not have to manually create object files we decided to scrap our previous custom makefile and opt for a general one. When the makefile difficulties were set, the rest of the porting process went smoothly. 

In the previous python code, you were not able to apply the recorded fps to the h264 file which was generated. To do this we used a library called [MP4Box](https://gpac.wp.imt.fr/mp4box/) made by [GPAC](https://gpac.wp.imt.fr/). 

### 8.6.1: Live video feed transmition
To be able to link our module with others (for ex Live Video feed) we decided it was necessary to create set "communication functions". The main purpose of these functions is to a provide low level data output in fast way to ensure other libraries could utilize this. When discussing with some project owners who might use out library, the encoding of image frame data to base64 was a must. With some clever programming we managed to retrieve the pipeline output of the raspivid commando and convert this locally to base64. Another library can call the function `startVideoFeed(std::function<bool(std::string)>&)` to retrieve a base64 frame and use a lambda function to then perform some needed processing task. 

We also gave the user the opportunity to only retrieve one frame in base64. But sadly this function takes at least 1 second to perform its tasks so it could not be used in real-time applications 

# 9: Research Summary
To aid this module, research was done in the form of a research paper. In it we translated this module into two questions. The questions are as followed: "What characteristics of images are suited for recognising objects of 1dm3 within a 10 meter distance" and "What characteristics of images are suited for object recognition and prediction of fist-sized objects within a 10 meter distance?". 

To answer these questions we researched a variety of camera sensors to find out what characteristics one should watch out for before working on the camera module, as it's closer towards hardware interfacing than software. Along with researching what is required from the hardware output when it is used as input for future usage in object recognition.
The biggest difference would be CSI and CPI, but there were no CPI modules within our selection of camera sensors. What did stand out was the flexibility of the cameras. Flexibility turned out to be quite important for certain applications and uses of said camera, thus the advice is based around this.

All of the camera modules researched in our scope returned bit arrays back and all of them were capable of RGB or YUV(an older PAL format, which can be converted to RGB) color modes.

