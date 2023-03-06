# MoveIt

[MoveIt!](https://moveit.ros.org/) is the arm control ROS package that we use to do Inverse Kinematics and Motion Planning for the 6 Degrees of Freedom robotic arm that is used in the Extreme Delivery Mission (EDM) and Equipment Servicing Task (ES). Moveit requires a decent amount of setup before being able to use it, this page will detail both the general layout of our MoveIt setup and how to set up a MoveIt package in the context of thhe mrover repository. The specific version that we are using is [MoveIt Noetic](https://ros-planning.github.io/moveit_tutorials/).

## Unified Robot Description Format (URDF)

In ROS, the notion of a URDF is very important. These files define all of the properties of a certain robot and it is the format accepted by almost all major ROS packages. They are defined in XML format.

Tutorials for building URDFs can be found here: <http://wiki.ros.org/urdf/Tutorials>

URDFs are more easily made using [xacro](http://wiki.ros.org/xacro) files. These are also XML files with the important difference that xacro files allows you to write macros. A macro allows you to repeat bits of XML in order to make the file more compact. A xacro interpreter then reads the files and outputs the full URDF text.

URDFs of robotic arms are the main input to the MoveIt package.

## MoveIt Setup Assistant

The [MoveIt Setup Assistant](https://ros-planning.github.io/moveit_tutorials/doc/setup_assistant/setup_assistant_tutorial.html) is a GUI tool provided by MoveIt to set up a MoveIt project. There are a few important parts of the setup.

<!-- TODO: Add Image -->

## The FollowJointTrajectory Action Server

The FollowJointTrajectory Action Server is the interface between MoveIt and the Rover. It is an [actionlib](http://wiki.ros.org/actionlib) action interface. Actions are interfaces that are similar to services in that they perform an action based on a request and then returns a response. The difference is that actions provide a subscription interface to listen to while the action is being performed. This is called the "feedback" of the action interface. The specific interface of the FollowJointTrajectory Action can be found [here](http://docs.ros.org/en/noetic/api/control_msgs/html/action/FollowJointTrajectory.html).

Actions are great for sending commands that take a long time to execute, which is why this interface is great for delivering the motion plan to the arm. The code for the action server can be found in src/teleop/jetson/arm_trajectory_server.py

<!-- TODO: Add an Image here -->

## RVIZ Control

MoveIt offers an interface for controller for motion planning and arm placement through Rviz. The tool allows us to drag and drop the end effector of the arm wherever we want, use motion planning to move the arm to preset positions, and save/load positions on the fly while operating the rover.

<!-- TODO: Add stuff here for how to operate the motion planning plugin with pictures -->

## Gazebo Arm Simulator

The arm simulator is used for simulating the motion plans created by MoveIt on the real arm using the popular ROS physics simulation tool, Gazebo. You can launch it using the arm_gazebo_sim.launch file.

Gazebo uses a positon control interface very much like the actual rover arm. This position control interface is defined in the gazebo_controllers.yaml file in the mrover_arm packages config folder.

<!-- TODO: Images -->

## Important Configuration Changes

<!-- TODO: Make this section -->