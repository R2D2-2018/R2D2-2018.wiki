# Tools for developing modules
## IDE/Editor
For this project you are allowed to use any Makefile-based IDE/Editor (e.g., CodeLite, VS code, Vim) that can be used with the development workflow, but there will only be official support (and tech-support) for VS code.
See the [vs code setup guide](https://github.com/R2D2-2018/R2D2-2018/wiki/VS-code-setup-guide).

## Programming Language
For this project, only C++ will be used.

## BMPTK++
This is a build environment originally made by Chris Smeele and Robert Bezem as an alternative to BMPTK. BMPTK++ enables you to develop and build projects on Linux machines using cmake. Cmake is cross platform so it should also work on Windows machines. BMPTK++ is compatible with Wouter van Ooijen's hwlib.
Setting up the BMPTK++ build environment is relatively simple: simply clone the [Build-environment](https://github.com/R2D2-2018/Build-environment) repository. BMPTK++ requires the following software:
* [cmake](https://cmake.org/) (build tools)
* [Git](https://git-scm.com/) (version control)
* [arm-none-eabi development tools](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) V6-2016-q4 (Arduino toolchain)
* [Bossa](https://github.com/shumatech/BOSSA/releases) V1.7 (flash tool for Arduino due)
* [Python 3](https://www.python.org/)
* [Putty](https://www.putty.org/) (Used for serial port)
* (Windows-only) [MinGW] (for `make`, required for Arduino development)
* (Windows-only) MinGW MSYS - installed as a MinGW component via the MinGW utility tool

The last two items in the list above can be sipped for non-Windows platform. Also, note that some or all of the above programs are available as packages in most Linux distributions, and should be installed via your package manager if possible.

Before continuing, make sure that the following programs are in your `$PATH` or `%PATH%`:
* `cmake`
* `make`
* `arm-none-eabi-gcc`
* `bossac`
* `python3`
* `putty` (this is only required for a serial port)

You can check this by attempting to run them in a Terminal or command prompt. If any of them cannot be found, find the installation directory containing the program binary and add the directory your path.

See [this handy java page](https://www.java.com/en/download/help/path.xml) for instructions on adding directiories to the PATH environment variable.
(Note that you may need to re-log or reboot for changes to take effect, especially if you're on windows)

### Creating a new project
1. Inside the Build_environment directory you will find a Python script called `bmptk++.py`
2. Change directory to the Build_environment folder
3 Open a terminal and type in: `python3 bmptk++.py`. An interface with command line will appear.
4. Type in: `create`. It will prompt for a module name.
5. Type in the name of the module you would like to create. Using the module name "test" is reserved.
6. BMPTK++ will ask you for which platform you will be developing your module: `arduino`, `pi`, or `pc`. Type in the name of the platform you want to develop for.
7. type in: `generate` to generate the build directory for your module.

### Editing code
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/src`. You will find your .cpp and .hpp files there.

### Including hwlib to your code
1. Open the file you want to include hwlib in
2. `#include "wrap-hwlib.hpp"`

### Build project
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make`.

### flash project to arduino
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make flash`.

### Clean project
1. When inside the Build_environment directory: `cd modules/<NAME_OF_MODULE>/build`
2. Type in: `make clean`.

### Open serial port
Windows:
```bash
putty -serial COM8 -sercfg 8,1,19200
```
Linux:
```bash
sudo putty -serial /dev/ttyACM0 -sercfg 8,1,19200
```