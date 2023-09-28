# Context
The science system uses sensors, servos, brushed motors, and stepper motors (think what is inside of ISH system). We want to control all of these with one STM chip. 

Take a look at [last year's code](https://github.com/umrover/mrover-ros/tree/embedded/src/esw/fw/science-mother). Notice how the code continuously updates sensor values inside of the while(1) loop in main. This version also uses a UART "bridge" to communicate with the Jetson. 

For this coming year, we will be make a few changes to how we control the science system as well as which components the science system has.

