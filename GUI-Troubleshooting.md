# Errors with yarn
If you run into errors with yarn, more specifically yarnpkg since this is what rosdep will install, try running the following commands:
```bash
sudo apt remove yarnpkg
sudo apt install yarn
yarn --version <-- make sure it's 1.22.19
```
If you do not have the proper version of yarn, run the following commands to reinstall it with the latest binaries:
```bash
sudo apt remove yarn
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update -y
sudo apt install yarn
```
It should now be the correct version. Delete the mrover/src/teleop/gui/node_modules directory and then launch teleop once again.
```bash
roslaunch mrover teleop.launch
```