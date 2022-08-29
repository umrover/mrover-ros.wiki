## GUI Setup
The Base Station GUI requires a little bit of additional setup when compared to the rest of the codebase on account of it being a web app as opposed to a Python/C++ script.

First, you will need to install yarn on your system, this will act as the package manager for all of the javascript libraries used for the GUI.
``` bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install yarn
```

Then you will need to navigate to the src/teleop/gui directory of the mrover code workspace.

```bash
roscd mrover
cd src/teleop/gui/
```

Then use yarn to install the dependencies that are defined in the package.json file in this directory.

```bash
sudo yarn install
```

If you are having trouble installing yarn, you may need to update your version of node.

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Make sure that you have all dependencies installed and have built your workspace.
```bash
rosdep install --from-paths ~/catkin_ws/src --ignore-src -y --rosdistro=noetic
catkin build
```

Now that you have installed all of the necessary packages you can run 
```bash
roslaunch mrover teleop.launch
```

This will launch the ROS bridge server that allows the GUI to send ROS topics messages, as well as webpack dev server to run the GUI code and allow for live reloading and other nice features for web development. Open your browser and navigate to http://localhost:8080/ and the GUI should be running.