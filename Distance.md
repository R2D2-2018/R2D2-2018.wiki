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
## | Element       | Description   |
| :-----------: |---------------|
| Distance class | This is the highest-level class in our module. This class contains an instance of the HCSR04 and LIDARmini boundary classes, instances of the Average, FIR and Median filters and keeps an instance of the CyclicQueue in memory. |
| HCSR04 class | Boundary class for the HCSR04 sensor. It contains the information needed for connecting a HCSR04 sensor, namely the pin_in and pin_out. Furthermore, it also contains a function `getDistance(): int` which returns the distance read from the sensor. |
| LIDARmini class | Boundary class for the LIDARmini sensor. It relies on the UARTLib made by @wiebevanbreukelen for communication and contains the functions `getDistance(): int` and `getStrength(): int`, allowing us to read out the sensor's distance and the 'strength' at which this distance was measured. |
| CyclicQueue class | Container class for old sensor values. This container class contains a C-style array, which is cyclic in such a way that reaching the memory address `n+1` will loop back to memory address `0`. The class itself keeps track of the `head` and `tail`-pointers at all time, allowing us to utilise it as a queue whilst simultaneously yielding stack-like capabilities. As such, the class can do `enqueue(const T &value)`, `dequeue() : T` but also `pop() : T` to pop the latest element. |
| Filter class | Base class containing a virtual `get(CyclicQueue values) : int`-function. This function will be overridden by any derived Filter class. The CyclicQueue in the parameter should contain the newest raw value as well as older values to filter with. |
| Average class | Derived Filter class containing functionality to calculate an average. All the values in the CyclicQueue are added up and divided by the total amount of values. In doing so the function `get(CyclicQueue values) : int` returns the average value of the values given in CyclicQueue. |
| FIR class | Derived Filter class containing functionality to calculate a filtered value based on a kernel. By calling the FIR class with a template containing a kernel (e.g. `FIR<-1, 2, -1>`), we can now apply said FIR filter on a CyclicQueue. There is no functionality to check whether or not the amount of integers in the kernel exceeds the amount of values in the CyclicQueue so this could be a source for undefined behaviour. |
| Median class | Derived Filter class containing functionality to calculate a median. All the values in the CyclicQueue are sorted and the value in the middle (or in the case of an even amount of values, the average of the two middle values) is selected as the median filtered value. |

## Tests

This paragraph showcases all tests that prove that the current fuctionality works. For hardware tests, this could mean photos and/or videos, as can be seen on [the Temperature wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Temperature#evaluation). For logic tests, code snippets and links to Travis logs should be enough.

## Development Log

This is where the development log should go, followed by the Research Conclusion. Note that the order of the development log should be from newest to oldest sprint.