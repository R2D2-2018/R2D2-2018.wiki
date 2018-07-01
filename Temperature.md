Trello link: https://trello.com/c/sS2CtCCr/76-temperature

# Table of Contents
* [Module](#module)
   * [Description](#description)
   * [Functionality](#functionality)
     * [Target functionality](#target-functionality)
     * [Current functionality](#current-functionality)
   * [Required Hardware](#required-hardware)
   * [Pin layout diagram](#pin-layout-diagram)
   * [Examples](#examples)
     * [DHT11](#dht11)
     * [DHT22](#dht22)
* [Software dependancies](#software-dependancies)
* [Class diagram](#class-diagram)
   * [Tests](#tests)
      * [Comparison with example code](#comparison-with-example-code)
      * [Real temperature comparison](#real-temperature-comparison)
      * [Unit tests](#unit-tests)
   * [Development Log](#development-log)
      * [Sprint 7, team 3](#sprint-7-team-3)
      * [Sprint 6, team 5](#sprint-6-team-5)
      * [Sprint 5, team 5](#sprint-5-team-5)
      * [Sprint 4, Team 2](#sprint-4-team-2)
      * [Sprint 3, Team 2](#sprint-3-team-2)
      * [Sprint 1/2, Team 2](#sprint-12-team-2)
   * [Research Summary](#research-summary)

# Module
## Description
This module will be able to measure the environmental temperature in Celsius. It should do so at given intervals. It sends a warning signal when the temperature reaches the given threshold.

The module measures the current environmental temperature at a given interval. The sensors are polled for their temperature values. A temperature threshold can also be set and once the threshold is passed the module sends out a warning.

## Functionality
Read the temperature from multiple types of temperature sensors. And check if threshold is passed.

### Target functionality
`DHT11(pin: hwlib::pin_in)`
Construct a DHT11 object.

`DHT22(pin: hwlib::pin_in)`
Construct a DHT22 object.

`getTemperature():int`
Return the real temperature of the environment.

`setTreshold(value:int)`
Set a threshold value.

`getTreshold():int`
Get the set treshold value.

`checkTreshold(value:int):bool`
Check if sensor value is above treshold.

### Current functionality
`DHT11(pin: hwlib::pin_in)`
Construct a DHT11 object.

`DHT22(pin: hwlib::pin_in)`
Construct a DHT22 object.

`getTemperature():int`
Return the real temperature of the environment.

`setTreshold(value:int)`
Set a threshold value.

`getTreshold():int`
Get the set treshold value.

## Required Hardware
The following hardware is required/used for this module:
- An Arduino DUE, used as microcontroller.
- A DHT22 and/or DHT11 Temperature(and Humidity) Sensor, for environmental temperature sensing.

## Pin layout diagram
![](http://vandersluisonline.com/1/DHT11&DHT22.png)

## Examples
### DHT11
Print the current temperature to the serial output of an Arduino Due once.

```C++
auto pin_dht11 = hwlib::target::pin_in_out(hwlib::target::pins::a3);
DHT11 dht11 = DHT11(pin_dht11);
hwlib::cout << "DHT11: " << dht11.getTemperature() << '\r' << '\n';
``` 
Print the temperature every 2s to the serial output.

```C++
auto pin_dht11 = hwlib::target::pin_in_out(hwlib::target::pins::a3);
DHT11 dht11 = DHT11(pin_dht11);
while (true) {
    hwlib::cout << "DHT11: " << dht11.getTemperature() << '\r' << '\n';
}
``` 

Check if a threshold is passed.
```C++
auto pin_dht11 = hwlib::target::pin_in_out(hwlib::target::pins::a3);
DHT11 dht11 = DHT11(pin_dht11);
// Set the threshold
dht11.setTreshold(15);
while (true) {
    hwlib::cout << "DHT11: " << dht11.getTemperature() << '\r' << '\n';
    // Check if the current value is above the set threshold.
    hwlib::cout << "Above Treshold?" << dht11.checkTreshold() << '\r' << '\n';
}
```

### DHT22
The DTH22 is used the same way as the DHT11 except the name of course.

This example prints the current temperature to the serial output of an Arduino Due once.

```C++
auto pin_dht22 = hwlib::target::pin_in_out(hwlib::target::pins::a4);
DHT22 dht22 = DHT22(pin_dht22);
hwlib::cout << "DHT22: " << dht22.getTemperature() << '\r' << '\n';
``` 

# Software dependancies
This software only needs hwlib wich comes with the development environment.

# Class diagram
 Aslo for the DHT sensors (DHT11 and DHT22) the code is verry similar, therfore a supperclass for all dht sensors is made. The individual classes are for the specific code for each sensor, this is only the sampleEnvironment function.
![](https://i.imgur.com/avRxlKm.jpg)

| Element       | Description   |
| :-----------: |---------------|
| Temperature Class | This superclass is made so that different types of temperature sensor can have the same interface that will also handle the treshold check That part is the same for every type of temperature sensor so placing it in a supperclass makes it possible to implement this code once. |
| DHT Class | The DHT sensor family all have the same interface. This superclass implements all the similar features so when other DHT sensors are added, only their specific code have to be added. |
| DHT11 Class | This child class implements the specific code made for the DHT11 sensor. |
| DHT22 Class | This child class implements the specific code made for the DHT22 sensor |

# Tests
Proof that the module is working correctly and does measure a real temeperature. 
## Comparison with example code
We tested our implementation with example code from the Arduino IDE. This code shows the same output as our sensor and therefore it can be concluded that our implementation is working.

![](https://i.imgur.com/mYx6Kge.jpg)

## Real temperature comparison
The measured temperature measured with the DHT sensors is within sensor margin (2 degrees) the same as that of a real thermometer. Based on this measurement we can conclude that our sensor is measuring the real temperature.

![](https://i.imgur.com/szexBQl.jpg)

## Unit tests
To test the thresholding functionality a test class is made. In that test class a value that will be returned by the temperature sensor can be set. Using the catch framework unit test a written to test if the thresholding works correctly on postive,negative and near 0 temperature values. 

[![Build Status](https://travis-ci.org/R2D2-2018/TEMPERATURE.svg?branch=master)](https://travis-ci.org/R2D2-2018/TEMPERATURE)

# Development Log

## Sprint 7, team 3 
This sprint has been held in order to finalise the modules.

To finalise this module, some documentation edits were required.
In code:
- Documented undocumented functions
- Updated documentation where necessary (incomplete documentation)
- Updated variable names that did not abide by the guidelines

On wiki:
- Formatting
- Added functions to functionality list
- Updated description of Class Diagram
- Reordering of certain segments

## Sprint 6, team 5
This sprint the thresholding is implemented and a lot of documentation is written to finish this module. The module is tested and described in the [Tests](#tests) section. The class diagram and the connection scheme are not changed. 

## Sprint 5, team 5
This week the class structure is made so that different types of temperature sensor can have the same interface that will also handle the treshold check That part is the same for every type of temperature sensor so placing it in a supperclass makes it possible to implement this code once. Aslo for the DHT sensors (DHT11 and DHT22) the code is verry similar, therfore a supperclass for all dht sensors is made. The individual classes are for the specific code for each sensor, this is only the sampleEnvironment function. 

![](https://i.imgur.com/avRxlKm.jpg)


The thresholding functions are created and mostly implemented except the checkTreshold function, this on always returns false. It is now possible to set a treshold and retrieve the set treshold. 

Also the implementation for the DHT22 is new in this sprint, the code is verry similar to the DHT11. However I discovered that the hardware connection with the DHT22 is less reliable then the DHT11 but the code works and if a good connection with the DTH22 is made then it works fine and reliable. 

The connection with the DTH22 is the same as the DHT11 but has one extra pin that is not used. See the image for wich pins are used, the left one is ground, middle right is data and right is VCC(3.3V).
![](https://i.imgur.com/hkjHgOW.jpg)

## Sprint 4, Team 2
- [Slice 2](https://trello.com/c/kqjMg9Pf/22-vs2-dht-functionality)
- [Pull Request dht-read-function to Development](https://github.com/R2D2-2018/TEMPERATURE/pull/4)

![](https://i.imgur.com/2h48vys.jpg)

This week we wrap up the basic functionality of the DHT class. Previously we thought we would have to do some extra coding to conver the raw bytes to a proper integer, but this was resolved with the DHT11 using only the sum of 2 bytes (saved in uint8_t variables). This was all that was needed to display the temperature.

Unfortunately slice 3 has not yet been made, but the most logical way forward is a cleaner one-wire transmission (perhaps in a seperate class) and allowing the code to work around different DHT versions.

![](https://i.imgur.com/toO8Z9w.jpg)
Setup guide:
1. Clone code into module map
1.1 Change the .bat files if you are not using Unix makefiles (same goes for build folder)
2. Connect the DHT11 sensor pins, from left to right, like so: V3.3, Pin A3, GND
2.1 Set up a DHT sensor like so: 
> auto pin = hwlib::target::pin_in_out(hwlib::target::pins::a3);
> DHT dht = DHT(pin, 11);
3. Run the Run task
4. Environment temperature should be shown in the terminal at 2 second intervals.

## Sprint 3, Team 2
- [Slice 2](https://trello.com/c/kqjMg9Pf/22-vs2-dht-functionality)

Based on feedback of a pull request from the development to master, the module folder itself has been adjusted. the previously written code has also been edited to conform code standards [>pull request<](https://github.com/R2D2-2018/TEMPERATURE/pull/2). An updated class diagram and electrical schematic were in the works, but it is still in a research state right now, as the DHT22 sensor requires a bit more finesse then initially thought.
We've also looked at module to module communication for the DHT22 sensor. We've right now decided on an i2c connection, but will remain relatively flexible until the leads and other teams of bigger modules decide on theirs so that we can easily allow them to connect to them. The i2c decision is also based on the linker module.

We plan to finish the vertical slice 2, schematic and class diagram in sprint 4.


## Sprint 1/2, Team 2
- [Class Diagram Slice 1](https://drive.google.com/file/d/1aAaJmkkjnPOV4QxHnvWTn2XN0D53fZEs/view?usp=sharing)
- [Slice 1](https://trello.com/c/1358suJk/3-vs1-setup-environment)

Base build environment has been set up along with the first vertical slice of the module.
It features an abstract class meant to resemble the sensor we will be using, with a DATA pin you can set upon creating the class and an internal variable that returns the current temperature. This will be our starting point.
The slice has been wrapped up on friday and all of its intended functionality has been added to the development branch.
[Slice 2](https://trello.com/c/kqjMg9Pf/22-vs2-dht-functionality) has been made & accepted by the board.

It is also decided that a DHT22 sensor will be used for environmental temperature reading, but we might have to keep the code flexible in the future to allow for other temperature sensors to be added as well.

# Research Summary
There were four sensor candidates.

1. Thermocouples
2. Resistance temperature detectors (RTD)
3. Thermistors
4. Radiation Thermometers

These four sensors all have their pros and cons. While thermocouples are cheap, easy to use and have a great temperature range. They are a dying breed. They are inaccurate and there is a great alternative, the Resistance temperature detector (RTD). The RTD is a sensor which also has a great temperature range. This sensor however has a much better accuracy. This is why they are slowly replacing the previously mentioned thermocouples. Then there are thermistors. These sensors have an even higher accuracy than RTDs. Unfortunately the temperature range is very limited. Last but not least, the radiation thermometer. With a radiation thermometer it's possible to measure a temperature at a remote location. It has a super great temperature range since the sensor doesn't have to be at the heat source. Unfortunately this sensor isn't very accurate.

To summarize:
1. Resistance Temperature Detector (RTD): Use this sensor when a high temperature range is important.

2. Thermistor: Use this sensor when high precision is important, and temperature range won’t have to be that big.

3. Radiation Thermometer: Use this sensor when the temperature at a remote location is needed.

