Here are some things to know about ROS

## Organization of ROS code
The top level organization of ROS code is a **package**. A package is simply a folder with a collection of ROS code. This git repository is the mrover package. Within it is both library code and executable for our Rover's localization, perception, navigation, and simulation. Packages often contain one or more **nodes**.  Nodes are simply executable processes that connect to the ROS network. For example, one node that we have is the state machine node that takes in various perception and localization data, makes decisions, and outputs a drive command for the rover. Nodes talk to each other via **topics**. A topic is simply a channel where nodes can publish or subscribe to data messages. The topic will have a particular message format. An example of a topic is `/camera/rgb`. This topic has a message type of `Image`. A camera driver might publish image messages to this topic and perception code might subscribe to the topic to process the images. 

Another thing to be aware of is launch files. Launch files are an XML specification for how to launch and configure a series of ROS nodes. Some old-timers might remember the days of running `./jarvis exec jetson/<project>` over and over again in a big tmux session to individually bring up `percep`, `gps`, `nav`, `loc` and a handful of other processes that autonomy needed. ROS launch files elegantly solve this problem. Additionally, you might remember having to SSH between various jetsons to start processes on different processors. Launch files can also handle this. 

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
For ROS packages that are not packaged with apt we can instead build them from source. This is also the workflow for our Mrover package since we are always actively developing and are not creating releases. ROS packages must be built in a catkin workspace, which is a special directory structure that the catkin build system uses. A brand new catkin workspace can be created by the following:
1. `mkdir mrover-catkin` (or whatever you want to call the workspace) 
2. `cd mrover-catkin`
3. `mkdir src`
4. `catkin init` 
5. `git clone git@github.com:niwhsa9/mrover.git` into `src`
5. `catkin build`
At this point, you should see that catkin has generated some new directories. The build directory contains 
* `src` which is where you should clone packages you want to develop with
* `build` which has files for the build system 
* `devel` which is where targets go and has a very specific directory structure 

To start developing a package, simply clone the package directory into `src` and run `catkin build`. Note that catkin build invokes the compiler and some other catkin initialization for your package. For python packages you do not have to catkin build for each change to `.py` files since python is interpreted. 

In order to actually execute code in your workspace you must run `source devel/setup.bash`. This sets environment variables like `PYTHON_PATH` to point toward the devel directory so that your code can correctly resolve dependencies. It is important to do this each time you want to run code in the workspace. Note that once you've sourced the `setup.bash` you can do things like `rosrun mrover navigation.py` and ROS is aware of the `mrover` package. 

One useful thing about catkin workspaces is that they provide isolation. Because we have to source the setup.bash for each indiviudal workspace, I could have different versions of the same package in different catkin workspaces for different projects without them interfering with each other. 

## URDFs 

## Robot State and Joint State Publishers 

## TF

## RViz 

## Gazebo 