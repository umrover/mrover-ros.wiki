# Overview
The Pi needs root access in order for the Pi3Hat to function correctly. This requires certain environment variables to be sourced properly in the root environment. Currently, this sourcing happens automatically upon root shell startup.
To source the everything correctly upon startup, make sure the root bashrc file is properly configured.

# Startup
System startup is as follows:
1. SSH into the Pi with `ssh root@10.0.0.3`
2. Launch the ros node with `roslaunch mrover brushless.launch`

OR

1. SSH into the Pi with `ssh pi@10.0.0.3`
2. Open root shell with `sudo su`
3. Launch ROS node with `roslaunch mrover brushless.launch`

The Raspberry Pi ROS node should now be running.

# How to configure bashrc
In a root shell, edit the `~/.bashrc` file:

The following should be added to the end of the bashrc ``:
* `source /home/pi/catkin_ws/src/mrover/scripts/networking_setup_pi`

`networking_setup_pi` should contain the following:
* `export ROS_MASTER_URI=http://10.0.0.2:11311
* `ROS_IP=10.0.0.3`
* `source /opt/ros/noetic/setup.bash`
* `source /home/pi/catkin_ws/devel/setup.bash`
* `export PYTHONPATH=/home/pi/catkin_ws/devel/lib/python3/dist-packages:/opt/ros/noetic/lib/python3/dist-packages`

# Other things to note
Make sure the ROS master node is running.