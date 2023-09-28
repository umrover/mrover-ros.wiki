**Context**: On our rover, we have various PCBs that are responsible for the brushed motors on our rover. We call these PCBs our brushed DC motor controllers (BDCMC) PCBs. Take a look at the below picture to see a draft of all the devices on the rover and see where the BDCMCs fit into the system.

![ESW System 2024 drawio](https://github.com/umrover/mrover-ros/assets/71603173/65774651-5b85-482d-8301-f127c86f35f4)

**Problem**: These PCBs need an MCU to process all incoming CAN requests and control the motor based on that. Thus, we use an STM32 chip as our main MCU. The issue is that we need code for that.

**Solution**:

* Develop STM32 software (firmware) using the CubeIDE in C++
* The firmware should be able to receive CAN messages and process them
* The CAN messages should be consistent with whatever the corresponding ROS program is sending (see the Brushed Controller ROS project)
* The CAN messages interface should be defined 
* The firmware should be able to control the movement of a particular motor