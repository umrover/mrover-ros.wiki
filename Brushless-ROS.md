TODO - INCOMPLETE

**Context**: On our rover, we have brushless motors. We control them using brushless motor controllers called Moteus.

![ESW System 2024 drawio](https://github.com/umrover/mrover-ros/assets/71603173/65774651-5b85-482d-8301-f127c86f35f4)

**Problem**: 

**Solution**:

* Develop STM32 software (firmware) using the CubeIDE in C++
* The firmware should be able to receive CAN messages and process them
* The CAN messages should be consistent with whatever the corresponding ROS program is sending (see the Brushed Controller ROS project)
* The CAN messages interface should be defined 
* The firmware should be able to control the movement of a particular motor

**Interface**:

* There is currently not a good description of the interface since it is still in the works of being developed
* However, one can expect the STM32 to be able to do the following: Process velocity commands in terms of rad/s. Report angular data based on quadrature encoder data. Respect limits based on limit switches.
* See the below picture to see how the firmware that you are writing fits into the bigger picture

![ESW Software drawio](https://github.com/umrover/mrover-ros/assets/71603173/0fd93cbc-5830-46c7-a8be-69e6d66915bc)

**Rough Steps To Get Started**:

* Get the developer kit running using the GUI
* Talk to the moteus with a C++ testing file (either move at a certain velocity, or continuously print out angles)
* Integrate software with rest of actual brushless motor control
