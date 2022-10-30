# Installing the GUI dependencies for the first time
```bash
cd mrover/src/teleop/gui <-- Navigate to GUI directory
./gui_install.sh
```
This will ensure that you have installed both yarn and node as well as check node_modules to make sure that all of the packages in it are up to date with our package.json

# Errors with yarn
If you run into errors with Yarn or Node:
```bash
sudo apt remove yarn
sudo apt remove yarnpkg
sudo apt remove nodejs
cd mrover/src/teleop/gui <-- Navigate to GUI directory
./gui_install.sh
```

Then try launching teleop.launch once again
```bash
roslaunch mrover basestation.launch
```