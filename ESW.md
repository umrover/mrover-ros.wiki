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
The Rosie '22 rover has 6 brushless motors. These brushless motors are controlled by 3 ODrive motor controllers. Each ODrive motor controller controls two brushless motors. The ODrive motor controller connects to the Jetson Xavier via USB.

The way the ODrives are mapped to each of the wheels is that each ODrive controls either the front pair, middle pair, or back pair of wheels. The ODrive itself receives battery voltage. It is connected to the Hall Effect sensors and the power of the wheels.

The ODrives can be controlled via the ODrive Python library. Our script is able to control one ODrive, which can be identified by its ODrive ID. Because our script can only control one ODrive and we have three total ODrives to control, we run our script three times, each taking different command line arguments.

Our program and the ODrive firmware also have watchdog capabilities. If the ODrive disconnects from the Jetson, then the wheels will stop moving. If the Jetson no longer receives new comms from the base station, then the wheels will stop moving. In all states, our program is able to recover (whether there be a watchdog error, ODrive error, a disconnection error, and more).

In our system, if there is an error in one axis, then the corresponding axis of that same ODrive will not run (e.g. if encoder does not work for left front wheel, then the front ODrive will run into an error state, and the right front wheel will not process commands either).

## Science
### Hardware
Custom science board with STM32G050C8 chip, 3 spectroscopy sensors, I2C mux, 3 servo motors, 3 thermistors, 1 MOSFET, 3 nichrome wires, 2 UV LEDs, white LED, LED array, arm laser.
### Description
Almost all of the onboard science system is controlled by the science board. The science system can be described as follows: On the rover is a carousel that houses three sites that have instruments to test soil samples. Soil is deposited on the top of carousel to one of the sites, where the soil travels through funnels to beakers that test for different things.

Each site has their own thermistor, heater, spectral sensor, and servos motors. The thermistor and heater are used for the ninhydrin test. The servo motors are used for the strip test to test for ammonia, nitrates, and nitrites as well as pH. The servo motors dip the strips into the solution containing the soil. The spectral sensor is used for the autofluorescence test which tests for chlorophyll. A shared UV LED is used inside the carousel for all the sites, as well as a white LED to aid with camera viewing. There is also another UV LED used for disinfecting the scoop after soil acquisitions.

Because many of these functions require just the presence or absence of a voltage difference, we use MOSFETs for many of our devices. The high level view of the MOSFET is that our science board sets the voltage of a particular MOSFET high and the corresponding device turns on.

Our science board has an STM32 chip which we write code for that controls all the logic flow for controlling the MOSFET, reading in spectral data, reading in thermistor data, and controlling the servo sensors. Here, the MOSFET is controlled via output pins from the science board.

The three spectral sensors are close to identical. The communication protocol between the science board and the spectral sensors is I2C, which requires each of the slave devices to have different addresses. Thus, we use an I2C mux. The thermistor data is read in through the STM32 chip's ADC input pins. The servo sensors are commanded via PWM (where a certain PWM corresponds to a certain angle).

The Jetson is the one that runs the program to connect the science board system to the ROS network. A script runs on the Jetson to run all the logic to handle this connection. The Jetson is connected to the STM32 chip via USART. NMEA-like messages are used to transmit information via USART.

## Cameras
### Hardware
USB Cameras
### Description
The Rosie '22 rover uses multiple USB cameras for every mission. The USB Cameras are connected straight into the Jetson via USB (the Jetson does not have that many USB ports so we use a USB Hub too). The Jetson views these cameras as /dev/video* depending on the order they are read into the system (e.g. /dev/video0 or /dev/video6). We have up to 8 devices connected at the same time so we cycle through these cameras and stream the desired cameras only when we need to.

The camera program running on the Jetson takes in requests of which cameras to stream and then publishes it to specific endpoints. An endpoint consists of an IP and a port. The IP is either the base station laptop, or the alternate laptop which is used only during the science mission. We stream up to 2 streams per laptop at once. Because of bandwidth issues, we choose to stream a specific number of cameras at maximum at a specific resolution quality. The number of cameras and the resolution quality is changed depending on the mission.

Our program streams the cameras to a specific stream using a library called jetson-utils, which uses GStreamer. Our base station laptops listen to the streams using GStreamer in the command line. When the base station laptop listens to the stream at a particular endpoint and the Jetson is streaming camera feed to that specific endpoint, a screen will pop-up on the laptop. The people operating the base station may choose to turn off the streams whenever or switch to alternate camera views.

## Raman Spectrometer
### Hardware
STM32401RE, Raman, Raman laser, and TCD1304 Linear CCD
### Description
The Raman spectrometer is used during the science mission to detect kerogens and carotenoids. The CCD is a sensor and is the portion of the Raman setup that collects light, working together with the Raman laser. The CCD is connected to the STM32F401RE Nucleo. The Nucleo is connected to the Jetson via USB. The Jetson script forwards data from the Nucleo directly to the base station using socat such that the data can be accessed on the base station via the Raman gui (pyCCDGUI).