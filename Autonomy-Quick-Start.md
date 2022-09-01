This assumes that you have already installed (and verified) ROS for our system if not follow this [tutorial](https://github.com/umrover/mrover-ros/wiki/2.-Install-ROS) 

This tutorial will take you through starting up the autonomy system and running the navigation code to hopefully be able to see the rover run in simulation.

From catkin_ws first run the navigation launch file: 

`roslaunch mrover navigation.launch`

This starts the simulation environment and starts all necessary nodes for the autonomy mission.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/20312121/187812234-844573b7-7668-4a1f-bd37-5b6bb39a66f0.png">
<img width="400" alt="image" src="https://user-images.githubusercontent.com/20312121/187812246-5f82cebf-616c-498d-a314-daacc54ccf1e.png">


Next from another terminal window/tab (in catkin_ws) run:

`python3 src/mrover/src/state-visualizer/visualizer.py`

This will launch a state machine visualizer that should show you the structure of the state machine as well as highlight the current active state.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/20312121/187812114-73dfb5c7-68e0-4f31-9798-1008e26c0794.png">

Now, from another terminal window/tab (in catkin_ws) run:

`python3 src/mrover/scripts/debug_course_publisher.py`

This will publish a test course to the navigation system and you should start to see the rover moving towards the waypoint and completing the autonomy mission as well as updates on the state machine visualizer regarding what state the rover is in.