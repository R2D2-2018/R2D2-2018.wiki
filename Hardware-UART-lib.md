*Under construction.*

**Github repository:** [link](https://github.com/R2D2-2018/UART_LIB)

## Note

As UART communication is necessarily for at least two modules (robotic arm and robotic claw), scrum master Sam decided in cooperation with the board that the UART communication library should be available within the entire build environment.
In this way, the developers of other modules would not need to write there own UART libraries and thus save a lot of time.

## Features

With the use of this library, users are able to:
- send single bytes.
- send multiple bytes.
- send strings.
- receive bytes.
- select multiple (high-speed) baudrates for different applications.
- use all three dedicated UART controllers available on the Arduino Due.

## Class design
[Link to draw.io](https://drive.google.com/open?id=1TsROpPK4nyE-GH9tVL1NSLaOB0z09jnb)

![](https://i.imgur.com/6NkXOtK.png)

## Contact

The UART library is developed by Wiebe. If you have any questions concerning the library, feel free to ask him.



