Todo:

## Tools for developing modules  
### BMPTK++
This is a build environment originally made by Chris Smeele and Robert Bezem as an alternative to BMPTK. BMPTK++ enables you to develop and build projects on Linux machines using cmake. Cmake is cross platform so it should also work on Windows machines ( not verified ). BMPTK++ is compatible with Wouter van Ooijen's hwlib.
Setting up the BMPTK build environment is relatively simple: simply decompress the ZIP file and you will have everything you need to get started.

**Creating a new project**
1. Inside the Build_environment directory you will find a Python script called `bmptk++.py`
2. Open a terminal and type in: `python3 bmptk++.py`. An interface with command line will appear.
3. Type in: `create`. It will prompt for a module name.
4. Type in the name of the module you would like to create. Using the module name "test" is reserved.
5. BMPTK++ will ask you for which platform you will be developing your module: `arduino`, `pi`, or `pc`. Type in the name of the platform you want to develop for.
6. type in: `generate` to generate the build directory for your module.

**Editing code**
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/src`. You will find your .cpp and .hpp files there.

**Including hwlib to your code**
1. Open the file you want to include hwlib in
2. `#include "wrap-hwlib.hpp"`

**Build project**
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make`.

**flash project to arduino**
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make flash`.

**Clean project**
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make clean`.

## Open serial port
Prerequisite: putty is installed and the executable is accessible via PATH

Windows:
```bash
putty -serial /dev/ttyACM0 -sercfg 8,1,19200
```
Linux:
```bash
sudo putty -serial /dev/ttyACM0 -sercfg 8,1,19200
```