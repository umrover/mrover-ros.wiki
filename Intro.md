Welcome to the wiki for MRover's Autonomy ROS Stack.


## Organization of ROS code
ROS is an open source framework for developing robotics software. It is short for robot operating system, but it is not truly an operating system like Ubuntu or Windows. Instead it is "middle-ware" that provides some common things needed for a robotic system. Robots typically run many pieces of software ranging from high level autonomy like computer vision to lower level software like device drivers and control loops. In many cases, this software is even distributed across computing devices such as on peripheral microelectronics driving sensors offboard a main computer or on high powered servers communicating with onboard computers via radio. ROS provides the following capabilities: 
* Interprocess communication via publisher-subscriber model 
* Communication between distributed processes over serial, network, and other types of connections
* Its own build system (Catkin) that isolates build environments and provides simple dependency resolution 
* Package management to rapidly pull in and run existing open-source ROS code and libraries for your robot 
* Tight integration with the Gazebo simulation environment 
* Fantastic tooling and infastructure for things like IK, motion planning, visualization, and localization 
* Much more 
