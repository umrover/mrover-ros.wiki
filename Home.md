Welcome to the Wiki for MRover's Autonomy ROS Package.


## What is ROS? 
ROS is an open source framework for developing robotics software. It is short for robot operating system, but it is not truly an operating system like Ubuntu or Windows. Instead it is "middle-ware" that provides some common things needed for a robotic system. Robots typically run many pieces of software ranging from high level autonomy like computer vision to lower level software like device drivers and control loops. In many cases, this software is even distributed across computing devices such as on peripheral microcontrollers driving sensors or on high powered servers communicating with onboard computers via radio. ROS provides the following capabilities: 
* Interprocess communication via publisher-subscriber model 
* Communication between distributed processes over serial, network, and other types of connections
* Its own build system (Catkin) that isolates build environments and provides simple dependency resolution 
* Package management to rapidly pull in and run existing open-source ROS code and libraries for your robot
* Tight integration with the Gazebo simulation environment 
* Fantastic tooling and infastructure for things like IK, motion planning, visualization, and localization 
* Much more 

ROS is the standard for research in robotics and there is a huge, very active community behind it. This also means there are lots of online resources to learn about ROS. 

## FAQ about ROS
Q: Are we limited to only using ROS libraries and packages since we are using ROS? 
A: No. Ros 

Q. What does it mean for a program to be a "ROS program"? 
A. Typically this would mean that the program is connected to the ROS network 

Q. How does the interprocess communication actually work? 
A. It is implemented via UDP. There is a ROS master server which is configured by the enviornment variable `ROS_MASTER_URI` which by default is set to `localhost`. Each device must specify its `ROS_IP` and connect to the master server, which knows about the various channels of information and the running nodes across devices. 
 


