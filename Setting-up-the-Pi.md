# Dev settings
The Pi needs root access in order for the Pi3Hat to function correctly. This requires certain environment variables to be sourced properly in the root environment. Currently, this sourcing happens automatically upon root shell startup.
To start the root shell, either open up a new shell and type `sudo su` or ssh into the pi with `ssh root@10.0.0.3`.
The source the proper files upon startup, make sure the root bashrc file is properly configured.
The following should be added to the end of the file:
* `source /home/pi/catkin_ws/src/mrover/scripts/networking_setup_pi`

`networking_setup_pi` should contain the following:
* `source /opt/ros/noetic/setup.bash`
* `source /home/pi/catkin_ws/devel/setup.bash`
* `export PYTHONPATH=/home/pi/catkin_ws/devel/lib/python3/dist-packages:/opt/ros/noetic/lib/python3/dist-packages`

# Startup
System startup is as follows:
1. SSH into the Pi with `ssh root@10.0.0.3`
2. Launch the ros node with `roslaunch mrover brushless.launch`