Trello link: https://trello.com/c/yQT8ARSN/64-data-communications

# Module
## Description
The communication of data between one hardware component and another hardware component. Data is sent as a packet - also called a frame - consisting of a header, data payload and a trailer. Frames must be send reliably and they must be checked on corruption. Corrupted frames must be discarded.

- Data is encapsulated in a frame, containing a checksum for error detection.
- Data is sent to a receiving hardware component.
- The frame is decapsulated and the data is verified via the checksum.

Source: Trello

## Functionalities

To be filled in.

## Required Hardware

- ESP-WROOM-32 microcontroller (intergrates both Wi-Fi and Bluetooth

Memory addresses are mapped out specifically for this particular module in the form of enumeration lists. Using these with something else besides the ESP-WROOM-32 may result in undefined behavior, or something that doesn't work at all.

# Development Log

## Scrum sprint 1:
The first sprint has been very short. This means that not a lot has been done in reality.
First tasks were to setup the toolchain (ESP-IDF) and the ESP32 itself. 
Later, I got parts of the GPIO working, including the LED.
The only real progress of this sprint is the LED class.

UML class diagram of the current classes:

![](https://i.imgur.com/76vcxW5.png)

## Scrum sprint 2:
Two new enumeration lists have been made to map out the ESP32's memory blocks and registers, called MemoryBlock and Register respectively.

The Enumeration lists have not been fully written out in the class diagram as that would make them too long. It is a long list of memory addresses with their corresponding names as is described in the technical datasheet of the ESP-WROOM-32. In the case of the MemoryBlock enum the listed memory addresses are those of the starting and ending addresses of the available memory spaces. Reserved addresses are not listed.

UML class diagram of the current classes:

![](https://i.imgur.com/9QRiDgN.png)

## Scrum sprint 3:
Working on the SPI bus has brought up the conclusion that the SPI bus it too unreliable for usage in this module.
The vertical slice has been scraped in favor of researching a more usable bus. 

After researching for a while, the I2C bus has been selected for usage in the module. Next slice will be used to write an interface and abstraction for the bus. There will be a seperate interface for the Arduino and ESP32.

# Research Summary

Wireless communication in general is not the most reliable way of communicating; however, it does allow for much more mobile applications when compared to wired communication. Using an experiment we determined the fastest way for performing wireless data communication, while maintaining full data integrity. We tested Wi-Fi and Bluetooth. We had originally planned to test Zigbee, which proved to be impossible given our circumstances. (refer to section 5.4 of the research document for more information.)
From the experiments we performed and the research we did we found that Wi-Fi outperformed Bluetooth in the categories of transfer rate, practical range and data integrity.
The use of Wi-Fi resulted in an average data transfer rate of 1.33 Mb/s, while testing in a room of 15 by 11 meters. See the heatmap below for the transfer rates over the entire area.

![](https://i.imgur.com/2xEIQZr.png)

When placing two ESP32 juxtaposed to one another, a transfer rate of 2.8 Mb/s is maintained over 10 meters. After 10 meters, the transfer rate drops dramatically.

The use of TCP guarantees a greater amount of data integrity whilst causing more overhead in comparison to protocols such as UDP. The result is a lower data transfer rate than UDP.

Since Wi-Fi guarantees the highest transfer rate over an area, in addition to the support of the TCP (Transmission Control Protocol) to guarantee data integrity, we recommend Wi-Fi over Zigbee and Bluetooth. 
