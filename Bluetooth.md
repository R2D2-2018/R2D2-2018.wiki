Links: [Trello](https://trello.com/c/AjkcD01d/90-bluetooth), [Repository](https://github.com/R2D2-2018/BLUETOOTH)

# Table of Contents
- [Table of Contents](#table-of-contents)
    - [Description](#description)
    - [Functionality](#functionality)
        - [Current functionality](#current-functionality)
        - [Target functionality](#target-functionality)
        - [Codebase](#codebase)
        - [Hardware related](#hardware-related)
    - [Required Hardware](#required-hardware)
    - [Pin Layout Diagram](#pin-layout-diagram)
        - [HC-05](#hc-05)
        - [HC-06](#hc-06)
    - [Software dependencies](#software-dependencies)
    - [Install and User Guide](#install-and-user-guide)
        - [Installation](#installation)
        - [User Guide](#user-guide)
            - [Example Code](#example-code)
    - [Class Diagram](#class-diagram)
        - [HC-05](#hc-05)
        - [HC-06](#hc-06)
    - [Tests](#tests)
    - [Development Log](#development-log)
        - [Delivery sprint](#delivery-sprint)
        - [Sprint 6 (team 4):](#sprint-6-team-4)
        - [Sprint 5 (team 4):](#sprint-5-team-4)
        - [Sprint 4 (team 3):](#sprint-4-team-3)
        - [Sprint 3 (team 3):](#sprint-3-team-3)
        - [Sprint 2 (team 3):](#sprint-2-team-3)
        - [Sprint 1 (team 3):](#sprint-1-team-3)
    - [Research Summary](#research-summary)


## Description
This module uses the HC-06 Bluetooth module to communicate via Bluetooth with other Bluetooth devices (like a mobile phone). The HC-06 is slave only and can't find or connect to other devices, but this is possible with the HC-05 module, which can be master.

Both the HC-06 and the HC-05 have settings that can be changed via the Arduino, which is already implemented.
All communication between the HC-06 and the Arduino uses [Wiebe's UART_LIB](https://github.com/R2D2-2018/R2D2-2018/wiki/Hardware-UART-lib).

Because the datasheet for the HC-06 contained a lot of errors (like what the device returns when a settings is changes) the code differs from the datasheet in some areas.

Currently the Bluetooth module sends the testConnection every second and sees if the Arduino is connected to the HC-06 (if that's the case the module will return "OK"). But since there is no way to ask the HC-06 if there is a Bluetooth device connected to it, we handle that logic inside of the HC-06 class testConnection method. When, for example, you want to connect to the HC-06 with your mobile phone you need to send "CN" (connect). If the HC-06 device sees the message it will set the connectedToDevice boolean to true. The boolean has a getter that can be used to check if the device is connected to another device.

If the HC-06 is connected to another device all data sent using the UART connection will be sent to the other Bluetooth device (thus settings can not be changed until the connection is broken). All data received from UART (with the receive method inside the HC-06 class) comes from the other Bluetooth device (that's why testConnection can no longer be used to test the connection between HC-06 and the Arduino).

The module currently has finished all functionality described in the should do on the Trello board, once the Link/Behavior module has decided on a protocol for sending data an interface can be created to create better communication between modules. For now the module has a [demo branch](https://github.com/R2D2-2018/BLUETOOTH/tree/demo-movingplatform) with a example how to connect the module to an other module. The example uses the Bluetooth module to move the Moving platform module. 

Input:
- AT commands for settings
- Data to be sent to the other device

Output:
- Received data from other modules
- Success messages (if setting the settings was successful)

## Functionality
### Current functionality
Currently, it is possible to:
- Connect to/disconnect from another device
- Change settings (name, baudrate, pincode, parity check mode)
- Send/receive data and forward it
- Scan for available devices

### Future functionality
In the future, the following improvements need to be implemented:
#### Codebase
- Code should better support unit testing by decoupling hardware.
- Bring HC-05 and HC-06 under one super class, so developers may use the same interface for both devices with the use of polymorphism. This also prevents the literal copying of member functions.
- Baudrate and ParityCheckMode are stored incorrectly, this needs to be reversed (see tests).

#### Hardware related
- Users can use the HC-05 in slave/master mode, but the HC-06 only in slave mode. The HC-06 supports master mode as well, but this has not been properly tested yet.

## Required Hardware
- HC-06
- HC-05
- Arduino Due

## Pin Layout Diagram
### HC-05
![](img/fritzing-HC05.png)

### HC-06
![](img/fritzing-HC06.png)

## Software dependencies
- The software required for the [BMPTK++ build environment](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow#bmptk).
- The [UART_LIB](https://github.com/R2D2-2018/UART_LIB).

## Install and User Guide

### Installation
Make sure your build environment is up to date.
Then, follow these instructions:
- Execute ```git pull``` and ```git submodule update --init``` within the build environment.
- Clone the repository by executing ```git clone git@github.com:R2D2-2018/BLUETOOTH.git``` within the ```modules``` folder. 
- Finally, run ```python3 bmptk++.py generate```.
- Make sure you've connected the HC-05 and HC-06 in the fashion described within the [pin layout diagram](#pin-layout-diagram) section.
- You are ready to go!

### User Guide

#### Example Code
In the following example, the HC-06 will act as a slave listening for a master. When a master is connected using the correct pin code, it will print ```Connected``` onto the terminal display if the slave device has properly been configured.

While a master device is connected, and there is data available (```connection.available()```) we will print out all available data packets. In our case, the size of a single data packet is **60 bytes**.

**HC-06 code (slave)**
```cpp
#include "hc-05.hpp"
#include "hc-06.hpp"
#include "uart_lib.hpp"
#include "wrap-hwlib.hpp"

int main() {
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    UARTLib::HardwareUART connection(9600, UARTLib::UARTController::ONE);

    ///< The HC-06 currently only supports slave mode.
    Bluetooth::HC06 bluetooth(connection);

    ///< Set the slave data communication baudrate to 9600.
    if (bluetooth.setBaud(Bluetooth::HC06::BaudRates::FOUR)) {
        hwlib::cout << "Set baudrate to: " << bluetooth.getBaud() << hwlib::endl;
    } else {
        hwlib::cout << "Could not set baudrate" << hwlib::endl;
    }

    /// Set very insecure pin code. You may want to change this.
    if (bluetooth.setPincode("1234")) {
        hwlib::cout << "Set pincode to " << bluetooth.getPincode() << hwlib::endl;
    } else {
        hwlib::cout << "Could not set pin" << hwlib::endl;
    }

    ///< No parity mode.
    if (bluetooth.setParityCheckMode(Bluetooth::HC06::ParityModes::NONE)) {
        hwlib::cout << "Set parityMode to " << static_cast<int>(bluetooth.getParityCheckMode()) << hwlib::endl;
    } else {
        hwlib::cout << "Could not set parity" << hwlib::endl;
    }

    const size_t dataSize = 60;
    while (true) {
        if (bluetooth.isConnectedToBlueTooth()) {
            ///< While as data connection is established, dump all data onto the console window.
            if (connection.available() > dataSize) {
                hwlib::cout << bluetooth.receive<dataSize>();
            }
        } else {
            ///< Print my own Bluetooth device name and the pair status. 
            hwlib::cout << bluetooth.getName() << ": " << ((bluetooth.testConnection()) ? "Connected" : "Not connected")
                        << hwlib::endl;
        }
    }
```

To be able to test the communication with a slave (master -> slave), we need to setup a master. In our case, the HC-05 will do the job.
Note that the HC-05 uses a 38400 baudrate as default for serial communication. If one deside to change this setting, the change must performed in the following example as well:
```cpp
UARTLib::HardwareUART connectionMaster(38400, UARTController::ONE);
```

**HC-05 code (master)**
```cpp
#include "hc-05.hpp"
#include "hc-06.hpp"
#include "uart_lib.hpp"
#include "wrap-hwlib.hpp"

int main() {
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    ///< Setup a serial connection.
    UARTLib::HardwareUART connectionMaster(38400, UARTController::ONE);

    HC05 master(connectionMaster);

    ///< Enable HC05 master mode.
    master.setMode(1);

    ///< Wait a little bit to setup everything properly.
    hwlib::wait_ms(1000);

    ///< Reset HC05 settings.
    master.resetSettings();

    ///< Send communication baudrate to 9600.
    master.setBaud(HC05::BaudRates::FOUR);
    master.setPincode("1234");

    ///< Set the module to make pair with the other Bluetooth module (specified address), 
    ///< instead of trying to connect to every Bluetooth device in the environment.
    master.setConnectMode(0);

    ///< Communication role is master.
    master.setRole(1);

    ///< Reset the HC-05.
    master.reset();
    master.initSPP();

    ///< 98D3,31,FC7389 is the device ID of our HC-06 slave.
    const char* deviceID = "98D3,31,FC7389";
    
    ///< Users should change this if there device has another ID.
    master.pair(deviceID);
    master.bind(deviceID);

    ///< Establish a data connection.
    master.connect(deviceID);

    while (true) {
        char choice;
        ///< Packet size is 60 bytes.
        hwlib::string<60> command;
        hwlib::cin >> choice;
        hwlib::cout << choice << hwlib::endl;
        if (choice == '1') {
            command = "CN";
        } else if (choice == '2') {
            command = "OK";
        } else if (choice == '3') {
            ///< Make some dummy data.
            command = "Hello World\n";
        } else if (choice == '4') {
            ///< The user may want to reconnect if the connection is lost.
            master.connect(deviceID);
        }

        hwlib::cout << command << hwlib::endl;

        ///< Send a command to the slave.
        master.send(command);
    }
}
```

## Class Diagram
The HC-05 and HC-06 are build up as separate libraries, even they share a similar interface. Nick B stated that these classes cannot share a super class, as they are both build up using C++ templating. The differences between these templates are two big to bring them together. Further research has to be done in a next sprint to support his claim. It would be favorable to bring them together under one interface. Using polymorphism one may use the HC-05 and HC-06 with the same interface.

Note that the HC-05 can be used in master/slave mode, and the HC-06 only in slave mode.

### HC-05
![](img/class-diagram-hc05.png)

### HC-06
![](img/class-diagram-hc06.png)

## Tests
A lot of functions of both the HC-05 and HC-06 can not be unit tested, because they are hardware dependent. For example, the setName() function will only update the local variable after successfully updating the actual name of the hardware module. As this is not connected during testing, the name will not be updated. The same goes for setPincode().
There is also an issue with the setBaud() and setParityCheckMode() functions, which require a value from their own enum classes, which are then incorrectly mapped (in reverse) to their values. So if, for example, you were to call setBaud(HC05::BaudRates::ONE), the baudrate will not take the lowest available, but the highest. The same issue arises with setParityCheckMode().
As the tests currently fail because the code is incorrect, they are not yet merged into development or the master, they are still on a [separate branch](https://github.com/R2D2-2018/BLUETOOTH/tree/development-hotfix-add-tests).

## Development Log
### Delivery sprint
In this period, the module must be made ready for the final release. This includes improving the documentation. When Willem and Wiebe started with this process, it stood clear that the HC-05 part of the end product was not up to standards. There wasn't any wiki software documentation available for the software communication to the HC-05 module. In the relatively short period of three days, we tried to bring it up to (code) documentation standards as much as possible.
Willem has written unit tests, and discovered more underlying problems within the library. Unfortunately, we couldn't bring up the code implementation up to standards to fix these tests, as the risk of breaking changes is too significant. However, we did place the desired changed under the [functionality](#target-functionality) section.

### Sprint 6 (team 4):
This sprint we introduced some new hardware to the project. We decided to start developing for the HC-05 as well because the HC06 is only capable of being in a slave-loop, so we couldn't connect to other clients. Because of time constraints we have decided to copy most of the basic functions used by the HC-06, but the responses of the HC-06 are different as well as the commands. We've added all the functions needed to connect to another slave but only partly implemented the ability to search. The reason for this is that we had disected the string and by returning the string and looking at it via the console has the same effect with less work involved. We also had to use a transistor to switch the voltage to the HC-05 on and off, because the switching to and from the AT-command mode requires the chip to reset its power. We implemented the transistor after the chip to let it function as a switch with the 5V output of the arduino. See the picture below to see the current wiring.
Besides the new hardware all the backlog items of last sprint and the newly added where finished thus the module also finished all the functionality in the should do on the Trello board (the new class diagram has been added to the current state).
Because there was some extra time we (team 4) made a demo program for connection the Bluetooth module with an other module via UART. In the [demo code](https://github.com/R2D2-2018/BLUETOOTH/tree/demo-movingplatform) found on its own branch (this should not be merged) the Bluetooth module is used to control the moving platform via (for example) a mobile phone.

HC-05
![](https://trello-attachments.s3.amazonaws.com/5af15ae0e0072f59594785d4/5b2cd69ddeb444cd562c8286/3e089c7bcdcf59a6d1c36c1ddae59e26/fotokabels.jpeg)


### Sprint 5 (team 4):
This sprint the connection with the HC-06 Bluetooth device was worked on. Because the c-style string where replaced with hwlib::strings we had to use templates for string size and can no longer use virtual functions overrides. Without these overrides there is no longer a need for the Bluetooth super class, thus it is removed.
The HC-06 class now has an implementation for setting the pin, baudrate and name. A testCommunication method for the class was also implemented.
[[img/ClassDiagramBluetooth.png]]

### Sprint 4 (team 3):
* Getting travis to work (incomplete)
* Tests
* Clean up code
* Fixed Bluetooth inheritance issue
* Updated class diagram

### Sprint 3 (team 3):
* Extended Bluetooth interface and derived class
* Updated Trello to the new standard
* Setup UART connection to Bluetooth chip
* Fixed .gitignore

![Class Diagram Bluetooth](https://s22.postimg.cc/b5ho2zdkx/Class_Diagram_Bluetooth.png)

### Sprint 2 (team 3):
* Fixed Bluetooth build environment 
* Updated Trello to the standard
* Bluetooth interface class

### Sprint 1 (team 3):
* [Stub class](https://trello.com/c/9wHZOajP/9-stub-version-of-the-classes)
* [Initial class diagram](https://trello.com/c/e3lS2kv6/10-initial-class-diagram)
* [Documentation](https://trello.com/c/Rp0fRRNS/12-doxygen-documentation)

## Research Summary
This module allows for Bluetooth connectivity with third party devices. A developer utilizing this module may communicate with any Bluetooth-enabled third party device as per the Bluetooth protocol. In theory, two or more of these modules could very well be capable of inter-communicating, but it is generally advised to use the data communication module for that instead, as it provides you with higher transfer rates, bigger practical ranges and more flexibility during development; these conclusions have been made during our research.
Bluetooth has a measured practical transfer rate of 30.50 kbps. 
Furthermore, It has a practical range of 5 meters before losing signal. 
One other conclusion we made, however, is that Bluetooth may use less power than Wi-Fi when used sporadically. The HC-05 ZS-040 Bluetooth module uses up to 40 mA, around 20 mA when in use and 3 mA when idle, which translates to 200 mW, 100 mW and 15 mW respectively, while the ESP-12S Wi-Fi module uses around 60 mA (200 mW) and approximately 20 mA (60 mW) when connected to an AP. Bluetooth Low-Energy mode, as the name implies, may use even less power so. 