# Link Module
## Description
This module will be the brains of the robot, it will take multiple other modules and create a specialiced robot for a specifiek job. 

## Functionalities
* Can perform pre-programmed tasks by utilizing other modules


## Required Hardware
* Raspberry Pi v3

# Development Log

## Sprint 1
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
