*Under construction.*

**Github repository:** [link](https://github.com/R2D2-2018/UART_LIB)

## Note

As UART communication is necessarily for at least two modules (robotic arm and robotic claw), scrum master Sam decided in cooperation with the board that the UART communication library should be available within the entire build environment.
In this way, the developers of other modules would not need to write there own UART libraries and thus save a lot of time.

## Features

With the use of this library, users are able to:
- Send single bytes.
- Send multiple bytes.
- Send strings.
- Receive bytes.
- Use all available operators within ```hwlib::ostream``` and ```hwlib::istream```.
- Select multiple (high-speed) baudrates for different applications.
- Use all three dedicated UART controllers available on the Arduino Due.
- Fake a UART hardware implementation for unit testing purposes.

## Class design
[Link to draw.io](https://drive.google.com/open?id=1TsROpPK4nyE-GH9tVL1NSLaOB0z09jnb)

![](https://i.imgur.com/6NkXOtK.png)

## Example code
```cpp
/**
 * @file
 * @brief     main.cpp for ROBOT_CLAW module
 * @author    Wiebe
 * @license   See LICENSE
 */

#include "wrap-hwlib.hpp"

#include "claw.hpp"
#include "uart_connection.hpp"


int main() {
    WDT->WDT_MR = WDT_MR_WDDIS;

    namespace target = hwlib::target;

    hwlib::wait_ms(500);

    hwlib::cout << "Initialized transceiver" << hwlib::endlRet;


    /// Initialize UART controller 3. Use a 115200 baudrate to send and receive (used by the uArm Swift Pro to send Gcode commands).
    UARTConnection conn(115200, UARTController::THREE);
    hwlib::wait_ms(500);

    long startMsReceive = hwlib::now_us() / 1000;
    long startMsSend = hwlib::now_us() / 1000;

    while (true) {
        if ((hwlib::now_us() / 1000) - startMsSend > 2500) {
            startMsSend = hwlib::now_us() / 1000;
            conn << "Hello World!";
        }

        if (conn.available() > 0 && (hwlib::now_us() / 1000) - startMsReceive > 30) {
            startMsReceive = hwlib::now_us() / 1000;

            for (unsigned int i = 0; i < conn.available(); i++) {
                hwlib::cout << conn.receive();
            }
        }
    }
}
```

## Contact

The UART library is developed by Wiebe. If you have any questions concerning the library, feel free to ask him.



