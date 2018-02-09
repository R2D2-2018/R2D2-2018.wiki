# Writing a module
## Table of contents
- <b>Module definition</b>
- <b>Defining and documenting a module</b> 
	- <b>Exposed Interface</b>
	- <b>Exposed States</b>
	- <b>Internals</b>
- <b>Programming a module</b>
	- TODO
<br><br><br><br>
# Module definition
> A module is a self contained, atomic instance on which operations can applied to provide information for actors, read information from actors or alter the real world mechanically.
### Module requirements <sub>Modules must be:</sub>
- Well described<br>
The description of a module should contain what the module does and preferably how it works. The input necessary for the module (for example a image for object recognition) should be described. The data or actions that the module outputs should be described.

- Self contained<br>
Modules may not rely on the existence of another module.

- Indivisible<br>
Modules must not be able to be split into two or more modules and still be able to conform to all module requirements.

- Results wielding<br>
All operations on a module's interface must wield an effective result. It must alter the state of the module,  the state of the real world or mutate information.
<br><br><br><br>
# Documenting a module

## Interface
> Within the software and hardware domain, an interface is a border between two or more components of a system. This border provides a manner of communicating between these components and allow collaboration between sub-systems. The communication can be between software components, hardware components, external devices and humans. 

R2R2 builds products for consumers in a modular fashion. Every module has an interface. Else there is no way to communicate with said module. This interface must be documented rigorously in order to prevent miscommunication on how the module works and how it expects it's I/O.

### Documentation requirements
- TO BE DETERMINED
<br><br>
## States
> Many systems are nonlinear systems with which continuously provide the same behavior on inputs. These systems are described as stateful if it is designed to react differently on new interactions based on previous interactions.

Some modules in R2D2 are stateful. In ultimate technical detail almost all devices have some sort of mechanical or electrical state. When documenting a module's interface these states have to be documented. All operations that can be applied on a module have preconditions and postconditions. 

### Documentation requirements
- TO BE DETERMINED
<br><br>
## Internals
> Internals of a system are the parts it consists of, the elements which provide the interface of the system interactivity and functionality.

### Documentation requirements
- TO BE DETERMINED
<br><br><br><br>
# Programming a module
TODO