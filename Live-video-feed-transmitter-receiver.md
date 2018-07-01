Trello link: https://trello.com/c/ZH084nOr/94-live-video-feed-transmitter-and-receiver-module

## Description
The live video feed module is a cross-platform module used for the transmission and reception of live video data. This module uses the output image of any camera, encodes this image into a bitstream and transmits the bitstream to an external device. Once the bitstream arrives at the external device, the data will be decoded and displayed.

No hardware needed for this module. No special software expect for the standard build environment not needed.
## Functionality
Functionalities:  
- Encoding of the output image of any camera into a bitstream.
- Live transmission of a bitstream.
- Live reception of a bitstream.
- Decoding of a bitstream back into an image.
- Display of the live video feed.

### Suggestions:
- H.264 for the encoding and decoding of image frames. A very common codec capable of reducing the size of the video feed data by up to 50%.
- Sockets with UDP multicast for the transmission and reception of the live video feed. Using UDP multicast enables transmission to multiple devices simultaneously.


### Target functionality
This module should take a video signal, encodes it, sends it, receives it, decodes it and then shows it on a different device.
Commands:

```Socket::Socket(domain: const int, type: const int, protocol: const int)```
Constructor for making a socket.

```Socket::attach(port: const int): void```
Function to bind a port number to a socket.

```Socket::attach(address: string, port: const int): void```
Function to bind a port number and destination ip address.

```Socket::send(data: const char): void```
Function to send a data array over a UDP socket.

```Socket::receive(data: char, max_size: size_t): int```
Function to receive incoming data and write it in an array.

```Socket::terminate(): void```
Terminate an active socket.

```Socket::~Socket(): void```
Terminate an active socket and destruct the object.

```UDP::UDP(port: const int): void```
Construct an UDP socket.

```UDP::UDP(address: string, port: const int): void```
Construct an UDP socket for a client.

```UDP::getPort(): int```
Get the configured port number.

```UDP::getAddress(): string```
Get the configured ip address.

```UDP::close(): void```
Close an active socket.

```UDPClient::UDPClient(address: const string port: const int): void```
Construction of an UDP client.

```UDPClient::send(data: const char): void```
Function to send a data array over a UDP socket.

```UDPServer::UDPServer(port: const int): void```
Construction of an UDP server.

```UDPServer::receive(data: char, max_size: size_t): int```
Function to receive incoming data and write it in an array.

```encode(imageBuffer: ImageBuffer): bitstream```
Encodes an image.

```decode(encodedImage: bitstream): image```
Decodes a bitstream to a image.

```display(imageBuffer: ImageBuffer): void```
Displays a video stream.

### Current functionality
Everything network related should be working on a Windows and Linux system.

```Socket::Socket(domain: const int, type: const int, protocol: const int)```
Constructor for making a socket. (stub)

```Socket::attach(port: const int): void```
Function to bind a port number to a socket. (stub)

```Socket::attach(address: string, port: const int): void```
Function to bind a port number and destination ip address. (stub)

```Socket::send(data: const char): void```
Function to send a data array over a UDP socket. (stub)

```Socket::receive(data: char, max_size: size_t): int```
Function to receive incoming data and write it in an array. (stub)

```Socket::terminate(): void```
To terminate an active socket. (stub)

```Socket::~Socket(): void```
To terminate an active socket and destruct the object. (stub)

```UDP::UDP(port: const int): void```
Construction of an UDP socket. (stub)

```UDP::UDP(address: string, port: const int): void```
Construction of an UDP socket for a client. (stub)

```UDP::getPort(): int```
To get the configured port number. (stub)

```UDP::getAddress(): string```
To get the configured ip address. (stub)

```UDP::close(): void```
to close an active socket. (stub)

```UDPClient::UDPClient(address: const string port: const int): void```
Construction of an UDP client. (stub)

```UDPClient::send(data: const char): void```
Function to send a data array over a UDP socket. (stub)

```UDPServer::UDPServer(port: const int): void```
Construction of an UDP server. (stub)

```UDPServer::receive(data: char, max_size: size_t): int```
Function to receive incoming data and write it in an array. (stub)

## Required Harddware
No specific hardware is needed for this module.

## Software dependencies
The PC version of the standard build environment should be enough to run this module.

## Class Diagram
![class-diagram](https://i.imgur.com/n8cTTtb.png)

## Tests
On travis all tests pass as can be seen on [Travis](https://travis-ci.org/R2D2-2018/LIVE_VIDEO_FEED).
![](https://screenshotscdn.firefoxusercontent.com/images/1ec418ce-77c8-4bf9-b35d-c8b465528b54.png)

There are a few unit tests that are run. They test the UDP server and client implementation. They check if the port and ip adress are correctly set. Also a string is send from a client to a server and checked if received correctly.  

## Development Log
### Sprint 7
This sprint was used to made all documentation according to the standards. This meant a lot of work on the wiki and some smaller changes to the code to fix issues in the pull request to the master branch. In the code some doxygen needed updates or was missing. Also casts were c-style which are now updated to c++ casts. 

The wiki needed a lot of work. Fist reordering and also some things were missing or not up-to-date. The class diagram was remade to be in accordance with the code. The required hardware and software were added, tests were described and the current and desired functions were described. 

### Sprint 6
A lot has happened this sprint. The entire UDP implementation has been added. The code runs on both, Linux and Windows systems. First things first. The class diagram has been updated. The UDPServer and UDPClient had a lot of things in common so they now inherit most of their functions form the UDP superclass. As mentioned in sprint five the module has been split into two parts. As such the class diagram also has been split into two packages which can be seen below.
![](http://vandersluisonline.com/1/Networking.png)

![](http://vandersluisonline.com/1/Encode%20Decode.png)

Unfortunately nothing much has happened with the codec implementation. Implementing the sockets has a higher priority and to make this work on both platforms a lot of R&D was needed. 

There have been several problems on the way to implementing cross platform sockets. At first there was an Linux implementation. But Linux uses different headers than Windows. Windows also needs a .lib file that has to be linked. Linking this file can be done with cmake. The problem is cmake only needs to link this file when compiling on a windows machine. Since the build environment uses a fairly new version of cmake all the common solutions online didn't work as these methods were deprecated. The new way to ask cmake which os it's running on is with the following statement: `${CMAKE_SYSTEM_NAME` Unfortunately while testing this it never detected Windows. Turns out this statement always says it's running on a "Generic" system. This is because the build environment overwrites this to always report "generic". To solve this the line `set(CMAKE_SYSTEM_NAME Generic)` in the file "Build-environment/toolchain/compilers/host-gcc.cmake" has been removed.

An other problem that took way to much time to solve was an "definition doesn't define anything" error in one of the files included from winsock2.h. Turns out winsock2.h used the same header defines as our socket.h. The header has been renamed and now it compiles without problems.

### Sprint 5
This sprint was more of a information gathering sprint. There was a lot of talking with the previous owner because there was a lot of confusion. After these meetings it became clear what the real purpose of this module is. Get an image, encode the image and send it over a UDP socket. Then decode the image again and show is on a screen. The module has been split into two separate parts. There is a networking part and a codec part. After some research it became clear the class diagram wasn't really optimal. The first priority will be creating an UDP network between a client and a server. Because this module run on both, a Linux operating system and a Windows operating system it will be necessary to research how to use sockets on both systems. 

### Sprint 4
*Due to the problems with this module, slice 1 started in sprint 4.

After the meeting with the board on Monday, we started updating the documentation of this module.

We've done research on network programming. From the research we've concluded that UDP multicast can best be used for the live video feed due to the ability to easily send to one or multiple clients at once.

We've updated the description of the Wiki and Trello card, created the first slice, an initial set-up, an early version class diagram and implemented some dummy classes and methods. Due to time constraints we've not been able to finish this slice.

![Class diagram LVF unfinished](https://lh3.googleusercontent.com/DkFpKRlO79kdHCNYOsfrXc_9w-IGbKFkVz4N7kWPkZY77y_g3BKZLvF5h4LDYXOgwXEs1BTNPFk6W0fjjh-Y=w1920-h947-rw)

The class diagram and the idea behind it can also be found [here](https://trello.com/c/pZk8NYM2).

### Sprint 3

This sprint, we've met up with the teams who are working on the camera and object recognition modules. We've also researched the H.264 codec and live video streaming communication methods. The link to the sources can be found [here](https://drive.google.com/drive/folders/1sF20J_wnrPw6LLUvygpEjxjOaRXSXyPb?usp=sharing). 

We met up to talk about the compatibility between our modules. This was deemed necessary because the camera module was being developed for the Arduino, which doesn't have the hardware to support live video streaming. We were also approached by object recognition due to some confusion, this was resolved after contact with the board.

After the contact with the board, we've also decided to have a meeting to discuss the functionality and goal of the LVF module.

### Sprint 2

Not much has been done this sprint due to problems with the build environment and the confusing description of this module. During this sprint we've done more research on live video streaming techniques and implementations and we've discussed problems with the module and its description. 

We've also decided that base64 is rather ineffective for live video streaming due to the way the codec works. After doing some research on video streaming codecs we've decided to go for H.264. OpenCV can be used to implement this codec, although changes have to be made because OpenCV does not support live video streaming.


### Sprint 1

We've created the repository and started working on a base64 class. This class is used for encoding and decoding with the base64 codec. The class also has support for padding, this can be turned on or off in the settings. The way base64 works is by turning 3 bytes into 4. Below is an example of encoding the string "Man". Binary value of 6 bits is compared to the base64 LUT which contains the encoded chars.

<table>
<thead>
  <tr>
    <th colspan="8">M</th>
    <th colspan="8">a</th> 
    <th colspan="8">n</th>
  </tr>
</thead>
<tbody>
  <tr>
<td>0</td><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td>
</tr>
<tr>
<td colspan="6" align="center">T</td>
<td colspan="6" align="center">W</td>
<td colspan="6" align="center">F</td>
<td colspan="6" align="center">u</td>
</tr>
</tbody>
</table>

Decoding is usually done by converting the 4 bytes back into 3.

More information can be found [here](https://en.wikipedia.org/wiki/Base64).


# Research Summary
The chart below shows all gathered data for face recognition tested on different bit rates. It can been seen that the average performance is best at 1000 kbps and slightly decreases at 3000 and 7000 kbps. This is because of deficiencies in the face recognition algorithm that tests the performance.
A wall can been seen between 250 and 1000 kbps. This is the barrier where the video quality becomes unstable and false recognitions occur.

##### Average Performance and False Positive Rate per Bit Rate  
![Chart](img/average-performance-and-false-positive-rate-per-bit-rate-chart.png)

Between 3000 and 7000 kbps the false positive rate does not change much, which means that with some tuning 3000 kbps would be fit for most applications. At 1000 kbps most faces are still being recognized, but only a few false positives are detected. If the application can resist false positives, 1000 kbps would still be sufficient. It is possible to go lower but that would mean information has to be dropped in other ways, like reducing frames per second or by turning the source video grayscale.

In this research it was not explicitly researched what the minimum bit rate should be for humans to have a good user experience, due to an internal issue during the research. This research only included experiments that tested the ability for vision to be applied to particular bit rates.
It can be derived from the vision related experiments what the minimum bit rate should be for humans. It is safe to say that if the video bit rates are compliant with the ones concluded from the vision experiment that the video footage is sufficient for 1080p.

It is unclear whether this module requires the data communication to be wireless. However it is definitely possible for many embedded Wi-Fi modules since this research also tested the transmission rate for ESP32’s. The average data transfer rates measured in a practical environment are 1.33 Mbps for Wi-Fi. It is likely that platforms like the Raspberry Pi 3, with very optimized Wi-Fi driver software are able to achieve more bytes per second.

Be aware that the hardware used for this module has to support hardware accelerated encoding and decoding of video. If hardware acceleration is not available live streaming becomes a really beefy task for the CPU.
