* [Module details (Trello)](https://trello.com/c/imESW3Tx/83-distance)
* [SCRUM-board (Trello)](https://trello.com/b/8AmqBBgd/distance)
* [Documents (Google Drive)](https://drive.google.com/open?id=15Hq-cBu5QKjwJ1aAEYhN4dhJd7eS9TYm)

# Module: Distance
## Description
This module measures distance to an object. Using a sender to send a signal and a receiver to pickup the signal to measure the distance

## Class diagram
[Classdiagram](https://drive.google.com/open?id=15Hq-cBu5QKjwJ1aAEYhN4dhJd7eS9TYm)
![](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Class%20diagram%20distance#R7Vlbb%2BI4FP41SLsPoDhOUvLIZTo7UitVMKvpPq1MYsAax44cU2B%2B%2FR4nDiQkXBaVzowEQm38%2Bfh2vu8cG6eDR8nmsyLp8lnGlHdcJ9508Ljjusjtu%2FDPINsC8d2wABaKxdZoD0zZD2pBx6IrFtOsZqil5JqldTCSQtBI1zCilFzXzeaS10dNyYI2gGlEeBP9xmK9LNC%2B%2B7DH%2F6JssSxHRoFdX0JKY7uSbEliua5A%2BFMHj5SUunhKNiPKjfNKvxTtHo%2FU7iamqNCXNHD7YRzGXjAL51EcIL9re3gjfGUX%2B%2Fdg8jVVUstIcjtpvS09ka1ZwomA0nAuhZ7aGgRlwtlCwHMEU6EKgDeqNAMnDmyFlimg0ZLx%2BIls5cpMONMk%2Bl6Whkup2A%2FolnDbJ1QrbfXgBjWLqWkJsAOoohnYvJReQAfQM9nUDJ9Ipi0Aa%2BQkzdhst4yEqAUTQ6m1TKxRuehHxvlIcqlyX%2BB5%2FoF6TmaUD2E6CyVXIi5NhCz8VGlVQrCCSkdO%2FgHccgF%2Bo5ujBKOdbCDeqEyoVlswsQ0wxj2%2FaGSDDflWe%2Bu9dFFgsWVVtiVIbLgsdr3vBpxAeBGxAG%2FtRkSOUxsPP7jN8VDLeEBobTjCQTeCaDo0XsyqOoaHymL3UK7uC5XuNpTeheLkFf508MDMbc3ZzDziAchuQXXxnDLxLxONSACKdK5QJb%2FT85SX0cHpXB%2BNjSwlEROLp9xm7O2RifWagSS0nfM8iSxZHFNhdC010aQQsRFSKpnQuVv9IXzB%2BSMHZOHDxEdQRvsyfI25Aj0KWAthucwoRMiamii5TJPtaaUp0m2d%2BXOKPFRIVZA1afwfHeCGDhrccpZzVnBbZnx0FbEJUMTpnsmvhuhxFzXYxk22cQuzea55kRnTTJr%2BVWF7wPjPINVvCfs2Uvs34NRr4XRoopuSeLjV9I8%2FO0ZLGBVZ1lR9I0w%2FSjU1O8wRky%2FZqVrT9wtVTG%2FPjSDTEwO0Vt5zzbvJMrh093NO7H5XC9NvCPPpy3gwSZhg97PV73a2Ctz6SQeF6DJthbeQVnA%2Fz3xcjvF%2F3fPMw%2F08cxNSf%2BZ5pt92nvlM9ZhB1hZRfly4x%2B%2B7UX3pGQHfIo%2BHDa5hLzS7%2FP188JufD1pvQtp0deri5WpdoebV3n1juCxbhO%2By299iY0DNW6zipyRsDs80ZkTct4Z3JRt7H3e0w57X9zDuYxrOYkpaL%2Bcz2qCXinhgXnJASaa5jwGxiRv0gocxyZY0tpG91EmZ4c%2FkziOJEjyptq%2Bmi57joBL4x9DZQ35QAuZqBDxgdqOcZ7ph%2BrXyXDTAGNnyoX2xTBo33swcZGNwhVypiB5h19JS%2FgA6fnt0NKt3nZ7jO0Ets3dPpABFOdHsrT7tE1fqLyYA9sPtfiyWAjzcHIrl2lbVVz0HHXn%2BmY4Kn5zoqDSU83lGazZX3Mc3xN3MZL%2BCuEuV9rwQVZQKWn9wb6vU%2FjkVIh%2FjGqPlZnADFXr9A%2FG4V6owCPsHZ6KPVCEU9%2B9WC%2FP9G2r86T8%3D)

## Set up
- Connect the RX pin of the sensor to the TX1 pin of the arduino.
- Connect the TX pin of the sensor to the RX1 pin of the arduino.
- Connect the power pin of the sensor to the 5v of the arduino.
- Connect the ground pin of the sensor to the ground of the arduino.
[pin layout of the sensor](https://www.google.nl/search?q=tf+mini+lidar+datasheet&oq=tf&aqs=chrome.0.35i39j69i57j69i59j0l3.27330j0j7&sourceid=chrome&ie=UTF-8)

## Functionalities
* Returns distance in CM
* Filter distance values by getting a median

## Required Hardware
* TF Mini LiDAR (one is owned from Ruben)
* Arduino Due

# Development Log
## Sprint 1
We have worked on the structure and layout of our classes, this resulted in three seperate classes (UARTprotocol, LiDAR and Filter). Which functionality each class provides, has been defined below.

### UARTprotocol
The UARTprotocol class has functionalities to work with the UART protocol. The class will contain functions to recognize the startbyte, the data containing the distance to the object, a paritybyte and a stopbyte. Right now it only contains the recongnize startbyte and a readByte function.
### LiDAR
The LiDAR class right now has functions that uses the UARTprotocol class to return the distance in centimers. This is not fully functional yet and for now just waits for the start byte and returns the data package. This function in the future will just return the cm values and have options for the extra bytes. In following sprints we would like to see more measurement scales like inches.
### Filter
The Filter class has only one function at the moment. This function will take the median value of a couple of measurements to filter out any wrong measurements. In following sprints we would like to implement more complex filters like the Kalman algorithm.

## Sprint 2
In this sprint we wanted to get more functionality out of the empty functions in the Lidar class. But a dission of the board ment we had to implement a class/lib made by an other project member. So this was our pre priority of this sprint. Here are the points we worked on this sprint:
- We stopped working on our own UARTprotocol class and removed it entirely.
- We are now using the [Hardware UART library](https://github.com/R2D2-2018/R2D2-2018/wiki/Hardware-UART-lib) created by Wiebe. 
- We can now properly detect the two start bytes. (0x59)
- We can now get a distance value in centimers.
- We also made a second brance todo some testing with other registers.

## Useful links
* http://www.circuitbasics.com/basics-uart-communication/
* https://www.google.nl/search?q=tf+mini+lidar+datasheet&oq=tf&aqs=chrome.0.35i39j69i57j69i59j0l3.27330j0j7&sourceid=chrome&ie=UTF-8

# Research Summary

In this subquestion we looked at the different methods that are used to measure distance in the domain which is relevant for the purpose of this project. The domain is defined as follows: "Using the given method, it needs to be possible to accurately measure distance between the measuring sensor itself and a foreign object that is within a range of one centimeter and ten meters away from the sensor. In this definition, the word accurately refers to a maximal error margin of 1 centimeter."
 We found that there are 2 main groups of distance measuring methods: active and passive. Active methods (also called rangefinders) emit a wave with a certain wavelength, and calculate the distance upon the arrival of the reflection of the wave. One of the most basic example of that is the so-called time of flight method. The distance is simply calculated based on the time that it takes to the emitted wave to be reflected off of the object, and return to the sensor. The advantages of time of flight based methods are the ease of implementation and the relative low sensor costs. However, these sensors are often unreliable, and usually have a limited range.
The second type of active method was triangulation. The distance is calculated based on the point where the reflected wave lands on the sensor. Sadly, this method is extremely surface dependent, and therefore unreliable.
The second category of distance measurement methods is passive methods. There is nothing being emitted, we only rely on environmental signals, usually light. Therefore these methods are often called vision based techniques. The first method we looked at is conoscopic holography, which is, even though being surprisingly accurate, advised against because its hardware needs, and the difficulty of implementation. It is also possible to determine distance to a given object based on one or more images of a camera. Using a single camera, there are two options: match moving, or the use of reference objects. Matchmoving is highly dependent of the footage, and therefore unreliable. It is also extremely hard to do it in real time. Using reference objects can be useful if the robot always stays in a prepared environment. However, if we want to allow the robot to freely move around, this method cannot be used. 
The last method we looked at is called stereoscopic imaging. This is done by a stereoscopic camera, that has two sensors next to each other. Based on the differences of the two images, the distance to anything in the image can be calculated. This method is accurate and not too hard to implement, and therefore is our recommendation. Further advantages are that the camera could be used for other tasks as well, such as obstacle detection, object recognition or mapping, so there is no extra sensor required only for measuring distance, and the fact that the camera is already in the possession of the board, so there are no extra costs on that. A possible drawback could be that the method is computationally too heavy for an embedded system, but using the by the board provided GPU this should not be a problem.
For more detail about the method, see: http://dsc.ijs.si/files/papers/s101%20mrovlje.pdf