# Overview
The Pi needs root access in order for the Pi3Hat to function correctly. This requires certain environment variables to be sourced properly in the root environment. Currently, this sourcing happens automatically upon root shell startup.
To source the everything correctly upon startup, make sure the root bashrc file is properly configured.

# ROS Node Startup
System startup is as follows:
1. SSH into the Pi with `ssh root@10.0.0.3`
2. Launch the ros node with `roslaunch mrover brushless.launch`

OR

1. SSH into the Pi with `ssh pi@10.0.0.3`
2. Open root shell with `sudo su`
3. Launch ROS node with `roslaunch mrover brushless.launch`

The Raspberry Pi ROS node should now be running.

# Basestation / Rover Setup
To test with the basestation:
1. Connect the Pi and basestation through ethernet.
2. Connect joystick to the basestation.
3. Make sure the pi3hat is on the Pi and the CAN lines are connected to **bus 1** (Port JC1).
4. Make sure the esw.yaml file variable `using_pi3_hat` is set to **true**.
5. Once the ROS master node is running, launch the Jetson and Pi nodes. (See ROS Node Setup above for the Pi)
6. Rover should now be drivable. Enjoy!

# Testing with FDCANUSB Setup
In order to test with the fdcanusb, the esw.yaml file must be modified. A variable `using_pi3_hat` must be set to **false**. This tells the code to select the fdcanusb as the CAN transport instead of the pi3hat. An fdcanusb must be then plugged into the computer running the brushless drive code.

# How to configure bashrc
In a root shell, edit the `~/.bashrc` file:

The following should be added to the end of the bashrc:
* `source /home/pi/catkin_ws/src/mrover/scripts/networking_setup_pi`

`networking_setup_pi` should contain the following:
* `export ROS_MASTER_URI=http://10.0.0.2:11311`
* `ROS_IP=10.0.0.3`
* `source /opt/ros/noetic/setup.bash`
* `source /home/pi/catkin_ws/devel/setup.bash`
* `export PYTHONPATH=/home/pi/catkin_ws/devel/lib/python3/dist-packages:/opt/ros/noetic/lib/python3/dist-packages`

# Notes
The brushless program will log some errors at times warning about "Moteus Unpowered or Not Found". These are normal and caused by bad communication between the motei and controller. For other errors logged, consult the error dictionary below.

# Error code dictionary as seen in `brushless.py`
`ERROR_CODE_DICTIONARY = {/
        1: "DmaStreamTransferError",/
        2: "DmaStreamFifiError",/
        3: "UartOverrunError",\
        4: "UartFramingError",\
        5: "UartNoiseError",\
        6: "UartBufferOverrunError",\
        7: "UartParityError",\
        32: "CalibrationFault",\
        33: "MotorDriverFault",\
        34: "OverVoltage",\
        35: "EncoderFault",\
        36: "MotorNotConfigured",\
        37: "PwmCycleOverrun",\
        38: "OverTemperature",\
        39: "StartOutsideLimit",\
        40: "UnderVoltage",\
        41: "ConfigChanged",\
        42: "ThetaInvalid",\
        43: "PositionInvalid",\
        MOTEUS_UNPOWERED_OR_NOT_FOUND_ERROR: "Moteus Unpowered or Not Found",\
    }`\