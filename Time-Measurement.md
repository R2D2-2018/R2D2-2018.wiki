Trello link: https://trello.com/c/Yd1kgHsg/73-time-measurement

# Time measurement
## Description

## Functionalities

## Required Hardware

# Development Log

# Research Summary
There is no “best” method to measure and keep time synchronized. Each method has its advantages and disadvantages. These advantages and disadvantages makes one method more suitable than the other, depending on the implementation. Defining the right method for the implementation is important.

The real time clock excels in implementations where time needs to be measured over multiple days. The real time clock generally uses low amounts of power, so this method is excellent for systems where power consumption needs to be low. The real advantage of the real time clock is that the system doesn’t need to be running for it to function.
 
The time counter can be used in implementations where small intervals needs to be measured. The time counter in the Arduino Due can use time intervals up to around 23,8 nanoseconds precise, therefore is the time counter excellent in implementations where precision is most important.
 
To keep time synchronized with the rest of the world the system uses synchronization techniques. The advice for synchronization has to be the GPS technique because of it more broader range compared to radio, unless the implementations needs to be synchronized with a network than the network time protocol would be strongly advised.
