Trello link: https://trello.com/c/AjkcD01d/90-bluetooth

# Module
## Description
A module that is able to communicate to a hc06 bluetooth device.

It is capable of sending and receiving data through a bluetooth protocol.

Input:
	Received data
	Data to be sent
Output:
	Received data
	Data to be sent

Source: Trello
## Functionalities

## Classdiagram
[[img/ClassDiagramBluetooth.png]]

## Required Hardware
HC06 (Owned by Laurens)
# Development Log
Completed cards:

Sprint 1:
* [Stub class](https://trello.com/c/9wHZOajP/9-stub-version-of-the-classes)
* [Initial class diagram](https://trello.com/c/e3lS2kv6/10-initial-class-diagram)
* [Documentation](https://trello.com/c/Rp0fRRNS/12-doxygen-documentation)

Sprint 2:
* Fixed Bluetooth build environment 
* Updated trello to the standard
* Bluetooth interface class

Sprint 3:
* Extended Bluetooth interface and derived class
* Updated trello to the new standard
* Setup UART connection to Bluetooth chip
* Fixed .gitignore

Sprint 4:
* Getting travis to work (incomplete)
* Tests
* Clean up code
* Fixed Bluetooth inheritance issue
* Updated class diagram

![Class Diagram Bluetooth](https://s22.postimg.cc/b5ho2zdkx/Class_Diagram_Bluetooth.png)

Sprint 5 (team 4):
This sprint the connection with the HC06 Bluetooth device was worked on. Because the cstyle string where replaced with hwlib::strings we had to use templates for string size and can no longer use virtual functions overrides. Without these overrides there is no longer a need for the Bluetooth super class, thus it is removed.
The HC06 class now has an implementation for setting the pin, baudrate and name. A testCommunication method for the class was also implemented.
[[img/ClassDiagramBluetooth.png]]

sprint 6 (team 4):
This sprint we introduced some new hardware to the project. We decided to start developing for the HC-05 as well because the HC06 is only capable of being in a slave-loop, so we couldn't connect to other clients. Because of time constraints we have decided to copy most of the basic functions used by the HC-06, but the responses of the HC-06 are different as well as the commands. We've added all the functions needed to connect to another slave but only partly implemented the ability to search. The reason for this is that we had disect the string and by returning the string and looking at it via the console has the same effect with less work involved. We also had to use a transistor to switch the voltage to the HC05 on and off, because the switching to and from the AT-command mode requires the chip to reset its power. We implemented the transistor after the chip to let it function as a switch with the 5V output of the arduino. See the picture below to see the current wiring.


# Research Summary
This module allows for Bluetooth connectivity with third party devices. A developer utilizing this module may communicate with any Bluetooth-enabled third party device as per the Bluetooth protocol. In theory, two or more of these modules could very well be capable of inter-communicating, but it is generally advised to use the data communication module for that instead, as it provides you with higher transfer rates, bigger practical ranges and more flexibility during development; these conclusions have been made during our research.
Bluetooth has a measured practical transfer rate of 30.50 kbps. 
Furthermore, It has a practical range of 5 meters before losing signal. 
One other conclusion we made, however, is that Bluetooth may use less power than Wi-Fi when used sporadically. The HC-05 ZS-040 Bluetooth module uses up to 40 mA, around 20 mA when in use and 3 mA when idle, which translates to 200 mW, 100 mW and 15 mW respectively, while the ESP-12S Wi-Fi module uses around 60 mA (200 mW) and approximately 20 mA (60 mW) when connected to an AP. Bluetooth Low-Energy mode, as the name implies, may use even less power so. 