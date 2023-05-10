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

The reason for the `using_pi3_hat` variable is to set the transport type (fdcanusb vs pi3hat) and also turn on or off the moteus pi3hat library import. This import **will not** work on a laptop.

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

# Setting up X11 forwarding  
X11 forwarding is an SSH protocol that allows a user to run graphical programs on a device through an SSH connection. This is particularly useful on the pi to help us run tview(the Moteus configuration tool).  

1. Open your sshd_config file on the Raspberry pi using `sudo nano /etc/ssh/sshd_config`  
2. Find the line that says `X11 forwarding` and uncomment it  
3. Close out of the file and restart the ssh service with `sudo systemctl restart ssh`  

You can now run any graphical user interface on the pi through an SSH connection.

# Connecting to the Internet

The Pi seems a bit finicky when trying to connect. If you want to connect to your phone's hotspot, edit /etc/wpa_supplicant/wpa_supplicant.conf as root (using sudo) and add a network to the list in the form:
```
network={
 ssid="<Hotspot name>"
 psk="<Password>"
 key_mgmt=WPA-PSK
}
```
with tabs to offset the three arguments inside network.

# Notes
The brushless program will log some errors at times warning about "Moteus Unpowered or Not Found". These are normal and caused by bad communication between the motei and controller. For other errors logged, see the fault descriptions in [Moteus Reference](https://github.com/mjbots/moteus/blob/main/docs/reference.md)

For future code developed (specifically for the arm) that is based on this, the drive code is set to run off of bus 1 on the pi3hat. Arm code will run on bus 2. Modularity should be added through the esw.yaml file to allow easy moteus bus configuration.
