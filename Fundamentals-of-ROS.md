Here are some things to know about ROS

## Organization of ROS code
The top level organization of ROS code is a **package**. A package is simply a folder with a collection of ROS code. This git repository is the mrover package. Within it is both library code and executable for our Rover's localization, perception, navigation, and simulation. Packages often contain one or more **nodes**.  Nodes are simply executable processes that connect to the ROS network. For example, one node that we have is the state machine node that takes in various perception and localization data, makes decisions, and outputs a drive command for the rover. Nodes talk to each other via **topics**. A topic is simply a channel where nodes can publish or subscribe to data messages. The topic will have a particular message format. An example of a topic is `/camera/rgb`. This topic has a message type of `Image`. A camera driver might publish image messages to this topic and perception code might subscribe to the topic to process the images. 

Another thing to be aware of is launch files. Launch files are an XML specification for how to launch and configure a series of ROS nodes. Some old-timers might remember the days of running `./jarvis exec` in a big tmux session to individually bring up `percep`, `gps`, `nav`, `loc` and a handful of other processes that autonomy needed. ROS launch files elegantly solve this problem. Additionally, you might remember having to SSH between various jetsons to start processes on different processors. Launch files can also handle this. 

## Useful ROS commands
* `roscore` starts a ROS master service
* `rosnode list` shows you all the running nodes on the network
* `rostopic list` shows you all the topics. You can get further info about topics like the message type with other `rostopic` commands. 
* `rosrun <package-name> <node>` will run a particular node from the specified package 
* `roslaunch <package-name> <launchfile>` will run a particular launch file in the specified package 
* `roscd <package>` will navigate to where a package actually lives on your system 
* `apt install ros-<version>-<package>` will let you install existing ROS packages that are in the package repositories. For example, `apt install ros-noetic-moveit` installs the moveit package for ROS1 on Ubuntu 20.04. Note that some packages are not in the repositories and will have to be built from sources. More on this later. 
* `rosrun rqt_tf_tree rqt_tf_tree` shows the hierarchy of defined transformations 

## The whole setup.bash thing

## Catkin workspaces 

## URDFs 

## Robot State and Joint State Publishers 

## TF

## RViz 

## Gazebo 