Trello link: https://trello.com/c/Yd1kgHsg/73-time-measurement

# Time measurement
## Description
The time is tracked using a RTC module, for now this is only tested with the DS3231.  
The time will automatically start when power is applied, so you don't have to worry about that.  
The RTCTime struct can be used to get and/or set the time.  
This struct contains a value for each time measurement the RTC module can hold, so seconds, minutes, hours, day of the week, day of the month, month and year.  
Each of these values can have their own getter and setter.  
You are also able to set alarms and timers.
![Class diagram](https://i.imgur.com/RYr9qN1.png)

## Functionalities
- Get current time on RTC module.
- Set time on RTC module to desired time.
- Compare two timestamps.
- Get total time in seconds, zero being 0:0:0, January first, 00.
- Subtraction between two RTCTime structs.
- set and clear an alarm.
- Set, reset and clear a timer.

## Required Hardware
- DS3231

# Development Log
## Sprint 1 - Team 4:
For the RTC module to test with the _DS3231_ has been chosen, this is the bit more advanced version of the widely used _DS1307_ RTC module.  
Made the basis for communication between the RTC module and the arduino which happens via the _TimeManager_ class.  
A struct has been made called _RTCTime_ which for now is just a container for a single timestamp.  
And also functions that are needed for converting between decimal and [decimal coded binary](https://en.wikipedia.org/wiki/Binary-coded_decimal) has been made.  
The names of the struct/class/functions are not the greatest and could use a better, more descriptive name.

## Sprint 2 - Team 4:
This sprint was mostly spent on making sure everything is up to the right standards.  
Basic compare operators between two RTCTime structs have been added. (<, >, <=, >=, ==)

## Sprint 3 - Team 4:
Made a way to get the total amount of seconds from a RTCTime struct. Zero is 0:0:0, January first, 00.  
Using these total seconds, the minus operator was implemented which will return the difference between two structs in seconds.

## Sprint 4 - Team 4:
Added the ability to save a RTCTime struct as an alarm. A boolean variable is used to know whether the alarm is running or not.
Also added a timer, which when set will save the current time on the RTC module. This time can then be compared later with the current time to measure the elapsed time.
Operators to do basic math have been implemented. You can now use the +, -, += and -= operator for two RTCTime structs.

# Research Summary
There is no “best” method to measure and keep time synchronized. Each method has its advantages and disadvantages. These advantages and disadvantages makes one method more suitable than the other, depending on the implementation. Defining the right method for the implementation is important.

The real time clock excels in implementations where time needs to be measured over multiple days. The real time clock generally uses low amounts of power, so this method is excellent for systems where power consumption needs to be low. The real advantage of the real time clock is that the system does not need to be running for it to function.
 
The time counter can be used in implementations where small intervals need to be measured. The time counter in the Arduino Due can use time intervals up to around 23,8 nanoseconds accurately, therefore the time counter is excellent in implementations where precision is most important.
 
To keep time synchronized with the rest of the world the system should use synchronization techniques. The advice for synchronization has to be the GPS technique because of its broader range compared to radio, unless the implementation is always connected to a network: in this case the network time protocol would be strongly advised.

