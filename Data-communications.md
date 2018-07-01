Trello link: https://trello.com/c/yQT8ARSN/64-data-communications
Drive link: https://drive.google.com/drive/u/0/folders/1pzCBwN_h3DW226BdS8IEgRoNCh5zDlb1?ths=true
UML Class Diagram: https://drive.google.com/file/d/1o1BQQRucO1uXNlToAE3YVkknAxLFNfE5/view?usp=sharing

# Module
## Description
The communication of data between one hardware component and another hardware component. Data is sent as a packet - also called a frame - consisting of a header, data payload and a trailer. Frames must be send reliably and they must be checked on corruption. Corrupted frames must be discarded.

- Data is encapsulated in a frame, containing a checksum for error detection.
- Data is sent to a receiving hardware component.
- The frame is decapsulated and the data is verified via the checksum.

Source: Trello

## Functionalities
**I2C on the Arduino Due:** 

*I2C class in `src/I2C.hpp` and uses hwlib so needs to be build in the BMPTK toolchain*
* **Read**:
  * An I2C object can use the read() functions to read a single byte or multiple bytes of data from the connected device(s).
* **Write**:
  * An I2C object can use the write() function to write data to connected devices.
* **TWI Class**:
  * One template parameter is needed for the TWI class. 
  * The SPEED template parameter will indicate the speed of the I2C bus (max 400000)
* **I2C Class**:
  * One template parameter is needed for the I2C class.
  * The devAddress template parameter will indicate the address of the I2C device that has been attached.

**I2C pins used**
These pins are mapped on the Arduino due:
SCL is mapped on SCL1
SDA is mapped on SDA1

**I2C on the ESP32:**

*I2cEsp class is in `ESP/I2C_ESP32/main/I2C_ESP.hpp` and uses the ESP32 toolchain*
* **Master and slave mode**: 
  * When creating an I2cEsp object you have the option to set the operation mode to master. It is slave by default. Code for the master and the slave are separated from each other.
  * Master object : `I2cEsp master(sda, scl, portNum, true);`
  * Slave object : `I2cEsp slave(sda, scl, portNum);`
* **Read**:
  * An I2cEsp object can use the read() function to read data from the connected device(s). 
  * Data is saved to the dataBuffer when in slave mode.
  * Data is saved to rxBuffer when operating in master mode.
* **Write**:
  * An I2cEsp object can use the write() function to write data to the connected device(s).
  * Data is put in the dataBuffer when in slave mode.
  * Data is put in the txBuffer when in master mode.
  * Example: `master.write(master.getRxBuffer(), master.getRwBufferLength());`
    * The master writes the contents of it's receive buffer.
  * Example: `slave.write(data);`
    * The slave writes the contents of `data` into it's dataBuffer. The master can then read this.
* **print buffer contents**:
  * Using the printBuffer() function an I2cEsp object can print out the contents of a buffer.
  * Example: `master.printBuffer(master.getTxBuffer(), master.getRwBufferLength());`
  * Example: `slave.printBuffer(slave.getDataBuffer(), size);`
  * The I2cEsp class has getters for the data, transmission and receiving buffers, as well as the rwBufferLength member variable.

Example tasks can be found in `ESP/I2C_ESP/main/main.cpp`:
* masterAndSlave: master and slave mode on the same device
* master: master mode on one device
* slave: slave mode on the other device

**Examples Pin assignment:**
* Master:
  * sda: GPIO 18
  * scl: GPIO 19
* Slave:
  * sda: GPIO 25
  * scl: GPIO 26

**Examples Pin connections:**
* Connect GPIO 18 with GPIO 25
* Connect GPIO 19 with GPIO 26
* no need to add external pull-up resistors, driver will enable internal pull-up resistors.

## Current functionality
the ESP32 can connect to another device over I2C and set and get memory data.
	
## Required Hardware

- ESP-WROOM-32 microcontroller (intergrates both Wi-Fi and Bluetooth

## Pin layout
There are no pins used. Only the usb connector is used at this moment

## Dependecy
Memory addresses are mapped out specifically for this particular module in the form of enumeration lists. Using these with something else besides the ESP-WROOM-32 may result in undefined behavior, or something that doesn't work at all.
## Installing the ESP32 toolchain
To compile, flash and monitor data on the ESP-WROOM-32 you need to have the ESP32 toolchain installed.
NOTE: When using widows the commands need to be executed in the mingw32.exe window.
TIP: The documentation of this code is very bad and most error messages are hard to look up.

For this module the ESP toolchain has to be installed.

1. Download https://dl.espressif.com/dl/esp32_win32_msys2_environment_and_toolchain-20180110.zip (550MB)
2. Unzip `to C:\`
3. Start `C:\msys32\mingw32.exe`
Note this is a linux shell. use forward slashes
4. Run the following commands in mingw32
`mkdir -p ~/esp`
`cd ~/es`
`git clone --recursive https://github.com/espressif/esp-idf.git`
`cd ~/esp/esp-idf`
`git submodule update --init`
5. goto `C:/msys32/etc/profile.d/`
6. make a file called `export_idf_path.sh`
7. look for path with you user name. it should look like `export IDF_PATH="C:/msys32/home/user-name/esp/esp-idf"`
where user-name is your name.
8. open the `export_idf_path.sh` and add this line 
`export IDF_PATH="C:/msys32/home/user-name/esp/esp-idf"`
remember forward slashes.
9. Restart `C:\msys32\mingw32.exe`
10. Navigate to the esp folder from the module
`it should look something like `C:/ti-software/R2D2/Build-environment/modules/DATA_COMMUNICATIONS/ESP`
11. run `make menuconfig`
12. make the toolchain connect to the code

Everything should work as this is as much information I gathered.
unfortunatly mine did not work with this guide. 

## Class diagram
![image](https://user-images.githubusercontent.com/22635990/42139546-23674a56-7d90-11e8-9066-972939adaf2a.png)
https://user-images.githubusercontent.com/22635990/42139546-23674a56-7d90-11e8-9066-972939adaf2a.png

## Tests
Tests could not be completed as the esp-toolchain could not connect to our build envoirment.
This is known to work on linux but there is no documentation on the envoirment.
Only documentation on the toolchain form the ESP32 website.

# Development Log
## Sprint 7, team 3 
This sprint has been held in order to finalise the modules.

To finalise this module, some documentation edits were required.
In code:
[To be added when approved]

On wiki:
- Updated description
- Formatting
- Added functions to functionality list
- Updated install guide
- Reordering of certain segments

## Sprint 6:
In this sprint we started with testing Wifi on an ESP with the example code, and converting this code to object oriented cpp code. This caused lots of errors because the example code was using malloc and this had to be converted to the new keyword, sadly this causes memory leaks and we have yet to figure out where this is caused and how to fix this issue. The code (https://github.com/R2D2-2018/DATA_COMMUNICATIONS/tree/feature-vs4-wifi) compiles but when it is started it quickly enters some sort of bootloop.

We worked on I2C ESP to ESP communication and got sending data between two ESPs to work reliably. The class hierarchy has been changed, and lots of files/variables/classes have been renamed. Added doxygen documentation to reflect the new class hierarchy.

We had a backlog item to test the I2C protocol between an ESP32 and an arduino. We had to use code written by the last team for this, which wasn't documented extensively enough for us to understand the code properly. We tried to get their code to run but did not succeed. When ran it did seem to clear the buffer on the ESP32, but we didn't actually manage to print data to the screen. This probably has something to do with the template paramater required by the TWI template. 

UML Class Diagram:
<a href="https://imgbb.com/"><img src="https://image.ibb.co/iqcNVT/data_communicatie.png" alt="data_communicatie" border="0"></a>

## Scrum sprint 5:
The modules has been given to new people! We first had to get the tool chain to work on windows. We had some trouble with this be cause the tutorial given on the wiki doesn't fully work for windows. We spend some time in cleaning up the classes of I2cEsp because a lot of the code devilered by the last team was still in the development fase. We wanted to focus on getting started on the wifi functionality of this module but be cause we are working with a new toolchain the luring curve was to high to get stared with programming the wifi. So instead an empty class is created to at least have a full class hiargy

UML class diagram of ESP to ESP communication:
<a href="https://imgbb.com/"><img src="https://image.ibb.co/gyBXhy/data_communicatie.png" alt="data_communicatie" border="0"></a>

## Scrum sprint 4:
We have been working on implementing an I2C class for both the Arduino and the ESP32.

an I2C class has been written in `src/I2C.hpp` for I2C communication on the Arduino Due. I2C objects are able to read a single byte, or multiple bytes, and write data from/to device(s) on the I2C bus. The Hwlib library is used for pin assignment. The required pins are SDA for data and SCL for the serial clock.

An I2cEsp class has been written in `ESP/I2C_ESP32/main/I2C_ESP.hpp` for I2C communication on the ESP-WROOM-32. I2cEsp objects are also capable of reading and writing from/to device(s) using the I2C protocol. The ESP32 IDF I2C driver is used for pin assignment and general hardware configuration for the ESP-WROOM-32. It requires two pins; one for the SDA and one for the SCL.
For more information regarding the functionality of the I2cEsp class you can read 'Functionalities'.

A Two-Wire-Interface (TWI) has been written in `src/TWI.hpp' which must be integrated with the I2C class for the Arduino Due, but this has not been done (yet).

UML class diagram of current classes:

![](https://i.imgur.com/0OABhs4.png)

## Scrum sprint 3:
Working on the SPI bus has brought up the conclusion that the SPI bus it too unreliable for usage in this module.
The vertical slice has been scraped in favor of researching a more usable bus. 

After researching for a while, the I2C bus has been selected for usage in the module. Next slice will be used to write an interface and abstraction for the bus. There will be a seperate interface for the Arduino and ESP32.

## Scrum sprint 2:
Two new enumeration lists have been made to map out the ESP32's memory blocks and registers, called MemoryBlock and Register respectively.

The Enumeration lists have not been fully written out in the class diagram as that would make them too long. It is a long list of memory addresses with their corresponding names as is described in the technical datasheet of the ESP-WROOM-32. In the case of the MemoryBlock enum the listed memory addresses are those of the starting and ending addresses of the available memory spaces. Reserved addresses are not listed.

UML class diagram of the current classes:

![](https://i.imgur.com/9QRiDgN.png)

## Scrum sprint 1:
The first sprint has been very short. This means that not a lot has been done in reality.
First tasks were to setup the toolchain (ESP-IDF) and the ESP32 itself. 
Later, I got parts of the GPIO working, including the LED.
The only real progress of this sprint is the LED class.

UML class diagram of the current classes:

![](https://i.imgur.com/76vcxW5.png)

# Research Summary

Wireless communication in general is not the most reliable way of communicating; however, it does allow for much more mobile applications when compared to wired communication. Using an experiment we determined the fastest way for performing wireless data communication, while maintaining full data integrity. We tested Wi-Fi and Bluetooth. We had originally planned to test Zigbee, which proved to be impossible given our circumstances. (refer to section 5.4 of the research document for more information.)
From the experiments we performed and the research we did we found that Wi-Fi outperformed Bluetooth in the categories of transfer rate, practical range and data integrity.
The use of Wi-Fi resulted in an average data transfer rate of 1.33 Mb/s, while testing in a room of 15 by 11 meters. See the heatmap below for the transfer rates over the entire area.

![](https://i.imgur.com/2xEIQZr.png)

When placing two ESP32 juxtaposed to one another, a transfer rate of 2.8 Mb/s is maintained over 10 meters. After 10 meters, the transfer rate drops dramatically.

The use of TCP guarantees a greater amount of data integrity whilst causing more overhead in comparison to protocols such as UDP. The result is a lower data transfer rate than UDP.

Since Wi-Fi guarantees the highest transfer rate over an area, in addition to the support of the TCP (Transmission Control Protocol) to guarantee data integrity, we recommend Wi-Fi over Zigbee and Bluetooth. 
