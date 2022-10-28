## Cameras

The systemd services need to be setup properly so that camera feed will pop up on the laptops.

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