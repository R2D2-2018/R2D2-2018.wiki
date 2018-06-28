## Description
The Linkmodule is the core module for communications. It is designed to handle all wired communications between modules in R2D2. It is the de-facto communications standard for sending and retrieving commands in R2D2.

## Functionality
### Target functionality
- Dispatches addresses to slave modules
- Tunnels communication between modules

`waitForAddress(): bool`
Blocks operations of the calling slave until the linkmodule dispatches an integer for the slave to use as identifier. This function must exit successfully before a module may begin operation.

`pushData(data: DataFrames): void`
Puts the array of DataFrames on the I2C bus with recipient ID of the link module. 

`pullData(frames: Integer, timeout: Milliseconds = 100): DataFrames`
Polls the I2C bus until the provided amount of frames with incremental frame id's with the slave MCU's ID were provided by the master.

### Current functionality
- Only dispatches addresses to slave modules
- No tunneling of communication between modules

`waitForAddress(): bool`
Blocks operations of the calling slave until the linkmodule dispatches an integer for the slave to use as identifier. This function must exit successfully before a module may begin operation.

`pushData(data: DataFrames): void`
Unimplemented

`pullData(frames: Integer, timeout: Milliseconds = 100): DataFrames`
There is code written for it, however it is not proven functional. Currently allocates a buffer in a pool for receiving items, expects a frame to receive. Actual frames have been received during development, but it was not extensively tested.

## Required Hardware
- UART Line<br>
Should eventually be an I2C bus, but hwlib does not support I2C as a slave, so for now UART is used.

- Arduino Due<br>
Arduino Due is an embedded platform capable enough for loading quite some things into memory and dispatching to I2C or UART. It also has a lot of IO pins.

- Slaves (any other module)<br>
Else there would be nothing to talk with.

### Pin Layout Diagram

#### Current
![Current Pin Layout](img/link-module-current-pin-layout.png)
<sup>Current Pin Layout Using UART</sup>

#### Target
![Target Pin Layout](img/link-module-target-pin-layout.png)
<sup>Target Pin Layout Using I2C</sup>

## Software Dependencies
**R2D2-2018 Arduino Build Environment**<br>
Link: https://github.com/R2D2-2018/Build-environment

**R2D2-2018 UART_LIB**<br>
Link: https://github.com/R2D2-2018/UART_LIB

**R2D2-2018 hwlib**<br>
Link: https://github.com/R2D2-2018/hwlib

### Install and user guide
Because this module needs to be able to debug both master and slaves modules, two separate build folders have to be added. One for the master and one for the slave, each with their respective sources, the majority of the sources is put in the `lib/` folder for ease of access. But not all is compiled for both the slave or the master, but some is shared.
The R2D2 build-environment supports assigning custom serial ports for flashing. It is unknown whether the build-environment officially should support port overloading. At the following commit: [Build-environment/435c536751](https://github.com/R2D2-2018/Build-environment/tree/435c5367518d04bf64a6e766270a0ce0b483e71d) it was done successfully.

It can be done by setting the `DEVICE_LOCATION` cmake variable. So for the ease of development ttyACM0 or COM3 is used for the master and ttyACM1 is used for the slave. The build files for this module in particular support the boolean "SRC_SLAVE" for using `src-slave/main.cpp` instead of `src/main.cpp`.

#### Generating `build/` folder:
Add folder: <br>
`mkdir build/ && cd build/`

Windows: It is not tested if this works, development has been done on a Ubuntu machine <br>
`cmake .. -DDEVICE_LOCATION=COM3 -DSRC_SLAVE=FALSE` <br>
Linux: <br>
`cmake .. -DDEVICE_LOCATION=ttyACM0 -DSRC_SLAVE=FALSE` <br>

#### Generating `build_slave/` folder:
Add folder: <br>
`mkdir build_slave/ && cd build_slave/`

Windows: It is not tested if this works, development has been done on a Ubuntu machine <br>
`cmake .. -DDEVICE_LOCATION=COM4 -DSRC_SLAVE=TRUE` <br>
Linux: <br>
`cmake .. -DDEVICE_LOCATION=ttyACM1 -DSRC_SLAVE=TRUE` <br>

#### Running the application:
Master: <br>
`cmake --target flash --build build/` 

Slave: <br>
`cmake --target flash --build build_slave/`

The above commands can be used by your IDE to flash the software to the Arduino Due, if your IDE supports custom commands

## Class Diagram

![Link Module Class Diagram](img/link-module-class-diagram.png)
<sup>The above class diagram explains how the link module's software is structured.</sup>

| Element       | Description   |
| :-----------: |---------------|
| << User Software >> | Has no meaning in regards to the link module, only used to express the communicating endpoint for other modules. |
| Slave Class | This is the top level layer of this module. All other classes are internal and not meant for direct invocations from external modules. Other modules should include the slave class into their software for the complete communication suite provided by the link module. |
| Frame Class | Used for variable sized communications. A frame exists out of a header, packages and footer in said order. A header contains the amount of packages is sent and the footer is used to verify that all packages have been sent for extra robustness. |
| Package Class | This class is used for sending and receiving the actual data bytes over UART. Functions names are quite self-explaining. |
| Address Class | Wrapper class for an uint8_t which is used for addressing over I2C (7 bits according to I2C standard). This class finds its purpose in easing the dynamic addressing traits of the link module. Implicit casting from and to an uint8_t is posssible. |
| DeviceType Class | Used for internal registration of the slaves of the master module. |
| Master Class | Contains subroutines for discovering slaves and communicating with slaves. Is used internally by the link module and should not be used by slaves that include the library files. |

### RSC - R2D2 Simple Config
RSC is the protocol used to distribute addresses to slaves of an assembly of modules. In the final product, modules have to obtain a unique address. This address cannot be hardcoded into the modules since this would create collisions when a robot uses, for example, multiple distance sensors. It also cannot be configured at only the link module's side, since each module must know its own address before it can receive messages. That is when RSC comes into place.

![R2D2 Simple Config Lifeline Diagram](img/r2d2-simple-config-lifeline-diagram.png)

<sup>The above lifeline diagram explains how the RSC procedure works.</sup>

#### Link module
The link module periodically broadcasts an available address, until all required modules have been configured by the technician.
#### Slave
The slave places the most recently broadcasted address into temporary memory. Once the address select pin is pulled down, the slave receives a confirmation signal for the broadcasted address and finalizes the address. Finalization is done by putting the temporarily stored address into EEPROM or flash memory. Once finalization is done this module is configured and ready to work with its assigned bus address, even after being fully powered down.
#### Address Select Pin
In order for the slave to know whether to use the last broadcasted address, a pin must be pulled down. That pin is the Address Select Pin or ASP. This pin can be pulled down to ground using a button or using a piece of hardware configuring the slaves.
#### Technician
This is the configuring unit for the link module. Since the link module cannot tell slaves with colliding addresses what address to use, the technician is required to do this. The role of the technician can also be done by a machine in mass production environments.

## Tests

### Tested Functions

The following functions are tested using unit tests and are guaranteed to work:
```cpp
void Frame::sendHeader(UARTLib::UARTConnection &os);
void Frame::sendFooter(UARTLib::UARTConnection &os);
bool Frame::receiveHeader(UARTLib::UARTConnection &is, uint64_t timeoutStamp);
bool Frame::receiveFooter(UARTLib::UARTConnection &is, uint64_t timeoutStamp);
constexpr bool calculateParity(uint8_t b);
template <bool EVEN_PARITY> constexpr bool _calculateParity(uint8_t b);
```
The following functions worked during development and are highly expected to work:
```cpp
// Unit tests can be written for the following functions:
void Address::broadcast(UARTLib::UARTConnection &os) const;
bool Address::receive(UARTLib::UARTConnection &is, uint32_t timeoutUs);
void Address::confirm(UARTLib::UARTConnection &os);
void Master::discoverSlaves();
T *ObjectPool::allocateBlocks(const uint32_t n);
void ObjectPool::deallocateBlocks(const T *ptr);
void Package::sendPackage(UARTLib::UARTConnection &os);
bool Package::receivePackage(UARTLib::UARTConnection &is, uint64_t timeoutStamp);
bool Slave::waitForAddress(uint64_t timeoutUs);
inline bool waitForChar(UARTLib::UARTConnection &os, uint64_t timeoutStamp);
template <uint8_t BYTE_0, uint8_t BYTE_1> inline bool waitForHeader(UARTLib::UARTConnection &os, uint64_t timeoutStamp);
```
The following functions are untested or unimplemented and are expected not to work:
```cpp
void CircularBuffer::write(const T &element);
T &CircularBuffer::read();
void Frame::sendPackages(UARTLib::UARTConnection &os);
void Frame::receivePackages(UARTLib::UARTConnection &is, uint64_t timeoutStamp);
void Master::transmitBuffer();
void Master::receiveBuffer();
```

> (1) Trivial functions were omitted<br>
> (2) All the listed items reside in the LinkModule namespace

## Development Log
### Sprint 6
##### I2C Hwlib Limitation
During development of the proof of concept developed by Julian it was found out that the hwlib used by R2D2 developed by W. van Ooijen does not support I2C as a slave. This means it is not directly possible for the link module to use I2C as the communications protocol.
(Source: Wouter van Ooijen)

##### Short Term Solution
For now, UART will be used to communicate between the master and slaves. The link module’s interface is designed for expansion with, for example, I2C.

##### RSC
Wrote a detailed explanation about RSC and how it should function. It can be read under heading "RSC - R2D2 Simple Config"

### Sprint 1
In sprint 1 we research the best way for the link modules to communicate with different other modules. The platform on which we build the link module should be specified and also how the other modules should be formed to achieve a platform where robots for a specific task can be created whit in a very short period of time.

# Research Summary

Het doel van de Link module is om het mogelijk te maken om de andere modules, die binnen het R2D2 vallen, op een ‘Plug ‘N Play’ manier aan elkaar te kunnen koppelen zodat er een ‘complete’ robot ontstaat die voor een bepaald doel ingezet kan worden. Dit maakt het mogelijk om geheel modulair een robot op te stellen.  

## Scope

Stel dat een van de use cases van een robot eist dat de robot zich moet kunnen verplaatsen van het ene naar het andere punt, dan kunnen de modules die zorgen voor de path planning van de robot in combinatie met de transportatie module ( bv. rupsbanden of propellors ) aangesloten worden aan de Link module. De Link module zorgt alleen voor de onderlinge communicatie van de modules. De precieze diepte van de communicatie moet nog worden vastgesteld en wellicht zullen samenhangende modules samengevoegd moeten worden, denk hierbij aan de navigatie/objectdetectie/motor modules. Het doel van de Link module is niet om workload van de losstaande modules over te nemen maar om uitsluitend de communicatie tussen de boundary modules te regelen.

Omdat de modules vereisen dat er communicatie tussen een of meerdere Arduino Due(s) en Raspberry Pi(s) mogelijk moet zijn zal daar een passend communicatieprotocol voor gekozen moeten worden. Literatuuronderzoek bewijst dat I2C, SPI en Seriële communicatie mogelijk is tussen de microcontrollers. En wij kiezen in eerste instantie voor I2C.

In welke vorm de motor bijv. worden aangestuurd moet nog worden vastgesteld door het team dat aan het communicatieprotocol modules werkt.(dus bijv jason formaat of w/e  {goto:2,5} of goto: x=2y=5)(object detection module moet bijv. {objectsOn:{2,4},{5,6},{6,3}})

![I2c bus](https://howtomechatronics.com/wp-content/uploads/2015/10/How-I2C-Communication-Bus-Works.jpg)

Hwlib bevat een i2c interface dus er is geen extra library nodig.

De Link module is de master en zal zorgen voor al het dataverkeer. dat er geen parallelle communicatie is tussen modules. 

Voor het beheren van de data en controleren van nieuwe data zijn we nu uitgekomen op een variant van het update pattern. Dit moet dus nog worden uitgewerkt.

Voor elke aparte toepassing zal er wel een aparte controller geschreven moeten worden. deze controller is dus wel onderdeel van de link modules. De Link module fungeert dus ook als het brein van de robot.

Als hardware gaan we gebruik maken van een raspberry pi3 omdat het nog onbekend is hoeveel rekenkracht er nodig is en de pi3 je genoeg ruimte geeft hiervoor.

Mocht het nodig zijn om iets anders te gebruiken dan I2c zou dat als het goed is met minimale effort te doen zijn als de manier waarom data uitgewisseld wordt vast staat.

TODO: Vaststellen dat modules simpele commando’s moeten begrijpen.

TODO: Programma structuur op link module

TODO: Test opstelling maken

Bronnen:

https://howtomechatronics.com/tutorials/arduino/how-i2c-communication-works-and-how-to-use-it-with-arduino/

http://www.techbitar.com/how-to-network-many-arduinos-with-sensors-using-i2c.html

https://www.instructables.com/id/Raspberry-Pi-Arduino-Serial-Communication/
