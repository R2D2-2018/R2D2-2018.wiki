This page is meant for those errors that took way to long to solve.
When adding a common issue please follow the following template:

<br>**Platform**: Linux / Windows
<br>**Category**: C++ / BMPTK++ installation (or any other category)
<br>**Error message**: The error message you got
<br>**Description**: When did the error occur / what where you trying to do.
<br>**Solution**: The solution to the problem
***


# BMPTK++
<br>**Platform**: Linux
<br>**Category**: BMPTK++ build for arduino
<br>**Error message**: fatal error: stdint.h: No such file or directory
<br>**Description**: Trying to build with BMPTK++
<br>**Solution**: Make sure arm-none-eabi-newlib is installed
***

<br>**Platform**: Linux
<br>**Category**: BMPTK++ flash to arduino
<br>**Error message**: bossac: extra arguments found
<br>**Description**: Trying to flash written code to an arduino
<br>**Solution**: Make sure BOSSA 1.7 is installed.
***

<br>**Platform**: Windows
<br>**Category** BMPTK++ generate
<br>**Error message**: make not found
<br>**Description**: MINGW is in path but not recognised if called by make
<br>**Solution**: Hotfix: Rename mingw32-make.exe to make.exe. Make sure to back up original file
***

<br>**Platform**: Windows
<br>**Category**: BMPTK++ build for arduino
<br>**Error message**: Detecting CXX compiler ABI info - failed
<br>**Description**: Trying to perform the `create` or `generate` command in bmptk++
<br>**Solution**: Remove all files located in the build folder. Then execute the following command in cmd (not in a mingw32/mingw64 environment):

`cmake .. -G"MinGW Makefiles"`
***

<br>**Platform**: Windows
<br>**Category**: BMPTK++ create
<br>**Error message**: failed to detect the gcc(not precise error)
<br>**Description**: Failing to detect compiler when trying to create a module 
<br>**Solution**: Add MinGW/msys/1.0/bin to environment variables
***


# CMake
<br>**Platform**: Windows
<br>**Category**: BMPTK++ build for arduino
<br>**Error message**: cmake_check_build_system error 1
<br>**Description**: Trying to perform the `make` command in the build folder of a module
<br>**Solution**: Remove all files located in the build folder. Then execute the following command in cmd (not in a mingw32/mingw64 environment):

`cmake .. -G"MinGW Makefiles"`

After executing this command, try to run the `make` command again.
***
<br>**Platform**: Windows
<br>**Category**: BMPTK++ build for arduino
<br>**Error message**: sh.exe can not be in path
<br>**Description**: MinGW installation interferes with CMake file generation.
<br>**Solution**:
1. Replace {build-environment}\toolchain\targets\arm32\cm3\atmel\sam3x\sam3x8e\flashscripts\arduino_due.cmake with [arduino_due.cmake](https://pastebin.com/HA5w2tj1)
2. Clean the build/ directory in your module (remove all files, not make clean)
3. Run `cmake .. -G"Unix Makefiles"` in build/
4. Replace .vscode/tasks.json with [tasks.json](https://pastebin.com/tbsXUcNd)
***

<br>**Platform**: Windows
<br>**Category**: CMake
<br>**Error message**: CMake Error at C:/ti-software/R2D2/Build-environment/toolchain/targets/arm32/cm3/atmel/sam3x/sam3x8e/sam3x8e.cmake:28 (add_executable):
  Syntax error in cmake code when parsing string
    C:\ti-software\R2D2\Build-environment/toolchain/targets/arm32/cm3/atmel/sam3x/sam3x8e/deps/startup_sam3xa.c
<br>**Description**: Error while running `cmake .. -G"Unix Makefiles"` in build/
<br>**Solution**: Edit the file an replace all `${toolchain}` stings to direct path
***

# vs code

<br>**Platform**: Linux / Windows
<br>**Category**: vs code intellisense
<br>**Error message**: WDT is undefined / name followed by '::' must be a class or namespace name
<br>**Description**: c_cpp extension gives errors on WDT and hwlib::target, but building is still possible.
<br>**Solution**: Update the defines for your platform in [c_cpp_properties.json](https://github.com/R2D2-2018/R2D2-2018/wiki/c_cpp_properties.json) (located in your .vscode folder in the module). *Note*: if you are missing the defines it could be that you are missing other settings.
***

<br>**Platform**: Windows
<br>**Category**:
<br>**Error message**: process_begin: CreateProcess(NULL, stty 1200 -F /dev/COM3, ...) failed.
<br>**Description**:
<br>**Solution**:
1. Replace {build-environment}\toolchain\targets\arm32\cm3\atmel\sam3x\sam3x8e\flashscripts\arduino_due.cmake with [arduino_due.cmake](https://pastebin.com/HA5w2tj1)
2. Clean the build/ directory in your module (remove all files, not make clean)
3. Run `cmake .. -G"Unix Makefiles"` in build/
4. Replace .vscode/tasks.json with [tasks.json](https://pastebin.com/tbsXUcNd)
***

# C++
<br>**Platform**: Linux(Ubuntu)
<br>**Category**: C++
<br>**Error message**: undefined reference to symbol 'pthread_create@@GLIBC_2.2.5'
<br>**Description**: Using <thread> or <p.treath> library of c++ will result in a error
<br>**Solution**: Ensure this code is present somewhere at the beginning at the file "CmakeList.txt". This is to ensure the library will work correctly with the build environment 
Code:
SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11 -pthread")
***

# Travis

<br>**Platform**: Travis
<br>**Category**: Continuous Integration
<br>**Error message**: g++: error: unrecognized command line option ‘-std=c++14’
<br>**Description**: build error that causes travis to decline the commit (example: [link to failed commit](https://travis-ci.org/R2D2-2018/TEMPERATURE/builds/383140035?utm_source=github_status&utm_medium=notification))
<br>**Solution**: Update your [.travis.yml](https://github.com/R2D2-2018/Build-environment/blob/development/modules/template-arduino/.travis.yml) file in the module folder

<br>**Platform**: Travis
<br>**Category**: Continuous Integration
<br>**Error message**: fatal error: hwlib.hpp: No such file or directory
<br>**Description**: The git clone is not recursive so the submodule hwlib is not cloned.
<br>**Solution**: Update your [.fetch-build-environment.sh](https://github.com/R2D2-2018/Build-environment/blob/master/modules/template-arduino/.fetch-build-environment.sh) file in the module folder

# Hwlib

<br>**Platform**: Template-arduino
<br>**Category**: Hwlib include error
<br>**Error message**: hwlib.hpp not found
<br>**Description**: Hwlib submodule is not pulled into ${build-environment}/libraries
<br>**Solution**: Run `git submodule update --init --recursive` in the root directory of your build-environment

# Testing

<br>**Platform**: Linux/Ubuntu
<br>**Category**: Clang-format-compare error
<br>**Error message**: OSError: [Errno 2] No such file or directory
<br>**Description**: While running the test.sh shell the clangformat_test fails, because it doesn't recognize the clang-format tool.
<br>**Solution**: First run `sudo apt install clang-format` to install clang-format, afterwards run `sudo ln $(which clang-format-6.0) $(dirname $(which clang-format-6.0))/clang-format`, this should link clang-format to clang-format-6.0.

# Putty

<br>**Platform**: Windows
<br>**Category**: Commandline
<br>**Error message**: No newline
<br>**Description**: Newline (\n) does not work and makes the output unreadable.
<br>**Solution**: open putty.exe and select terminal in the menu. Check Implicit CR in every LF