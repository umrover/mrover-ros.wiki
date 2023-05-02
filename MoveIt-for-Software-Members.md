# MoveIt

[MoveIt!](https://moveit.ros.org/) is the arm control ROS package that we use to do Inverse Kinematics and Motion Planning for the 6 Degrees of Freedom robotic arm that is used in the Extreme Delivery Mission (EDM) and Equipment Servicing Task (ES). Moveit requires a decent amount of setup before being able to use it, this page will detail both the general layout of our MoveIt setup and how to set up a MoveIt package in the context of thhe mrover repository. The specific version that we are using is [MoveIt Noetic](https://ros-planning.github.io/moveit_tutorials/).

## Unified Robot Description Format (URDF)

![image](https://user-images.githubusercontent.com/71604997/226399390-a78149e4-c005-4296-b522-7933ee696eab.png)


In ROS, the notion of a URDF is very important. These files define all of the properties of a certain robot and it is the format accepted by almost all major ROS packages. They are defined in XML format.

Tutorials for building URDFs can be found here: <http://wiki.ros.org/urdf/Tutorials>

URDFs are more easily made using [xacro](http://wiki.ros.org/xacro) files. These are also XML files with the important difference that xacro files allows you to write macros. A macro allows you to repeat bits of XML in order to make the file more compact. A xacro interpreter then reads the files and outputs the full URDF text.

URDFs of robotic arms are the main input to the MoveIt package.

## MoveIt Setup Assistant

The [MoveIt Setup Assistant](https://ros-planning.github.io/moveit_tutorials/doc/setup_assistant/setup_assistant_tutorial.html) is a GUI tool provided by MoveIt to set up a MoveIt project. This is the main bit of setup that needs to be done for MoveIt once the URDF has been created.

![image](https://user-images.githubusercontent.com/71604997/226372008-af28b275-9c78-49ab-a54c-bded0a3c4de4.png)

## The FollowJointTrajectory Action Server

The FollowJointTrajectory Action Server is the interface between MoveIt and the Rover. It is an [actionlib](http://wiki.ros.org/actionlib) action interface. Actions are interfaces that are similar to services in that they perform an action based on a request and then returns a response. The difference is that actions provide a subscription interface to listen to while the action is being performed. This is called the "feedback" of the action interface. The specific interface of the FollowJointTrajectory Action can be found [here](http://docs.ros.org/en/noetic/api/control_msgs/html/action/FollowJointTrajectory.html).

Actions are great for sending commands that take a long time to execute, which is why this interface is great for delivering the motion plan to the arm. The code for the action server can be found in src/teleop/jetson/arm_trajectory_server.py


## RVIZ Control

MoveIt offers an interface for controller for motion planning and arm placement through Rviz. The tool allows us to drag and drop the end effector of the arm wherever we want, use motion planning to move the arm to preset positions, and save/load positions on the fly while operating the rover.

For software purposes, what you need to know here is that when you "execute" a motion plan via Rviz, this will send a goal to the FollowJointTrajectory action server and begin sending the positions on the motion plan to Gazebo/ESW. 

![image](https://user-images.githubusercontent.com/71604997/226401288-cd41efcb-1170-4c13-90ed-27f0a53ec763.png)

It is also important to note that the preset poses that you set up in the MoveIt assistanta can be selected in this menu using the "Goal State" query dropdown.

![image](https://user-images.githubusercontent.com/71604997/226401606-cf0ae833-bb13-42a3-85e2-39766965a6e4.png)

For a more detailed description of the Rviz controls, check out the [MoveIt for Arm Operators page](https://github.com/umrover/mrover-ros/wiki/MoveIt-for-Arm-Operators)

## Gazebo Arm Simulator

![image](https://user-images.githubusercontent.com/71604997/226399467-47a7fdda-0dc3-4f16-8504-a99ea4edcef1.png)


The arm simulator is used for simulating the motion plans created by MoveIt on the real arm using the popular ROS physics simulation tool, Gazebo. You can launch it using the arm_gazebo_sim.launch file.

Gazebo uses a positon control interface very much like the actual rover arm. This position control interface is defined in the gazebo_controllers.yaml file in the mrover_arm packages config folder.

## Important Configuration Changes
There are a few important changes that must be made to the pre-generated MoveIt packages to work in our ecosystem.

- config/ros_controllers.yaml: This configuration create a JointGroupPositionController interface for interacting with the simulated arm in Gazebo
```yaml
# This is the controller that actually sends positions to the joint group in gazebo
gazebo_arm_controller:
  type: position_controllers/JointGroupPositionController
  joints:
    - joint_a
    - joint_b
    - joint_c
    - joint_d
    - joint_e
  # These PID Tunes suck, good enough for testing in sim though
  gains:
    joint_a:
      p: 100
      d: 1
      i: 1
      i_clamp: 1
    joint_b:
      p: 100
      d: 1
      i: 1
      i_clamp: 1
    joint_c:
      p: 100
      d: 1
      i: 1
      i_clamp: 1
    joint_d:
      p: 100
      d: 1
      i: 1
      i_clamp: 1
    joint_e:
      p: 100
      d: 1
      i: 1
      i_clamp: 1
``` 

-config/simple_moveit_controllers.yaml: point MoveIt to our FollowJointTrajectory action server
```yaml
# Specification for simple action server controller
controller_list:
  - name: arm_controller
    action_ns: follow_joint_trajectory
    type: FollowJointTrajectory
    default: True
    joints:
      - joint_a
      - joint_b
      - joint_c
      - joint_d
      - joint_e
```

config/gazebo_controllers.yaml: This file sets up feedback from Gazebo to a topic called /joint_states
```yaml
# This controller publishes joint_states topic from gazebo
joint_state_controller:
  type: joint_state_controller/JointStateController
  publish_rate: 50

```


- launch/demo_gazebo.launch: moveit_controller_manager must be set to simple
```xml
<!-- Changed value to simple instead of ros_control in order to use FollowJointTrajectory Action -->
    <arg name="moveit_controller_manager" value="simple" />
```

- launch/ros_controllers.launch: the controller_spawner node needs an arg that is the same name as your position controller you set up in ros_controllers.yaml
```xml
  <!-- Load the controllers -->
  <node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
    output="screen" args="gazebo_arm_controller "/>
```

## Setup for Arm Operation

Run `bash scripts/copy_arm_pkg.sh mrover_arm out` then `catkin build mrover_arm` then `rosdep install --from-paths src --ignore-src -r -y`
Hopefully you can then run `roslaunch mrover arm_control.launch` as mentioned in the MoveIt for Arm Operators wiki section.