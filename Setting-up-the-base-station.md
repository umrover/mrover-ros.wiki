## Gui

See [this](https://github.com/umrover/mrover-ros/wiki/GUI-Setup-and-Troubleshooting) page for how to get the GUI working on your computer.

## Cameras

The systemd services need to be setup properly so that camera feed will pop up on the laptops.

One should first run echo $DISPLAY and see if it is 0 or 1. Modify the system_services/rover-base-station-gstreamer-0.service (and other number) files to be consistent with the number.

Then run the following.

```
roscd mrover
sudo cp system_services/rover-base-station-gstreamer* /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable rover-base-station-gstreamer-0.service
sudo systemctl enable rover-base-station-gstreamer-1.service
sudo systemctl enable rover-base-station-gstreamer-2.service
sudo systemctl enable rover-base-station-gstreamer-3.service

```

You will also need to go to Startup Applications Preferences and then click Add, put in a name like "gstreamer" and then put the following for the command:
```
sudo systemctl restart rover-base-station-gstreamer-0.service && sudo systemctl restart rover-base-station-gstreamer-1.service && sudo systemctl restart rover-base-station-gstreamer-2.service && sudo systemctl restart rover-base-station-gstreamer-3.service
```

This will start the service when you reboot the computer.
If you want to let the actions take effect immediately, type the following as well:

```
sudo systemctl daemon-reload
sudo systemctl start rover-base-station-gstreamer-0.service
sudo systemctl start rover-base-station-gstreamer-1.service
sudo systemctl start rover-base-station-gstreamer-2.service
sudo systemctl start rover-base-station-gstreamer-3.service
sudo systemctl restart rover-base-station-gstreamer-0.service
sudo systemctl restart rover-base-station-gstreamer-1.service
sudo systemctl restart rover-base-station-gstreamer-2.service
sudo systemctl restart rover-base-station-gstreamer-3.service
```

# Science Laptop and Raman

```
roscd mrover
sudo cp system_services/rover-science-laptop-raman.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable rover-science-laptop-raman.service
```

Also just run

```
sudo systemctl daemon-reload
sudo systemctl start rover-science-laptop-raman.service
sudo systemctl restart rover-science-laptop-raman.service
```

Finally, run ```sudo python3 ~/pyCCDGUI/pyCCDGUI.py``` (depends on where you downloaded pyCCDGUI. Make sure to open the Raman wiki page for details).

# Network 
See https://github.com/umrover/mrover-ros/wiki/Setting-up-static-IPs