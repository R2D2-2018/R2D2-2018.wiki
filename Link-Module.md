# Link Module
## Description
The Linkmodule is the core module for communications. It is designed to handle all wired communications between modules in R2D2. It is the de-facto communications standard for sending and retrieving commands in R2D2.

### Commands:
> These commands are sent to the master module from slave modules<br> 
> The master module represents the link module

`waitForAddress(): void`
Blocks operations of the calling slave until the linkmodule dispatches an integer for the slave to use as identifier. This function must exit successfully before a module may begin operation.

`pushData(data: DataFrames): void`
Puts the array of DataFrames on the I2C bus with recipient ID of the link module. 

`pullData(frames: Integer, timeout: Milliseconds = 100): DataFrames`
Polls the I2C bus until the provided amount of frames with incremental frame id's with the slave MCU's ID were provided by the master.

## Functionalities
- Dispatches addresses to slave modules
- Tunnels communication between modules

## Final Product Required Hardware
- I2C Bus
- Arduino Due
- Slaves (any other module)

## Currently Required Hardware
- UART Line
- Arduino Due
- Slaves (any other module)

# RSC - R2D2 Simple Config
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

# Development Log

## Sprint 1
In sprint 1 we research the best way for the link modules to communicate with different other modules. The platform on which we build the link module should be specified and also how the other modules should be formed to achieve a platform where robots for a specific task can be created whit in a very short period of time.

## Sprint 6
### I2C Hwlib Limitation
During development of the proof of concept developed by Julian it was found out that the hwlib used by R2D2 developed by W. van Ooijen does not support I2C as a slave. This means it is not directly possible for the link module to use I2C as the communications protocol.
(Source: Wouter van Ooijen)

### Short Term Solution
For now, UART will be used to communicate between the master and slaves. The link module’s interface is designed for expansion with, for example, I2C.

### RSC
Wrote a detailed explanation about RSC and how it should function. It can be read under heading "RSC - R2D2 Simple Config"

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
