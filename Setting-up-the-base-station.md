## Gui

See [this](https://github.com/umrover/mrover-ros/wiki/GUI-Setup-and-Troubleshooting) page for how to get the GUI working on your computer.

## Cameras

The systemd services need to be setup properly so that camera feed will pop up on the laptops.

One should first run echo $DISPLAY and see if it is 0 or 1. Modify the system_services/rover-base-station-gstreamer.service file to be consistent with the number.

Then run the following.

```
roscd mrover
cp system_services/rover-base-station-gstreamer* /etc/systemd/system
sudo systemctl daemon-reload
sudo cp system_services/rover-gstreamer.sh /usr/bin/
sudo chmod +x /usr/bin/rover-gstreamer.sh
sudo systemctl enable rover-base-station-gstreamer.service

```

# Network 
See https://github.com/umrover/mrover-ros/wiki/Setting-up-static-IPs