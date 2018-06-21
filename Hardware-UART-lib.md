**Github repository:** [link](https://github.com/R2D2-2018/UART_LIB)

## Note

As UART communication is necessarily for at least two modules (robotic arm and robotic claw), scrum master Sam decided in cooperation with the board that the UART communication library should be available within the entire build environment.
In this way, the developers of other modules would not need to write there own UART libraries and thus save a lot of time.

The UART library is maintained by Wiebe ([@wvanbreukelen](https://github.com/wvanbreukelen)). If you have any questions concerning the use of this library, feel free to ask him.

## Features

With the use of this library, users are able to:
- Send single bytes.
- Send multiple bytes.
- Send strings.
- Receive bytes.
- Use all available operators within ```hwlib::ostream``` and ```hwlib::istream``` classes.
- Select multiple (high-speed) baudrates for different applications.
- Use all three dedicated UART controllers available on the Arduino Due.
- Fake a UART hardware implementation for unit testing purposes.

## Class structure
Note that ```HardwareUART``` and ```MockUART``` share the same superclass ```UARTConnection```. With the of polymorphism, one may use the real and fake UART implementation within their modules. If the class constructor asks for a ```UARTConnection``` object, the use of ```HardwareUART``` or ```MockUART``` are satisfied.
```MockUART``` will be used for unit testing, ```HardwareUART``` for real UART communication with another device.

[Link to draw.io](https://drive.google.com/open?id=1TsROpPK4nyE-GH9tVL1NSLaOB0z09jnb)

![Class Diagram](https://i.imgur.com/dcJGvvW.png)

## Development Log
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

## Example code
The following piece of code gives a simple example of how to send a message using the hardware UART controller.
Notice that users may also use the ```UARTLib::MockUART``` object for unit testing purposes.

An extended example, with the use of the UART library within classes (dependency injection) can be found [here](https://github.com/R2D2-2018/UART_LIB/blob/master/src/main.cpp)

```cpp
#include "uart_lib.hpp"
#include "wrap-hwlib.hpp"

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

    while (true) {
        connHw << "Hello World!\n";
        connMock << "Hello World!\n";
    }
}
```



