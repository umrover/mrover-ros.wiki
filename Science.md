## Table of Contents

[Project Overview](#project-overview) \
[System Overview](#system-overview) \
[Top-Level Code](#top-level-code) \
[Configuration](#configuration) \
[UART Messages](#uart-messages)

---

## Project Overview

The science codebase deals with reading and parsing NMEA like messages
from the STM32 chip on the science PCB over UART to complete tasks for almost
every mission. These tasks include operating the science box and getting
relevant data during the Science task, controlling the arm laser during the
Equipment Servicing task, and controlling the LED array used during the
Autonomous Traversal task.

---

## System Overview

Almost all of the onboard science system is controlled by the science board.
The science system can be described as follows: On the rover is a carousel that houses three sites that have instruments to test soil samples. Soil is deposited on the top of carousel to one of the sites, where the soil travels through funnels to beakers that test for different things.

Each site has their own thermistor, heater, and servo motor. The thermistor and heater are used for the ninhydrin test. The servo motors are used for the strip test to test for ammonia, nitrates, and nitrites as well as pH. The servo motors squeeze the SUDAN into the a solution.  A shared spectral sensor is used for the autofluorescence test which tests for chlorophyll.
A shared UV LED is used inside the carousel for all the sites, as well as a white LED to aid with camera viewing.

There is also another UV LED used for disinfecting the scoop after soil acquisitions.

Because many of these functions require just the presence or absence of a voltage difference, we use MOSFETs for many of our devices. The high level view of the MOSFET is that our science board sets the voltage of a particular MOSFET high and the corresponding device turns on.

Our science board has an STM32 chip which we write code for that controls all the logic flow for controlling the MOSFET, reading in spectral data, reading in thermistor data, and controlling the servo sensors. Here, the MOSFET is controlled via output pins from the science board.

The spectral is read in via I2C.
The thermistor data is read in through the STM32 chip's ADC input pins.
The servo sensors are commanded via PWM (where a certain PWM corresponds to a certain angle).

The Jetson is the one that runs the program to connect the science board system to the ROS network. A script runs on the Jetson to run all the logic to handle this connection.
The Jetson is connected to the STM32 chip via USART. NMEA-like messages are used to transmit information via USART.

---

## Top Level Code

#### science.py

This program runs main.
This reads NMEA like messages via UART from the STM32 chip and depending on the
data received, it will publish the data to ROS topics.

In order for the user to control devices such as heaters and various LEDs,
this program acts as the server for various services. Upon receiving
a service request, the program will send an NMEA like message via UART to the
STM32 chip to issue out the command.

Locks exist to prevent two functions from trying to access the UART line at the same time

---

## Configuration

The default servo position, the mapping of the heater to mosfets, and the mapping of auton led to mosfet devices must
be changed directly in the code that must be flashed on the STM32. Other than that,
you can change most things using the config file.

#### esw.yaml

This configuration file allows you to configure various things.

#### LED Array to UART Mapping - science/led_to_id/

You may choose to configure what number to pack
into the UART message in order to get the particular color to appear on the
LED Array. This must be consistent with the firmware flashed on the STM32 chip.

#### Device to MOSFET Number Mapping - science/device_mosfet_numbers/

You may choose to configure which device maps to which MOSFET device number.
This must be consistent to which MOSFET device number the device is connected to electrically.

#### UART Serial Info - science/serial/

You may choose to configure the UART serial info, such as baud rate and timeout.
The baud rate must be consistent with the firmware flased on the STM32 chip.

#### Miscellaneous Info - science/info/

You may choose to configure settings such as
the sleep duration and the length of every UART message transmitted.
The UART transmit message length must be consistent with the firmware flashed on the
STM32 chip.

---

## UART Messages

#### Heater Auto Shut Off Cmd/Data
- `$AUTO_SHUTOFF,<VAL>`
- Cmd is 30 characters long, data is 20 characters
- Enable is state of auto shut off feature

#### Heater State Cmd
- `$HEATER_DATA,<STATE_0>,<STATE_1>,<STATE_2>`
- Cmd is 30 characters long
- Enable is state of heater

#### Heater State Data
- `$HEATER_DATA,<STATE_0>,<STATE_1>,<STATE_2>`
- Data is 20 characters
- States of heaters 0, 1, and 2

#### Diagnostic Data
- `$DIAG,<TEMP_0>,<TEMP_1>,<TEMP_2>,<CURR_0>,<CURR_1>,<CURR_2>`
- Cmd is 90 characters long
- Send data of temperature in Fahrenheit and current in Amps

#### MOSFET Cmd
- `$MOSFET,<DEVICE>,<ENABLE>`
- Cmd is 30 characters long
- The device represents the MOSFET device being activated (0 to 11), enable is 0 or 1

#### Spectral Data
- `$SPECTRAL, <CH0>, <CH1>, <CH2>, <CH3>, <CH4>, <CH5>`
- Data is 50 chars long
- 6 channel data from a spectral, each is uint16t

#### Servo Cmd
- `$SERVO,<SERVO ID>,<ANGLE>`
- Cmd is 30 characters long
- The angles are in degrees (are sent as floats but read in and converted into an integer)

#### Thermistor Data
- `$SCIENCE_TEMP,<TEMP_0>,<TEMP_1>,<TEMP_2>`
- Data is 155 characters long
- Temperature is in Celsius

#### Auton LED Cmd
- `$LED, <REQUESTED_STATE>`
- Cmd is 30 characters long
- Expect 0 for red, 1 for blinking green, 2 or blue, 3 for off