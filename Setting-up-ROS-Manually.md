NOTE: Usually you should just use the Docker container

Please use Ubuntu 20.04 LTS!

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt install ros-noetic-desktop-full python3-catkin-tools ros-noetic-hector-gazebo ros-noetic-teleop-twist-keyboard
```

Note: Many tutorials say use `catkin_make` use `catkin build` instead