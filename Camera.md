Trello link: https://trello.com/c/oz1JZAKU/68-camera

Drive link:  https://drive.google.com/open?id=1TplZiOqZuZE6w5JjpI51hNo5luRDwqzc

DataShee link: https://www.voti.nl/docs/OV7670.pdf

# Module

![](https://imgur.com/lM0oYf4.png)

## Description
The module needs to be able to return an image of its view according to the different settings. The settings of the camera will be: quality, size and the amount of pictures taken per second. The camera has to have different modes for night and day. 

## reading data
the camera has 10.5MHZ clock input from the due and the due polls two signals from the camera. The HREF will rise when the camera start with sending 1 horizontal line and will fall when it finished the line. The PLCK will fall when it`s sending 1 byte. in short: the due needs do read the data when the HREF is high and poll a byte when the PLCK is low.
The camera sends 1 byte parallel through D0-D7 at every falling edge of the PLCK

## YCbCR
by default the camera sends it`s data in the YCbCr422 format. the YCbCr422 containts 3 channel: red, blue and the grayscale channel. 2 pixel share one red and blue channel but every pixel has his own Grayscale channel.
the camera sends its data in this order:
channel blue 0,Gray scale Channel 0,channel red 0, Gray scale Channel 1,channel blue 2, Gray scale Channel 3


## Functionalities
The module should be able to control the following things:
- Image quality
- Image size
- Day night indicator

and its output should be as followed:
- Digital image from the current view

## Required Hardware
* OV7670 (kiet)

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
the OV7670 class has also been made what can capture one line of pixels and put it in an array but there was some trouble reading the senor data from the camera. the clocks from the camera are not working fine. The clock signal are connected to an oscilloscope but the didn`t apear i clear signal. there was only noise. also with cout on the arduino due the signals didn`t change.
![](https://imgur.com/RgPRg6N.png)
![](https://imgur.com/Ij4e2hh.png)
![](https://i.imgur.com/ekEUuWQ.png)

## Sprint4(team 5)
This sprint we worked on writing the hardware interface for the OV7670. Due to some issues with the hardware we could not get a working product. The problem was that we could not get a signal from the PCLK pin. This pin determins when the individual data pins could be read, therfore it is not possible to read data from those pins. It is not possible to read a image from the sensor. ![Signal Timing](http://2.bp.blogspot.com/-K-OIuy-inUU/UA2gp3SYgYI/AAAAAAAAAPg/Gure3RWI8G4/s320/href.png)

This sprint we had some discussions with other teams that worked on other modules that can use a input image. They pointed out that they could not use a camera connected to the arduino and would rather have a cammera connected to the Raspberry Pi. This in combination with the OV7670 being a sensor that is dificult to use leads to our advice to use the Raspberry Pi camera module for the implementation of the camera module. 

We did some research to the Raspberry Pi camera module. This module can be used in combination with opencv that the some other modules are using. This would lead to a camera module that is easier for the other modules to use than the OV7670. The Raspberry Pi camera module also has a higher quality the OV7670. The downside is that the price of the Raspberry Pi camera module is a lot higher then that of the OV7670. But we would suggest to use the Raspberry pi module for the implementation of this module.

## Sprint5(team 6)
With the knowledge of the previous team (team5) we figured out that the OV7670 required a hardware interrupt to be functional. The register REG_PIOC_PDSR is responsible for the IO of the xCLK pin that is connected to the camera. The pin will provide a 12bit value which is stored insides this register. The first 4 bits are used as a status indicator (image has been taken, corrupt image, etc..). For some reason it is not possible to read the first 4 bits out of the register. This causes the output result to the default of (ASCII 129). See end result:
![fail 1](https://user-images.githubusercontent.com/22615455/41534426-d73e32ca-72fe-11e8-806a-11a9ac4c4c17.jpeg)

You also need a hardware interrupt on the falling edge of the pxCLK to ensure the VSYNC task does not intervene with the buffer write task of the camera. `HWLIB` does not provide the functionality of a hardware interrupt.

We also tested the register to see if we are not experiencing an hardware failure. We used a register/hardware test from a [webblog](http://privateblog.info/chtenie-registrov-arduino-due-i-ov7670/). The results are as followed: 
![fail2](https://user-images.githubusercontent.com/22615455/41534463-f012abc8-72fe-11e8-9d2c-f6e1ad5bc68e.jpeg)
     
As you can see from the results, the registers on the OV7670 can not be addressed which means the camera is likely broken. This can be because of the high clock frequency of 10Mhz which was required by the datasheet, but discouraged by multiple sources on arduino and mbed forums.  

## Sprint6 (Team 6)
Due to hardware failures in sprint 5 we decided to switch over to the Raspberry Noir Pi camera. This is a digital camera which connects to the CSI Camera Port. By using the standalone raspivid/raspistill library you are able to capture video frames or images. This is done in the form of a terminal command. To ensure the library works we first made a python mock class which runs commandos hard coded.  

After we managed to make it work, we decided to port it over to C++. We encountered some unexpected difficulties with setting up the makefile. To ensure we do not have to manually create object files we decided to scrap our previous custom makefile and opt for a general one. When the makefile difficulties were set, the rest of the porting process went smoothly. 

In the previous python code, you were not able to apply the recorded fps to the h264 file which was generated. To do this we used a library called [MP4Box](https://gpac.wp.imt.fr/mp4box/) made by [GPAC](https://gpac.wp.imt.fr/). To use the ported C++ correctly you need to go through the installation process:

**install gpac**
* `cd /home/pi/{direction of R2D2 folder}`
* `sudo apt-get install subversion`
* `svn co https://svn.code.sf.net/p/gpac/code/trunk/gpac gpac`

**Configure MP4Box**
* `cd gpac`
* `./configure --disable-opengl --use-js=no --use-ft=no --use-jpeg=no --use-png=no --use-faad=no --use-mad=no --use-xvid=no --use-ffmpeg=no --use-ogg=no --use-vorbis=no --use-theora=no --use-openjpeg=no`
* `make`
* `make install`
* `cp bin/gcc/libgpac.so /usr/lib`
 
**Check if MP4Box is installed correctly**
* `MP4Box -version`

# Research Summary
To aid this module, research was done in the form of a research paper. In it we translated this module into two questions. The questions are as followed: "What characteristics of images are suited for recognising objects of 1dm3 within a 10 meter distance" and "What characteristics of images are suited for object recognition and prediction of fist-sized objects within a 10 meter distance?". 

To answer these questions we researched a variety of camera sensors to find out what characteristics one should watch out for before working on the camera module, as it's closer towards hardware interfacing than software. Along with researching what is required from the hardware output when it is used as input for future usage in object recognition.
The biggest difference would be CSI and CPI, but there were no CPI modules within our selection of camera sensors. What did stand out was the flexibility of the cameras. Flexibility turned out to be quite important for certain applications and uses of said camera, thus the advice is based around this.

All of the camera modules researched in our scope returned bit arrays back and all of them were capable of RGB or YUV(an older PAL format, which can be converted to RGB) color modes.
## Advice
Following the advice, a newer CSI camera sensor would be recommended. the OV5640 sensor in our case. It is highly flexible in terms of quality control and framerate. A cheaper alternative would be the OV7670 which has a set frame rate and quality output that would suffice for most standard applications. It is also recommended to start within the default parameters of video, which is 30fps or 60fps and a decent quality (720p for 30fps, VGA for 60fps) and to build around the subject/context you're trying to record.
There were unfortunately no specific day/night functionality within the cameras based on the research.

source:
http://embeddedprogrammer.blogspot.nl/2012/07/hacking-ov7670-camera-module-sccb-cheat.html