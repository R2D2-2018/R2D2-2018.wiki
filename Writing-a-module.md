# Module definition
> A module is a self contained, atomic instance on which operations can applied to provide information for actors, read information from actors, alter the real world mechanically or be altered mechanically.

Modules have to be well defined before they may be implemented. A definition of a module is merely a description of what it is going to do and not how it is going to do it.
### Module requirements
<sup>Modules that do not abide to these requirements may not be placed under the *Modules* and *Modules to be refined* lists</sup>

**Modules must be:**
- Self contained<br>
Modules may not rely on the existence of another module or external hardware.<br>Id est, a module must not have composite relations with other modules.

- Indivisible<br>
Modules must not be able to be split into two or more modules and still be able to conform to all module requirements.

- Results wielding<br>
All operations on a module's interface must alter the state of the module, the state of the real world or mutate information.
<br><br>
### Trello module description requirements
<sup>Modules that do not abide to these requirements may not be placed under the *Modules* list</sup>

**Trello descriptions must have a:**<br>
The module description and interface descriptions both need to be placed in the module card description on Trello.
A bullet list has to be used to list the input and output.
- Description<br>
Modules must be briefly described. The description must tell something about it's applications and what it must and must not do.

- Interface description<br>
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:<br><br>**Input**<br> The input description contains all data or actions that is necessary for the module to react to and work with.
This includes the input it can get from other modules, e.g. The turn speed the motor controller should use.
But it also includes input like timers or temperature.
<br><br>**Output**<br> The output description contains all data or actions that the module outputs. This includes the data a camera outputs, the LEDs that turn on, the input on the screens, etc.<br><br><sup>All interfaces must have inputs _and_ outputs</sup>

#### Trello module description template
```
## Description
{Brief description}

## Input
- {Input0}
- {Input1}
- {InputN}

## Output
- {Input0}
- {Input1}
- {InputN}
```

<br><br><br><br><br><br>
# Module documentation
The documentation of a module must be able to be found on the R2D2 wiki.
### Module page requirements

1. Module description (up to date)
2. Target Functionality, current functionality (as described on Vertical Slice of module)
3. Required Hardware
4. Pin layout diagram (fritzing)
5. Software dependencies + install/user guide
6. Class Diagram, including a description as can be found on the Pathfinding module wiki
7. Tests (Hardware tests require visual aid, for logic tests Travis logs and/or code excerpts are enough)
8. Dev log (Newest first)

## Module page template [WORK IN PROGRESS]

The following template should be used to document the modules on the wiki.

`## Description`

`This part describes the goal of the module, briefly describing what it should be capable of. It mentions what hardware and software is necessary for implementing the module.`

`## Functionality`

`### Target functionality`

`This part describes what the module should be capable of when completely finished. This should contain all function calls as described in the 'Should do' of the Vertical Slices.`

`### Current functionality`

`This part describes what the module should currently be capable of. This should logically contain all function calls from the 'Will do' and 'Does' as described in the latest finished Vertical Slice, as well as everything that was finished and delivered from the current Vertical Slice.`

`## Required Hardware`

`This part describes what hardware is necessary to implement the module. It should also describe all choices made that lead to that specific piece of hardware. Potential replacements and expansions should also be mentioned.`

`### Pin Layout Diagram`

`This part describes how the hardware should be wired to the microcontroller controlling it, ideally using a Fritzing diagram. If the hardware you're using is not available on Fritzing, it should be noted that there are a lot of third party resources for Fritzing models. Using this diagram, everyone should be able to get the module up and running without any modifications - the diagram should be concise and clear.`
`If the module you're describing runs in a desktop/laptop environment, this parahraph should not be necessary.`

`## Software dependencies`

`This part describes what extra software is necessary to use the module, i.e. OpenCV, but should also describe which version of the Build Environment should be used (Arduino, PC, etc.).`

`### Install and user Guide`

`This subparagraph should describe how and where this extra software should be installed, and how it should be set up to work with the module. If this requires special interaction with the build environment (i.e. different commands to generate the build files) this should be mentioned here as well.`

`## Class Diagram`

`This paragraph shows the class diagram, up to date with the functionality described earlier. It should contain a description of the class diagram, much like the one currently on [the Pathfinding wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Pathfinding#class-diagram).`
`If more diagrams are or should be made, they can be placed on the wiki under a new, seperate header specifying the type of diagram.`

`## Tests`

`This paragraph showcases all tests that prove that the current fuctionality works. For hardware tests, this could mean photos and/or videos, as can be seen on [the Temperature wiki page.](https://github.com/R2D2-2018/R2D2-2018/wiki/Temperature#evaluation). For logic tests, code snippets and links to Travis logs should be enough.`

`## Development Log`

`This is where the development log should go, followed by the Research Conclusion. Note that the order of the development log should be from newest to oldest sprint.`

## Interface
> Within the software and hardware domain, an interface is a border between two or more components of a system. This border provides a manner of communicating between these components and allow collaboration between sub-systems. The communication can be between software components, hardware components, external devices and humans. 

R2R2 builds products for consumers in a modular fashion. Every module has an interface. Else there is no way to communicate with said module. This interface must be documented rigorously in order to prevent miscommunication on how the module works and how it expects its I/O.

### Documentation requirements
- TO BE DETERMINED
<br><br>
## States
> Many systems are nonlinear systems which may provide varying outputs on the same inputs. These systems are described as stateful if it is designed to react differently on new interactions based on previous interactions.

Some modules in R2D2 are stateful. In ultimate technical detail almost all devices have some sort of mechanical or electrical state. When documenting a module's interface these states have to be documented. All operations that can be applied on a module have preconditions and postconditions. 

### Documentation requirements
- TO BE DETERMINED
<br><br>
## Internals
> Internals of a system are the parts it consists of, the elements which provide the interface of the system interactivity and functionality.

### Documentation requirements
- TO BE DETERMINED
<br><br><br><br><br><br>
# Programming a module
TODO