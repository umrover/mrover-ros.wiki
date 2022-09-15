# Errors with yarn
If you run into errors with Yarn or Node:
```bash
sudo apt remove yarn
sudo apt remove nodejs
cd ~/catkin_ws <-- This will be wherever your mrover catkin workspace is located
catkin build
```

Then try launching teleop.launch once again
```bash
roslaunch mrover teleop.launch
```