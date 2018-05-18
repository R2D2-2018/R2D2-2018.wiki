Trello link: https://trello.com/c/sS2CtCCr/76-temperature

# Module
## Description
This module will be able to measure the environmental temperature in Celsius. It should do so at given intervals. It sends a warning signal when the temperature reaches the given threshold.

The module measures the current environmental temperature at a given interval. The sensors are polled for their temperature values. A temperature threshold can also be set and once the threshold is passed the module sends out a warning.

## Functionalities
Returns the environmental temperature at set intervals.

## Required Hardware
The following hardware is required/used for this module:
- An Arduino DUE, used as microcontroller.
- A DHT22 Temperature(and Humidity) Sensor, for environmental temperature sensing.

# Development Log

## Sprint 1/2
Base build environment has been set up, along with the first vertical slice of the module.

### Slice 1
https://trello.com/c/1358suJk/3-vs1-setup-environment
The module contains a DHT22 sensor class that can be initialized with a data pin.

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

