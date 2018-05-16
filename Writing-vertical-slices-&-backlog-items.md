# Product backlog
>  The product backlog comprises an ordered list of requirements that a scrum team maintains for a product. It consists of features, bug fixes, non-functional requirements, etc.—whatever must be done to successfully deliver a viable product. The product owner prioritizes those product backlog items (PBIs) based on considerations such as risk, business value, dependencies, size, and date needed.
>
>Source: [wikipedia](https://en.wikipedia.org/wiki/Scrum_(software_development)#Product_backlog)

Every module for this project will be developed according to the Scrum style. The Trello board for each module will consist of various backlog items.
An item on the backlog items list has the format of a user story. These user stories are placed on the Trello board under the `User Stories` list.
<br><br><br><br>
# User story
>In software development and product management, a user story is an informal, natural language description of one or more features of a software system. User stories are often written from the perspective of an end user or user of a system. They are often recorded on index cards, on Post-it notes, or in project management software. Depending on the project, user stories may be written by various stakeholders including clients, users, managers or development team members.
>
>Source: [wikipedia](https://en.wikipedia.org/wiki/User_story)

### User story requirements
<sup>A user story that does not follow these requirements may not be considered a user story and may not be placed on the product backlog.<sup>

Each user story must have a discrete and short description<br>The user story must be written from the end-user's perspective, conforming to the following structure:<br>_"As a (role) I want (something)[optional: so that (benefit)]."_<br>This phrase must be shorter than 50 words. Any user story longer than 50 words should be reevaluated to see if it can be split up in several smaller user stories.
>Example: As a user, I want to be able to read the environmental temperature in degrees Celcius and Fahrenheit in real time, so that I can control this unit more accurately.

# Story Points
Every backlog item should have a story points.<br>Give your user story a Story Point from 1 to 10. The story point will be between square brackets behind the title of the backlog item. Base your decision on the expected time consumption and the assumed complexity of the user story. 
*The amound of point will differ for different engineers so the amound of story points you burn can't be taken as a mesurement of how good you function as an engineer.*

# Backlog item template
Backlog items are features that together define a vertical slice.
They are based on User Stories and should be developed on a feature branch (as specified in the Development Workflow).

Backlog items should be defined as followed:

vs*-{feature-name**}[story points]   
----
          
Description:
----
Describe the backlog item in User story from "as an user I want this so I can do that".
Example: As an user I want the sensor data to be seen through the serial port to see the current temperature of the room.

Reasoning:
----
The reason why this backlog item is made and the hight of the story points.
Example: This backlog item is to make a start on the temperature sensor class which will later contain outputs for multiple temperature units.

Implementation
----
Description on how the item will be implemented detailing classes and functions.
Example: In the class TempSensor the function getTemprature(hwlib::target::pin_in inpin) will be made which will get the data using the SpiProtocol class for the function getRegister(int register).

Task Checklist
----
The different task that need to be done to finish this backlog item.

Definition of Ready checklist
----
Can be Coppied from the wiki information page of [DoR](https://github.com/R2D2-2018/R2D2-2018/wiki/Definition-of-Ready).

Definition of Done checklist
----
Can be Coppied from the wiki information page of [DoD](https://github.com/R2D2-2018/R2D2-2018/wiki/Definition-of-Done).

 *= number of vertical slice
**= the features will be branched as feature-{feature-name}. More info on this on the development workflow page.

# Vertical slice template
Vertical slices contain the various amount of backlog items that define the vertical slice.
When all of the backlog items are done, the slice is done as well. After the review (if the slice has been accepted by the board), a pull request is made by the scrum master towards the master.

Vertical Slices should be defined as followed:

vs*-Vertical Slice            
----

Description:
----
What are you going to deliver? This is what I made, this is what I put into it, this is what I get.
Example: I made a gun that sends byte signals through a infrared LED and is able to recieve it through a infrared reciever.

Features:
----
List of features this slice will contain

- feature 1 and its limitations
- feature 2 and its limitations
- feature 3 and its limitations

Input:
----
What and how input is requested from the module. communication to the module. Use precise and complete terms. Describe what and how input is given to the module.
Example: The abstract car class will be driven through the following serial port commands: Typing "left" in the serial port turns the wheels by 45 degrees, typing "right" in the serial port turns the wheels by -45 degrees.

Output:
----
What and how output is given from the module. communication to the module. Use precise and complete terms. Descibe the format/nature in which the output is given.
Example: The speed of the car is printed in the serial port every 5 seconds as an interger.

Backlog Items:
----
A list of backlog items that are part of this vertical slice in a checklist. The items in the checklist are direct links to said backlog items.

![](https://imgur.com/a/YlTps3V)

*= number of vertical slice