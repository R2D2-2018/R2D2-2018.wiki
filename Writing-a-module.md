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