## Cameras

The systemd services need to be setup properly so that camera feed will pop up on the laptops.

```
roscd mrover
cp system_services/rover-base-station-gstreamer* /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable rover-base-station-gstreamer-0.service
sudo systemctl enable rover-base-station-gstreamer-1.service
sudo systemctl enable rover-base-station-gstreamer-2.service
sudo systemctl enable rover-base-station-gstreamer-3.service
```

# Network 
See https://github.com/umrover/mrover-ros/wiki/Setting-up-static-IPs