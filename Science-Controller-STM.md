## Context
The science system, which is designed for the science mission at URC, uses sensors, servos, brushed motors, and stepper motors (think what is inside of ISH system). We want to control all of these with one STM chip. 

Take a look at [last year's code](https://github.com/umrover/mrover-ros/tree/embedded/src/esw/fw/science-mother). Notice how the code continuously updates sensor values inside of the while(1) loop in main. This version also uses a UART "bridge" to communicate with the Jetson. 

## Problem
ISH is iterating their system, and want to use different components, which we have to write code for. The old system was difficult to debug and very sensitive to noise, we had to add a lot of code to differentiate between real messages and garbage.

## Solution
There will be some changes to how the science STM operates and what it controls

Main changes:
* Switch from F1 STM chip to G0 STM chip (need to port code over)
* Communicate with the Jetson via CAN (basically UART bridge will become CAN bridge)
* Different components to control -- the exact components are not yet finalized
* No longer controlling the auton LED

## Interfaces

