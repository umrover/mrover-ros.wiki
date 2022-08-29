# Overview

Welcome to the autonomy starter project tutorial! In this tutorial, you will write code for all three subsystems encompassed by autonomy: perception, navigation, and localization. You will then put them all together in order to complete a task with a simulated rover. The goal is to familiarize yourself with what type of problems we tackle and how to do that with our codebase.

# Getting Started

Follow the setup instructions [here](./2.-Install-ROS) to setup up the codebase. Note the following folder `src/starter_project`, this is where the majority of the work will be done.

# Perception

Identify an AR tag

# Navigation

Turn towards the AR tag so you are directly aligned. Then drive forward until you are within a set threshold.

# Localization

TODO: link to localization page

### Data Input
Your node will use data from a GPS unit and an IMU to figure out where the rover is. The GPS data will be provided to you as [NavSatFix messages](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/NavSatFix.html) published to the topic `/gps/fix`. The IMU data will be provided as [IMU messages](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/Imu.html) published to the topic `/imu`.

First, you should make your node subscribe to these topics and print out the data

Once we have this data, we need to use it to create an SE3 that represents the pose of the rover in the world.

### Linearize GPS coordinates into euclidean coordinates

### Publish pose to TF tree


