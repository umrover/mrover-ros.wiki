# ESW
This page will list all the systems that the ESW sub-team must write code for.  
For more detailed tutorials visit the [embedded-testbench wiki](https://github.com/umrover/embedded-testbench/wiki).

## Motors
### Hardware
3 STM32F303RE Nucleo boards, 6 Cytron DC Motor Drivers, 2 H-bridges, brushed motors, absolute encoders, relative encoders, limit switches
### Description
The motor system allows the user to control the brushed motors for the 6 DOF robotic arm, end effector, sample acquisition system, and mast gimbal. Communication between the Jetson and 3 Nucleo boards is done via I2C, where the Jetson is the master. The Nucleo boards control the Cytrons or the h-bridges which drive the brushed motors. The limit switches and encoders are connected directly to the Nucleo boards.

## Drive
### Hardware
3 ODrives, 6 brushless motors
### Description
The drive system allows the user to control the 6 brushless motors for the drive system. Communication between the Jetson and the ODrives is done via USB. Each ODrive controls two motors (either the two front, two middle, or two back wheels).

## Science
### Hardware
Custom science board with STM32G050C8 chip, 3 spectroscopy sensors, I2C mux, 3 servo motors, 3 thermistors, 1 MOSFET, 3 nichrome wires, 2 UV LEDs, white LED, LED array, arm laser.
### Description
The science system allows the user to control various operations needed for the onboard science system. The science system involves a rotating carousel which has three identical sites to test three unique samples of acquired soil. To perform three tests for each acquired soil sample, each site has its own servo motor to actuate the test strips, spectroscopy sensors for the chlorophyll test, and a nichrome wire and thermistor to provide heat when testing for amino acids. The entire carousel shares a UV LED and a white LED that are used to view the sites. A UV LED is also used to help sterilize the end effector before acquiring samples from a different soil site. Through the science board, one is also able to control the LED array used during the autonomous robot configuration or the arm laser used during the equipment service robot configuration. Communication between the Jetson and the STM32G0 chip is done via serial line, or UART. The STM32 communicates with the spectroscopy sensors via the I2C mux and I2C where the STM32 is the master. The STM32 is connected to the MOSFET, which controls the nichrome wires, 2 UV LEDs, white LED, LED array, and arm laser. The thermistors and servo motors are also connected to the STM32.

## Cameras
### Hardware
USB Cameras
### Description
The camera system allows the user to access the views of the onboard USB cameras. The Jetson takes a camera and streams it to an IP via RTP protocol through the dusty-nv/jetson-utils library. The base station script then accesses the streams via GStreamer. The user can stream a maximum of 4 streams from the camera system as well as change camera resolution depending on the mission.

## Raman Spectrometer
### Hardware
STM32401RE, Raman, Raman laser, and TCD1304 Linear CCD
### Description
The Raman spectrometer is used during the science mission to detect kerogens and carotenoids. The CCD is a sensor and is the portion of the Raman setup that collects light, working together with the Raman laser. The CCD is connected to the STM32F401RE Nucleo. The Nucleo is connected to the Jetson via USB. The Jetson script forwards data from the Nucleo directly to the base station using socat such that the data can be accessed on the base station via the Raman gui (pyCCDGUI).