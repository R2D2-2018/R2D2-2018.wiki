## Description

This module measures the distance to an object. The module supports the use of distance sensors HCSR04 (ultrasonic) and TF Mini LiDAR to measure distance.

## Functionality

* Return the distance to an object in centimetres;
* Choose between the two distance sensors (ultrasonic and lidar);
* Filter measurements with a median, FIR or averaging filter.

## Required Hardware

* TF Mini LiDAR sensor;
* HC-SR04 Ultrasonic Distance sensor;
* Arduino Due board.

### Pin Layout Diagram

![Hardware Layout](https://camo.githubusercontent.com/d68c65d71d27ebb52f1b753669a64a8a1fa41773/68747470733a2f2f707265766965772e6962622e636f2f6933456963642f53637265656e73686f745f312e706e67)

## Software dependencies

The software has some dependencies, which are all included in the R2D2 build environment [found here](https://github.com/R2D2-2018/Build-environment). Below a list of the various dependencies.

* For most hardware operations the hardware library 'hwlib' by Wouter van Ooijen is used ([found here](https://github.com/wovo/hwlib)).
* The C/C++/assembler built environment for micro-controllers 'BMPTK' is used in the build environment ([found here](https://github.com/wovo/bmptk)).
* The LIDARmini class makes use of the UARTLib library by Wiebe ([found here](https://github.com/R2D2-2018/UART_LIB)).

### Install and user Guide

Since the UARTLib is included in the default R2D2 build environment, the [development workflow guidelines](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) can easily be followed to get started with this module.

## Class Diagram

![Distance Class Diagram](img/Class_diagram_distance.png)

| Element       | Description   |
| :-----------: |---------------|
| Distance class | This is the highest-level class in our module. This class contains an instance of the HCSR04 and LIDARmini boundary classes, instances of the Average, FIR and Median filters and keeps an instance of the CyclicQueue in memory. |
| HCSR04 class | Boundary class for the HCSR04 sensor. It contains the information needed for connecting a HCSR04 sensor, namely the pin_in and pin_out. Furthermore, it also contains a function `getDistance(): int` which returns the distance read from the sensor. |
| LIDARmini class | Boundary class for the LIDARmini sensor. It relies on the UARTLib made by @wiebevanbreukelen for communication and contains the functions `getDistance(): int` and `getStrength(): int`, allowing us to read out the sensor's distance and the 'strength' at which this distance was measured. |
| CyclicQueue class | Container class for old sensor values. This container class contains a C-style array, which is cyclic in such a way that reaching the memory address `n+1` will loop back to memory address `0`. The class itself keeps track of the `head` and `tail`-pointers at all time, allowing us to utilise it as a queue whilst simultaneously yielding stack-like capabilities. As such, the class can do `enqueue(const T &value)`, `dequeue() : T` but also `pop() : T` to pop the latest element. |
| Filter class | Base class containing a virtual `get(Cyclic-queue values) : int`-function. This function will be overridden by any derived Filter class. The Cyclic-queue in the parameter should contain the newest raw value as well as older values to filter with. |
| Average class | Derived Filter class containing functionality to calculate an average. All the values in the Cyclic-queue are added up and divided by the total amount of values. In doing so the function `get(Cyclic-queue values) : int` returns the average value of the values given in Cyclic-queue. |
| FIR class | Derived Filter class containing functionality to calculate a filtered value based on a kernel. By calling the FIR class with a template containing a kernel (e.g. `FIR<-1, 2, -1>`), we can now apply said FIR filter on a Cyclic-queue. There is no functionality to check whether or not the amount of integers in the kernel exceeds the amount of values in the Cyclic-queue so this could be a source for undefined behaviour. |
| Median class | Derived Filter class containing functionality to calculate a median. All the values in the Cyclic-queue are sorted and the value in the middle (or in the case of an even amount of values, the average of the two middle values) is selected as the median filtered value. |

## Tests

### Unit tests

Unit tests are included and can be viewed [here](https://github.com/R2D2-2018/DISTANCE/tree/master/test). The tests on the master branch have succeeded.

### Monkey tests

We have done a few small tests with the HC-SR04 Distance sensor. View the images below for the results.
It's easy to note that the actual readings come in pretty late. This is due to the used average filter. For the 200cm distance a deviation up to 10cm can be read.

**Testing on a 10cm distance:**
[[img/distance-ultrasonic-10cm.png]]

**Testing on a 20cm distance:**
[[img/distance-ultrasonic-20cm.jpg]]

**Testing close-range on variable distance:**
[[img/distance-ultrasonic-close-range.gif]]

**Testing on a 200cm distance:**
[[img/distance-ultrasonic-200cm.gif]]

## Development Log

### Sprint 6

I created an average class, derived from the Filter class, to calculate an average given a set of values. I also created an FIR class (derived from Filter) which, given a kernel and a set of values, will apply said kernel to the values and return a filtered value. The Filter class is now being used by getDistance() so regardless of which filter is used, we can call filter.get(). Something we stumbled upon is the problem of how and where to store our previous values. I chose to create a Cyclic-queue container class which contains a C-style array which loops around on itself. Enqueueing a new value while the queue is full will result in the first added value being overridden. This Cyclic-queue also yields the capability to pop the last added value from the queue, effectively making it a half-stack. The reason for creating this functionality is that we must have the possibility to add a raw value to the list of filtered values, calculate a new filtered value using that, pop the raw value back out and add the filtered value in. In this manner we can utilise memory very efficiently while not being constrained by the functionalities of std::queue or std::stack.

### Sprint 5

We refactored the Distance and Filter classes to allow easier interfacing with either of them. Any filter used in this module will now inherit the Filter interface class, which contains the function get(int *values, int size) : int. By entering an array of integers of arbitrary length into the parameter of this function, the program will return a 'filtered' integer value. The functionality for a Median filter was already implemented in a previous sprint, so I refactored this function to fit the current class design as well. The Kalman filter class only contains dummy functionality, as it simply returns the first element from the array given in the parameter. We plan on researching the possibilities for implementing this filter in the next sprint. The Distance class has also been refactored, giving us a getDistance(): Integer function from which to get the measured distance. Furthermore, some new functions have been declared (namely setSensor(Sensor: Auto | Lidar | Ultrasonic), setUnit(Unit: cm | inch) & setFilter(Filter: Median | Kalman, Size: Integer). These functions change the behaviour of the Distance class and the way in which getDistance calculates its values. One issue we stumbled upon was that testing was seemingly impossible in Travis, given the fact that no physical hardware can be tested this way. We solved this by creating a Test Bench, emulating the functionality of the SONAR-sensor in software. This test bench can be constructed using a delay as parameter which depicts the amount of delay between the trigger- and echo pins in microseconds. We also used the UART Test Bench, created by Wiebe, to test the Lidar .

### Sprint 4

We changed the class layout to accommodate a second ultrasonic (HCSR04) sensor. We now have a class Distance which includes both the LIDARmini and HCSR04 class. A distance object can be constructed in three ways; with an ultrasonic object, a Lidar object or both. Implementation for the HCSR04 sensor has been added. Calling the getDistance function the Distance class requires two parameters; a sensor type (automatic, ultrasonic or Lidar ) and a scale (centimetres or inches). Using the ultrasonic sensor type only uses the ultrasonic sensor, using the Lidar sensor type only uses the Lidar sensor and using the automatic type will use a combination of both. If the Lidar sensor reads a distance less than 35 centimetres, it will switch to the ultrasonic sensor. There is a new way to request the registers you want from the laser sensor which can be accessed with enums and bytes to tell which registers you want. Work has been done on making this function into a template function(branch: feature-register-access) so the array is not a set size but the template is not fully functional yet.

### Sprint 3

In this sprint we wanted to get more functionality out of the empty functions in the Lidar class. But because of a decision the board we had to implement a class/lib made by an other project member. So this was our pre priority of this sprint. Here are the points we worked on this sprint:

* We stopped working on our own UART protocol class and removed it entirely.
* We are now using the [Hardware UART library](https://github.com/R2D2-2018/R2D2-2018/wiki/Hardware-UART-lib) created by Wiebe.
* We can now properly detect the two start bytes. (0x59)
* We can now get a distance value in centimetres.

### Sprint 1 + 2

We have worked on the structure and layout of our classes, this resulted in three separate classes (UART-protocol, Lidar and Filter). Which functionality each class provides, has been defined below.

**UARTprotocol**
The UART-protocol class has functionalities to work with the UART protocol. The class will contain functions to recognize the start-byte, the data containing the distance to the object, a parity-byte and a stop-byte. Right now it only contains the recognize start-byte and a read-byte function.

**LiDAR**
The Lidar class right now has functions that uses the UARTprotocol class to return the distance in centimetres. This is not fully functional yet and for now just waits for the start byte and returns the data package. This function in the future will just return the cm values and have options for the extra bytes. In following sprints we would like to see more measurement scales like inches.

**Filter**
The Filter class has only one function at the moment. This function will take the median value of a couple of measurements to filter out any wrong measurements. In following sprints we would like to implement more complex filters like the Kalman algorithm.

## Research Summary

In this subquestion we looked at the different methods that are used to measure distance in the domain which is relevant for the purpose of this project. The domain is defined as follows: "Using the given method, it needs to be possible to accurately measure distance between the measuring sensor itself and a foreign object that is within a range of one centimeter and ten meters away from the sensor. In this definition, the word accurately refers to a maximal error margin of 1 centimeter." We found that there are 2 main groups of distance measuring methods: active and passive. Active methods (also called rangefinders) emit a wave with a certain wavelength, and calculate the distance upon the arrival of the reflection of the wave. One of the most basic example of that is the so-called time of flight method. The distance is simply calculated based on the time that it takes to the emitted wave to be reflected off of the object, and return to the sensor. The advantages of time of flight based methods are the ease of implementation and the relative low sensor costs. However, these sensors are often unreliable, and usually have a limited range. The second type of active method was triangulation. The distance is calculated based on the point where the reflected wave lands on the sensor. Sadly, this method is extremely surface dependent, and therefore unreliable. The second category of distance measurement methods is passive methods. There is nothing being emitted, we only rely on environmental signals, usually light. Therefore these methods are often called vision based techniques. The first method we looked at is conoscopic holography, which is, even though being surprisingly accurate, advised against because its hardware needs, and the difficulty of implementation. It is also possible to determine distance to a given object based on one or more images of a camera. Using a single camera, there are two options: match moving, or the use of reference objects. Matchmoving is highly dependent of the footage, and therefore unreliable. It is also extremely hard to do it in real time. Using reference objects can be useful if the robot always stays in a prepared environment. However, if we want to allow the robot to freely move around, this method cannot be used. The last method we looked at is called stereoscopic imaging. This is done by a stereoscopic camera, that has two sensors next to each other. Based on the differences of the two images, the distance to anything in the image can be calculated. This method is accurate and not too hard to implement, and therefore is our recommendation. Further advantages are that the camera could be used for other tasks as well, such as obstacle detection, object recognition or mapping, so there is no extra sensor required only for measuring distance, and the fact that the camera is already in the possession of the board, so there are no extra costs on that. A possible drawback could be that the method is computationally too heavy for an embedded system, but using the by the board provided GPU this should not be a problem. For more detail about the method, see: http://dsc.ijs.si/files/papers/s101%20mrovlje.pdf