Trello link: https://trello.com/c/Yd1kgHsg/73-time-measurement

# Time measurement
## Description
For connecting the DS3231 to the Arduino Due: use pin 20 for the SDA and 21 for the SDL. The 32K  and SQW pins are unused. The DS3231 requires the use of a 5V pin for the VCC, or a battery. 
When choosing a battery, be very careful: the 5V pin is directly connected to the + of the battery, so only use rechargable batteries or cut the line between the 5V of the RTC and the + of the battery! 

This module consists of two main parts: The TimeManager class and the RTCTime struct.  
The TimeManager class is used for controlling the RTC unit. For now this is only tested with the DS3231 RTC.  
The RTCTime struct is a struct that can hold a timestamp which then can be used for the TimeManager or just to do some local math with time.  
The struct can hold 7 date and time values: seconds, minutes, hours, day of the week, day of the month, month and year. These are also the values that the DS3231 supports.  
The struct can be set using two different methods.
- The first is setting each value to your desired value using their own setter or use the set() function which can set all 7 values at once.
- The seconds is by setting the total amount of seconds that have elapsed since that start date, kind of like Unix time or Epoch. In this case the start date is 1st of January, 00.
The second method is more useful in the case of delta between two timestamps.

You can also do some basic comparisons and math between two RTCTime structs.  
The following operators have been implemented: ==, >, <, >=, <=, +, -, += and -=.  
When using + or -, the result will be a new struct with the desired output.

The TimeManager class is also able to set an alarm and timer.

[[img/TimeManager.png]]

Envisioned STD:

[[img/TimeMeasurementSTD.png]]

## Functionalities
- Get current time on RTC module.
- Set time on RTC module to desired time.
- Compare two timestamps.
- Get total time in seconds, zero being 0:0:0, January first, 00.
- Subtraction and addition between two RTCTime structs.
- set and clear an alarm.
- Set, stop, reset and clear a timer [ up to 5 timers at this point].

## Required Hardware
- DS3231

# Development Log

## Sprint 6 - Team 3:
Added a container for alarms. Put the entire thing into a State Machine, so now it's possible to set the system time, set alarms, set timers, and all other implied functionality, and do all of that through a User Interface. The State Transition Diagram above is not completely up to date, but it should give you a general idea of how the system works. 

Some of the functionality of the STM should ideally still be divided into more seperate methods, and if this module were to be made into a 'real' module it would need a display and button to replace the cout and cin calls. 

## Sprint 5 - Team 3:
Officially delivered the methods for timers (setting, stopping, resetting, clearing) and alarms (setting, clearing) and refactored some function to reuse existing methods. 

Added in a container for timers, so that multiple timers can be set and individually accessed, reset, stopped and cleared. This is currently implemented using an std::array containing RTCTime structs with a size of TIMER_AMOUNT, which is a const static variable member of the TimeManager class. The amount of timers, as such, can easily be changed by the programmer.
I looked into implementing Julian's Object Pool in order to allocate timers dynamically (this pool mimics a heap), but it seemed unnecessarily complicated for something relatively simple. This may be revisited in a later sprint.

## Sprint 4 - Team 4:
Added the ability to save a RTCTime struct as an alarm. A boolean variable is used to know whether the alarm is running or not.
Also added a timer, which when set will save the current time on the RTC module. This time can then be compared later with the current time to measure the elapsed time.
Operators to do basic math have been implemented. You can now use the +, -, += and -= operator for two RTCTime structs.

## Sprint 3 - Team 4:
Made a way to get the total amount of seconds from a RTCTime struct. Zero is 0:0:0, January first, 00.  
Using these total seconds, the minus operator was implemented which will return the difference between two structs in seconds.

## Sprint 2 - Team 4:
This sprint was mostly spent on making sure everything is up to the right standards.  
Basic compare operators between two RTCTime structs have been added. (<, >, <=, >=, ==)

## Sprint 1 - Team 4:
For the RTC module to test with the _DS3231_ has been chosen, this is the bit more advanced version of the widely used _DS1307_ RTC module.  
Made the basis for communication between the RTC module and the arduino which happens via the _TimeManager_ class.  
A struct has been made called _RTCTime_ which for now is just a container for a single timestamp.  
And also functions that are needed for converting between decimal and [decimal coded binary](https://en.wikipedia.org/wiki/Binary-coded_decimal) has been made.  
The names of the struct/class/functions are not the greatest and could use a better, more descriptive name.

# Research Summary
There is no “best” method to measure and keep time synchronized. Each method has its advantages and disadvantages. These advantages and disadvantages makes one method more suitable than the other, depending on the implementation. Defining the right method for the implementation is important.

The real time clock excels in implementations where time needs to be measured over multiple days. The real time clock generally uses low amounts of power, so this method is excellent for systems where power consumption needs to be low. The real advantage of the real time clock is that the system does not need to be running for it to function.
 
The time counter can be used in implementations where small intervals need to be measured. The time counter in the Arduino Due can use time intervals up to around 23,8 nanoseconds accurately, therefore the time counter is excellent in implementations where precision is most important.
 
To keep time synchronized with the rest of the world the system should use synchronization techniques. The advice for synchronization has to be the GPS technique because of its broader range compared to radio, unless the implementation is always connected to a network: in this case the network time protocol would be strongly advised.

