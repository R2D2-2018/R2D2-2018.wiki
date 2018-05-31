* [Module details (Trello)](https://trello.com/c/imESW3Tx/83-distance)
* [SCRUM-board (Trello)](https://trello.com/b/8AmqBBgd/distance)
* [Documents (Google Drive)](https://drive.google.com/open?id=15Hq-cBu5QKjwJ1aAEYhN4dhJd7eS9TYm)

# Module: Distance
## Description
This module measures distance to an object. Using a sender to send a signal and a receiver to pickup the signal to measure the distance

## Class diagram
[Classdiagram](https://drive.google.com/open?id=15Hq-cBu5QKjwJ1aAEYhN4dhJd7eS9TYm)

![](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Class%20diagram%20distance#R7VlRb%2BI4EP41SHcPVImTAHkssL07qZWqZaXbfapMbIhvHRs5psD%2B%2BhsnNiEk2aY90N1JINRmxuPBnu%2BbGWMGwSzb%2F6bwJn2ShPIB8sh%2BEMwHCPloguCf0RxKTYTiUrFWjFijSrFgP6hVela7ZYTmNUMtJddsU1cmUgia6JoOKyV3dbOV5PVP3eA1bSgWCeZN7Z%2BM6LTUTtC40v9O2Tp1n%2ByP7P4y7IztTvIUE7k7UQWfBsFMSanLp2w%2Fo9wEz8WlnPfQMXpcmKJC95mAJjGJSThaxquEjPxoGJUeXjHf2s1yRrB6yZhgdsn64OKQ71jGsQBpupJCL%2ByIDzLmbC3gOYGFUAWKV6o0gxDe2wEtN6BNUsbJIz7IrVlurnHy3UnTVCr2A9xibn3CsNKWDWhUs1iYmaD2QKtoDjbPLgb%2BmeoJ72uGjzjXVpFIzvEmZ8vjNjKs1kxMpdYys0Zu0w%2BM85nkUhWxCFbFC8Y5XlI%2BheWsldwK4kyELON0MsupYAcnjrziBXqLBMSN7jvh9Y%2BkgWyjMqNaHcDETghcxthE88dW3lW0PXIxrVHWKrFNlfXRd8UmeLCE6kmuUYNcQxA%2Ff4U%2Fg%2BDeLGHH2dI8BveA9Zrq8nnDxAsTDfpBXHRBCyW%2F07fj7CjJ6Up3EjLf4ISJ9WNhMw8rzWcbHKOSMHfFi7xNGSFUGDJJjTUumWPQ20gmdBG8aApvCOfMu4sGESx8BrJfyfA25gpIIGAvmBXYUqDljhpq9iNCeyY3mWGZgEb9iIDQFXgwbvCggS1nBWYltq7I%2Bh8CNgOIOK2Q%2FGKAng%2F9BtpBE%2B2gBdkiwZ9lzjSTxr8qbc8Q%2FzdADSf9QJ1cAdNJC6ZT06upXlCRSzWHIP7y68AQz5QlEwE7PmdQ2UVCz0ZPHm%2BJfzGORD0TPwqvQJK4QRKAy5wPbieL%2F9vJIqyfLIIQNXjlj1p4NbrGwcL3bx3lg9Uifu8xoRXVa3QUH3W3lCdKGBamYdxaw8XADsJ%2BYDtS%2FBO0fY%2FSYBxGMY7icTiKh80M3kJNfrFf4U1e3HpEjx6xqusfitdlSv5ZxUde3I8uwQVOEg26BLeC3xPT1kT7LxT8xsqa1wMNTKkg9%2BYCDyRoAJkU5EvKTKmFAZMSNr4guUw1tTnVmctiiIs6fDVmUGit%2BM3OKj%2BNksbl31mGwIrkViW0o8ja0LgLjPcU4raoK8qxZq%2F1NbXF3bp7NhyqsvboxxX5ydkBrNyLnXV6VXjmKEBvOCo33HBU0OC4xzZmyOVf5pYWeUVanCLfSZXxyYYtrdpZIje0Tg%2B%2FRg84Y9TpsWe6ZIfnO%2FmblSMrP1PFYDOmr1iyWUr5NUIV%2FLoepfrm9TUodc6E8IOUQpM3HH2YUiBaVvWsPc3riz9EwreEdp0wT0hTdPLOY968z3nk2GA6vuOdtvjOsm%2FPSnYlg%2BPX%2Bp%2B2g3E7baznoXeHYncV4FrERUg09IOa1yG6i%2Bo%2B5GqV0%2FfjXv14UppXP0EFn%2F4G)

## Set up
- Connect the RX pin of the sensor to the TX1 pin of the arduino.
- Connect the TX pin of the sensor to the RX1 pin of the arduino.
- Connect the power pin of the sensor to the 5v of the arduino.
- Connect the ground pin of the sensor to the ground of the arduino.
[pin layout of the sensor](http://statics3.seeedstudio.com/assets/file/bazaar/product/LiDAR_TF_mini_Datasheet.docx)

## Functionalities
* Returns distance in CM
* Filter distance values by getting a median

## Required Hardware
* TF Mini LiDAR (one is owned from Ruben)
* Arduino Due

# Development Log
## Sprint 1 and 2
We have worked on the structure and layout of our classes, this resulted in three seperate classes (UARTprotocol, LiDAR and Filter). Which functionality each class provides, has been defined below.

### UARTprotocol
The UARTprotocol class has functionalities to work with the UART protocol. The class will contain functions to recognize the startbyte, the data containing the distance to the object, a paritybyte and a stopbyte. Right now it only contains the recongnize startbyte and a readByte function.
### LiDAR
The LiDAR class right now has functions that uses the UARTprotocol class to return the distance in centimers. This is not fully functional yet and for now just waits for the start byte and returns the data package. This function in the future will just return the cm values and have options for the extra bytes. In following sprints we would like to see more measurement scales like inches.
### Filter
The Filter class has only one function at the moment. This function will take the median value of a couple of measurements to filter out any wrong measurements. In following sprints we would like to implement more complex filters like the Kalman algorithm.

## Sprint 3
In this sprint we wanted to get more functionality out of the empty functions in the Lidar class. But because of a dission the board we had to implement a class/lib made by an other project member. So this was our pre priority of this sprint. Here are the points we worked on this sprint:
- We stopped working on our own UARTprotocol class and removed it entirely.
- We are now using the [Hardware UART library](https://github.com/R2D2-2018/R2D2-2018/wiki/Hardware-UART-lib) created by Wiebe. 
- We can now properly detect the two start bytes. (0x59)
- We can now get a distance value in centimers.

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