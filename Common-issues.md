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
<br>**Solution**: Add MinGW/msys/1.0/bin to enviroment variables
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

# C++