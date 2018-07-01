## Description
This module can be used for the control of different types of motors.
Each motor has its own interface, the wanted interface is selected at run time and cannot be changed (unless the system is restarted). If the motor type does not support an action the module prints out an error message.

## Functionality
### Current functionality
`const getSelectedInterface(): Interface`<br>
Gets the selected interface.

`setSelectedInterface(const Interface): bool`<br>
Sets a new interface as selected.

`getSpeed(): uint8_t`<br>
Getter for the speed variable.
  
`setSpeed(const uint8_t): void`<br>
Setter for the speed variable.

`getAngle(): uint16_t`<br>
Getter for the angle variable.

`setAngle(const uint16_t): void`<br>
Setter for the angle variable.

`const getStepperMethod(): uint8_t`<br>
Getter for the stepperMethod variable.

`setStepperMethod(const uint8_t): void`<br>
Setter for the stepperMethod variable.

`const getMaxSteps(): uint16_t`<br>
Getter for the maxSteps variable.

`setMaxSteps(const uint16_t): void`<br>
Setter for the maxSteps variable direct **(???)**.

`setMaxSteps(const double, const double)`<br>
Setter for the maxSteps variable indirect **(???)**.

### Target functionality
`setInterface(interface: enum): void`<br>
Sets the interface to the desired motor type.

`getInterface(): enum`<br>
Gets the motor type of the interface.

`setSpeed(speed: int): void`<br>
Set the speed of the motor.

`setDirection(direction: enum): void`<br>
Set the direction of the motor.

`setAngle(angle: int): void`<br>
Set the angle of the motor.

`getAngle(): int`<br>
Get the angle of the motor.

## Required Hardware
* Arduino Due
* [SG90 Micro Servo](http://akizukidenshi.com/download/ds/towerpro/SG90.pdf)
* [28BYJ-48 Stepper motor](http://robocraft.ru/files/datasheet/28BYJ-48.pdf)
* [ULN2003 Driver](http://www.elecrow.com/wiki/images/3/34/ULN2003.pdf)

### Pin layout for the hardware
-This module makes use of four pins. Pin 6, 7, 8 and 9.<br>
-Two DC motors, one stepper motor or two servos can be hooked up. 
-
-Taken from inline documentation: <br>
-`///< Pin 6. used as DC motor #1 forward,  Stepper #1 wire 1, Servo #1`<br>
-`///< Pin 7. used as DC motor #1 backward, Stepper #1 wire 2, Servo #2`<br>
-`///< Pin 8. used as DC motor #2 forward,  Stepper #1 wire 3, Servo #3`<br>
-`///< Pin 9. used as DC motor #2 backward, Stepper #1 wire 4, Servo #4`<br>
-
-Note: I did not make a diagram as this module allows for different types of motors to be hooked up.
## Software dependencies
* BMPTK++ Arduino build environment
### Install guide
This module uses the default BMPTK++ build environment for Arduino, see the [Development Workflow](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) page for more info.

## Class Diagram
![image](https://i.gyazo.com/34a66f4f0a947a012e35f3efe6979693.png)
### Explanation
| Element       | Description   |
| :-----------: |---------------|
| MotorController namespace | This is the top level layer of this module. All external communications are received through the functions defined in this namespaces. All other classes are internal and not meant for direct invocations from external modules. |
| Controller Class |  This class is used to control a motor using the motor_Interface superclass. The Interface can be set to DC, Stepper and servo. by the selected Interface to set speed, direction or angle of a motor. This controller controls where the input needs to go.  |
| Pwmpin Enum | This enum contains all the available pwm pins for the arduino due |
| DcInterface Interface | This interface class contains functionality to control a DC motor and is used in the motor controller to do so |
| MotorInterface Interface | This is the super interface class for all the supported motor types. It contains all the decelerations for all the motor functions, with error handling for when the other motor interfaces don't contain the requested function|
| PWMcontroller Class | This class contains the functions used for being able to send a pwm signal|
| ServoInterface Interface | This interface class contains functionality to control a servo motor and is used in the motor controller to do so|
| StepperInterface Interface | This interface class contains functionality to control a stepper motor and is used in the motor controller to do so. The stepper interface uses PWM for future Microstepping (Not implemented yet) |

## Tests
### Unit test
The unit test works both locally and on Travis:

Travis:
https://travis-ci.org/R2D2-2018/MOTOR_CONTROLLER/builds/398245902?utm_source=github_status&utm_medium=notification

Locally:
![image](https://i.gyazo.com/dd3984dfd6cca2b604342f237e6a8518.png)

### Monkey test
Because when we where testing only the SG90 servo was available, we couldn't test the DC motor or the Stepper motor. But for the menu part this shouldn't make any differences, because there is no feedback from the motors anyway.

The code starts without any errors, but when choosing the type of motor it gives back the errors corresponding with the functions these motors are missing. This seems to be working just fine.
![](https://media.giphy.com/media/16NhXBlWLnzvUBqHtl/giphy.gif)

The zero degree location seems to be perfectly 0 degrees, even after multiple rotations
![](https://i.gyazo.com/7fac7f2000ff675a01794cf6caa84d22.jpg)

The 90 degree location seems a to be a few degrees of, but the location after multiple rotations seems to be the same
![](https://i.gyazo.com/4d2f0efb264df29451b3fcd31a98c110.jpg)

The 180 degree location seems to be perfectly 180 degrees, even after multiple rotations
![](https://i.gyazo.com/e1ea9aefdcbe12f9bb87345026ce5236.jpg)

## Development Log
### Sprint 6 (team 3)
This sprint the interfaces got opimalized and stepper and servo were implemented with PWM. The DC got support for speed by PWM. By using the PWM registers the processes of speed and angle does not stop the rest of the system from working. with exception from when stepper is moving. 

The mock.cpp was made to help travis since it doesn't understand the arduino registers.


This sprint the PWMcontroller (https://trello.com/c/5ikvk9Kg/24-vs3-movemotor-6) was implemented. This controller enables the hardware PWM functionality. Hardware pwm is achieved with the following code:
`
        
        REG_PMC_PCER1 |= PMC_PCER1_PID36; // Enable PWM

        pointerPIO->PIO_ABSR |= pin; // PWM is always on b
        pointerPIO->PIO_PDR |= pin;  // enable pin for pwm

        PWM->PWM_CLK = PWM_CLK_PREA(0) | PWM_CLK_DIVA(42);                      // default 2mhz 84 / 42 = 2Mhz
        PWM->PWM_CH_NUM[channel_id].PWM_CMR = PWM_CMR_CALG | PWM_CMR_CPRE_CLKA; // enable clock a for channel x
        PWM->PWM_CH_NUM[channel_id].PWM_CPRD = 20000;                           // default 50hz
        PWM->PWM_CH_NUM[channel_id].PWM_CDTY = 2000;                            // default 10% dutycycle
        PWM->PWM_ENA = (PWM->PWM_SR | mask);                                    // enable channel x`

PEG_PMC_PCER1 |= PMC_PCER1_PID36: Enables the PWM controller on the arduino due.

pointerPIO: Is either PIOA, PIOB, PIOC or PIOD and determines which multiplex is needs to correctly set the pin. 

PIO_ABSR |= pin: Enables the B peripheral. PWM functionality is always located on the B peripheral on the arduino due.

PIO_PDR |= pin: Enables the PWM functionality of said pin.

PWM->PWM_CLK = PWM_CLK_PREA(0) | PWM_CLK_DIVA(42): Sets the PWM clock. The clock is divided by a factor ranging from 1 to 255. In this case the clock is divided by 42. The base clock is 84 000 000hz so the result is 2 000 000 hz clock.

PWM->PWM_CH_NUM[channel_id].PWM_CMR = PWM_CMR_CALG | PWM_CMR_CPRE_CLKA: Enables the the clock previously set on the channel we are currently using.

PWM->PWM_CH_NUM[channel_id].PWM_CPRD = 20000: Sets the frequency to 50hz. This is calculated with the following formula; freq = clock/(2 x value). In this example; 50 = 2 000 000 / (2 * 20000).

PWM->PWM_CH_NUM[channel_id].PWM_CDTY = 2000: This sets the duty cycle. The duty cycle is calculated using 100 / (PWM_CPRD/ value)

PWM->PWM_ENA = (PWM->PWM_SR | mask): Enables the channel, providing the PWM signal to the pin.

For more detailed information about these registers take a look at the datasheet: http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-11057-32-bit-Cortex-M3-Microcontroller-SAM3X-SAM3A_Datasheet.pdf

### Sprint 5 (team 3)
This sprint the https://trello.com/c/kEzHfqC5/23-vs3-setspeed-2 was implemented. The set direction is changed to an negative value for backwards. 
The overhead is removed by switching to a visitor pattern. New functions don't have to be created in every interface anymore.
Feedback form last pull request to master has been processed. 

### Sprint 4 (team 4)
This sprint the [VS2 slice](https://trello.com/c/SSCXmvDL/18-vs2-vertical-slice) was implemented. The motorInterface was refactored. The motor interface now is an abstract super class that is used by the controller class to control a motor interface. Currently the DcInterface and the StepperInterface classes can be selected as interface for the controller class. The DcInterface class can only set it's direction, angle and speed member variables at the moment and the StepperInterface is an empty template with no implementation.
The previous slice is still not approved by the board.

### Sprint 3 (team 4)
This sprint the [VS1 slice](https://trello.com/c/95m3Fa1v/16-vs1-vertical-slice) was implemented, this slice currently is not yet approved by the board and could still change.
Two extra member attributes where added to the MotorInterface class, one for the motor rotation direction and the other for the motor rotation speed. Both attributes come with a getter and a setter. The setter for motor speed only allows values between 0 - 100. The motor control is mocked by outputting the values to console.
The main contains code for setting the interface and speed and direction.
A new motor need to be ordered because the team member that owned it no longer works for the company.

### Sprint 1 (team 4)
The module can switch between stepper and DC interfaces, but the actual controllers of those interfaces are not implemented yet. Currently the interface can only be switched once via console. After selecting the interface it will be displayed via the console.
The [development](https://github.com/R2D2-2018/MOTOR_CONTROLLER/tree/development) branch is the most up-to-date branch.


# Research Summary

## Types of Electric motors
There are 3 types of useful electric DC motors:
Brushed and Brushless DC motors, brushed DC motors are usable for a good constant torque and are relatively easy to control. A disadvantage is that brushed dc motors is that the brushes wear of by resistance. Brushless DC motors don't have this problem but are expensive.
Servo motors, are very useful when precision is needed to control a angular or linear position. However these motors are not useful when a strong torque is required.
Stepper motors, are very precise and give a relatively good torque compared to servo motors. However are not relatively as strong as brushed of brushless DC motors. These motors work with steps.

## Hardware electric motors
To control the speed of DC based motors its most effective to adjust the voltage. With a method called closed loop control the torque and speed is measured which is then calculated into a right voltage output value which can be used by the DC based motor. By far the most common configuration for sequentially applying current to both brushless and brushed DC motors, is to use pairs of power MOSFETs arranged in a bridge structure. In other words, the use of H-bridges drivers is acquired. 

For AC steppers motors voltage mode control is the most efficient, which is also a method for measuring and adjusting the voltage supply. There are motor drivers available which make their control accurate and easy, as for example the DRV8825.

Update:
The steppermotor uses the ULN2003 chip as driver

A L293D motorcontroller is currently in use 
The L293D is a 16 pin IC, with eight pins, on each side, dedicated to the controlling of a motor. There are 2 INPUT pins, 2 OUTPUT pins and 1 ENABLE pin for each motor. L293D consist of two H-bridge. H-bridge is the simplest circuit for controlling a low current rated motor.

* Pin No. - Pin Characteristics

* 1 - Enable 1-2, when this is HIGH the left part of the IC will work and when it is low the left part won’t work.
* 2 - INPUT 1, when this pin is HIGH the current will flow though output 1
* 3 - OUTPUT 1, this pin should be connected to one of the terminal of motor
* 4,5 - GND, ground pins
* 6 - OUTPUT 2, this pin should be connected to one of the terminal of motor
* 7 - INPUT 2, when this pin is HIGH the current will flow though output 2
* 8 - VCC2, this is the voltage which will be supplied to the motor.
* 16 - VCC1, this is the power source to the IC. So, this pin should be supplied with 5 V
* 15 - INPUT 4, when this pin is HIGH the current will flow though output 4
* 14 - OUTPUT 4, this pin should be connected to one of the terminal of motor
* 13,12 - GND, ground pins
* 11 - OUTPUT 3, this pin should be connected to one of the terminal of motor
* 10 - INPUT 3, when this pin is HIGH the current will flow though output 3
* 9 - Enable 3-4, when this is HIGH the right part of the IC will work and when it is low the right part won’t work.low the right part won’t work.

## Software electric motors
In regards to a stepper motor, I would recommend two methods. Both half-stepping and microstepping serve their specific purpose. If this purpose is the highest resolution possible; the best method is microstepping. If the purpose is the highest amount of torque; the best method is half-stepping (and increasing the flow of current when just a single phase is energised). For a servo motor, I would recommend using the very simple method; pulse width modulation.

I would suggest using an abstract class, this allows for basic functionalities to be implemented in the abstract class which can be used in all deriving classes without having to create that same function over and over in different classes that derive from the abstract class. An interface is useful for when you want a class to use multiple interfaces (multiple inheritance), but in this context this isn’t necessary. 

## Encoders
In order to control a motor with precision positioning feedback is required to achieve the goal accurately. Feedback can be delivered with different types of hardware.
Rotary encoders can be used for many applications, as there are many types available. 
The encoders come with absolute or incremental outputs. Absolute encoders return the current absolute position, incremental encoders output pulses as the motor rotates.
Magnetic encoders are recommended in rough environments due to their resistance to shock, vibrations and higher temperatures while remaining compact. 
Optical encoders offer a higher resolution and are recommended in stable environments.

Stepper motors without external hardware can suffice, when a microcontroller counts the steps taken to determine its position and control it accurately.

In servo motors the potentiometer is often used for positioning feedback. The range of the potentiometer is not infinite and cannot be used on motors transporting a moving platform.
Resolvers are accurate, durable and can withstand extreme environments. But they are big and heavy which makes them not suitable for most moving platforms.