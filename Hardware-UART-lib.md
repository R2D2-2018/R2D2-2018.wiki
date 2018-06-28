# Table of Contents
* [Description](#description)
* [Functionality](#functionality)
* [Required Hardware](#required-hardware)
* [Pin Layout Diagram](#pin-layout-diagram)
* [Software Dependencies](#software-dependencies)
* [Install and User Guide](#install-and-user-guide)
   * [Installation](#installation)
   * [User Guide](#user-guide)
      * [Example](#example)
* [Class Diagram](#class-diagram)
* [Tests](#tests)
* [Development Log](#development-log)

## Description
As UART communication is necessarily for at least two modules (robotic arm and robotic claw), scrum master Sam decided in cooperation with the board that the UART communication library should be available within the entire build environment. As hwlib do not support the three dedicated available UART controllers on the Arduino, we should implement it ourselves in the form of a library.
The library may not use a bit-banged solution, as it is not usable for higher baudrates (>9600) and results in a high CPU load.
By creating a universal UART library, the developers of other modules would no longer to write their own UART libraries and thus save a lot of time. Also, we can centralize the support.

The UART library is maintained by Wiebe ([@wvanbreukelen](https://github.com/wvanbreukelen)). If you have any questions concerning the use of this library, feel free to ask him.

Code is available in the [GitHub repository](https://github.com/R2D2-2018/UART_LIB).

## Functionality

### Current functionality
With the use of this library, users are able to:
- Send single bytes.
- Send multiple bytes.
- Send strings.
- Receive bytes.
- Use all available operators within ```hwlib::ostream``` and ```hwlib::istream``` classes.
- Select multiple (high-speed) baudrates for different applications.
- Use all three dedicated UART controllers available on the Arduino Due.
- Fake a UART hardware implementation for unit testing purposes.

### Target functionality
- Inject custom datapackets within a ```UARTLib::MockUART``` instance to make the UART library even more testable.

## Required Hardware
- Arduino Due board

## Pin Layout Diagram
![Fritzing diagram](https://i.imgur.com/ZgNViFs.png)

## Software dependencies
The software required for the [BMPTK++ build environment](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow#bmptk).

## Install and User Guide
### Installation
#### Step 1
To use the library, you will have to include it within your build environment. To do this, open a shell and execute the following commands within your build environment folder.
- ```git pull``` : updates the build environment itself.
- ```git submodule update --init``` : loads the submodules.

#### Step 2 
In your module, add the following to Sources.cmake
```
set (uart_lib ${build_environment}/libraries/UART_LIB)
include_directories (${uart_lib}/src)
```

Append the following lines to the file sources:

```make
${uart_lib}/src/mock_uart.cpp
${uart_lib}/src/uart_connection.cpp
```
Your Sources.cmake file will look something like this:

```make
# Libraries:

link_libraries (gcc)

set (hwlib ${build_environment}/libraries/hwlib)
include_directories (${hwlib}/library)

set (catch ${build_environment}/libraries/Catch2)
include_directories (${catch}/single_include)

set (uart_lib ${build_environment}/libraries/UART_LIB)
include_directories (${uart_lib}/src)

# Source Files:

set (sources
    ${uart_lib}/src/mock_uart.cpp
    ${uart_lib}/src/uart_connection.cpp
    src/wrap-hwlib.cpp
)
```

Then, again add the following statement to BuildModule.cmake
```make
set (uart_lib ${build_environment}/libraries/UART_LIB)
include_directories (${uart_lib}/src)
```


Append the following file to the file sources:
```make
${uart_lib}/src/hardware_uart.cpp
```

Your BuildModule.cmake file will look something like this:
```make
include (${build_environment}/flags.cmake)

set (uart_lib ${build_environment}/libraries/UART_LIB)
include_directories (${uart_lib}/src)

set (sources ${sources}
    src/main.cpp
    src/wrap-hwlib.cpp
    src/libc-stub.cpp
    ${uart_lib}/src/hardware_uart.cpp
)

add_definitions (-DBMPTK_TARGET_arduino_due
                 -DBMPTK_TARGET=arduino_due
                 -DBMPTK_BAUDRATE=19200)

set (cxxflags
    "-Os"
    "-ffunction-sections"
    "-fdata-sections"
    "-fno-exceptions"
    "-fno-rtti"
    "-fno-threadsafe-statics")

string (REGEX REPLACE ";" " " cxxflags "${cxxflags}")
set (CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${cxxflags}")
set (CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -nostartfiles -nostdlib -Wl,--defsym=STACK_SIZE=92160")

# The target chip that is compiled for:
include (${toolchain}/targets/arm32/cm3/atmel/sam3x/sam3x8e/sam3x8e.cmake)

# The flashscript used to flash the binary (optional):
include (${toolchain}/targets/arm32/cm3/atmel/sam3x/sam3x8e/flashscripts/arduino_due.cmake)
```

To use the library within your project, include the ```uart_lib.hpp``` header file:

```cpp
#include "uart_lib.hpp"
```

### User Guide
#### Example
The following piece of code gives a simple example of how to send a message & receive a messages using the hardware UART controller.
Notice that users may also use the ```UARTLib::MockUART``` object for unit testing purposes as the ```UARTLib::MockUART``` class is also a subclass of ```UARTLib::UARTConnection```. See the [class diagram](https://github.com/R2D2-2018/R2D2-2018/wiki/Hardware-UART-lib#class-diagram) for more information.

```cpp
#include "uart_lib.hpp"
#include "wrap-hwlib.hpp"

class ExampleUARTUser {
  private:
    UARTLib::UARTConnection &conn;

  public:
    ExampleUARTUser(UARTLib::UARTConnection &conn) : conn(conn){};

    unsigned int bytesAvailable() {
        return conn.available();
    }

    void sendSomething() {
        conn << "Hello World!\r\n";
    }

    uint8_t receiveSomething() {
        return conn.receive();
    }
};

/**
 * @brief Example for using the UART library, with and without real hardware access.
 * Use the one without hardware access (mock) for tests.
 */
int main() {
    WDT->WDT_MR = WDT_MR_WDDIS;

    namespace target = hwlib::target;

    ///< Wait a litle bit for proper initialization.
    hwlib::wait_ms(500);

    ///< Initialize a hardware UART connection, with a baudrate of 115200 and using RX1 and TX1 on the Arduino Due.
    UARTLib::HardwareUART connHw(115200, UARTLib::UARTController::ONE);
    ///< Initiailze a mock/fake UART connection. Use this one in your tests.
    UARTLib::MockUART connMock(115200, UARTLib::UARTController::ONE);

    ///< Create two dummy objects.
    ExampleUARTUser uartHwUser(connHw);
    ExampleUARTUser uartMockUser(connMock);

    uint8_t availableRealUART = 0, availableFakeUART = 0;

    while (true) {
        uartHwUser.sendSomething();
        uartMockUser.sendSomething();

        ///< Send something using the real UART hardware.
        availableRealUART = uartHwUser.bytesAvailable();

        ///< Send something using the fake implementation you want to use for unit tests.
        ///< The number of bytes available will quickly end up at the fixed size of the receive buffer, 255.
        ///< As calling the MockUART::available() method will increase the number of received bytes one by one.
        availableFakeUART = uartMockUser.bytesAvailable();

        ///< Receive something using the real UART hardware. You better use a buffer it you expect loads of data (the cout delays
        ///< the receive process).
        if (availableRealUART > 0) {
            hwlib::cout << "Received from real UART: " << uartHwUser.receiveSomething() << hwlib::endl;
        }

        ///< Receive something using the fake/test UART hardware.
        if (availableFakeUART > 9) {
            ///< If you like, you can comment out the following code statement. This will demonstrate that the receive buffer of the
            ///< fake UART is filled constantly with the value of 0xAA hwlib::cout << "Received from fake/testing UART: " <<
            ///< uartMockUser.receiveSomething() << hwlib::endl;
        }
    }
}
```
## Class Diagram
Note that ```HardwareUART``` and ```MockUART``` share the same superclass ```UARTConnection```. With the of polymorphism, one may use the real and fake UART implementation within their modules. If the class constructor asks for a ```UARTConnection``` object, the use of ```HardwareUART``` or ```MockUART``` are satisfied.
```MockUART``` will be used for unit testing, ```HardwareUART``` for real UART communication with another device.

[Link to draw.io](https://drive.google.com/open?id=1TsROpPK4nyE-GH9tVL1NSLaOB0z09jnb)

![Class Diagram](https://i.imgur.com/dcJGvvW.png)

## Tests
You may use the UART library within your unit tests.
Both the real UART implemention (```UARTLib::HardwareUART```) and the mock UART implementation (```UARTLib::MockUART```) share the same superclass, ```UARTLib::UARTConnection```.
A class would expect a ```UartLib::UARTConnection``` reference:
```cpp
class ExampleUARTUser {
  private:
    UARTLib::UARTConnection &conn;

  public:
    ExampleUARTUser(UARTLib::UARTConnection &conn) : conn(conn){};
};
```

We can inject a ```UartLib::MockUART``` instance into the constructor:
```cpp
///< Initialize a mock/fake UART connection. Use this one in your tests.
UARTLib::MockUART connMock(115200, UARTLib::UARTController::ONE);
```

## Development Log
#### Module finish
Updated wiki article style as described by [the format](https://github.com/R2D2-2018/R2D2-2018/wiki/Writing-a-module#module-documentation). Improved code example, made pin layout diagram

#### Sprint 6
Fixed issues with unit testing capabilities. Including ```uart_connection``` within the testing environment ended up with a error like: ```Usart not defined```. In this sprint, I've addressed this issue. I've refactored the codebase, see the [latest class diagram]().

#### Sprint 2
Written library. User is able to:
- Send single bytes.
- Send multiple bytes.
- Send strings.
- Receive bytes.
- Select multiple (high-speed) baudrates for different applications.
- Use all three dedicated UART controllers available on the Arduino Due.





