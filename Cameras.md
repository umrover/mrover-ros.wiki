# Cameras

## Project Overview

The camera node manages the streams for the USB cameras on
the rover. It manages messages that tell it which camera devices to stream, at which
quality, and to which laptops and window streams.

--- 

The way how camera streaming works is that there must be two devices that talk to each other, each assigned a unique IP.

Our Jetson is usually the one that streams (IP is 10.0.0.2) camera feed to the primary base station laptop (IP is 10.0.0.7) and sometimes the secondary science laptop (IP is 10.0.0.8). Each laptop can process different feeds via different ports, so we allow laptops to support 4 different feeds at ports 5000, 5001, 5002, and 5003.

The Jetson can only capture video from 4 devices at one time. We access the Jetson video devices using /dev/videoX where X is a number.


Our program streams the cameras to a specific stream using the python library OpenCV, which uses GStreamer. Our base station laptops listen to the streams using GStreamer using system services.

---

## Setup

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

---
## Backup Commands

Without the Jetson program, you can just run

```./jetson-utils/build/aarch64/bin/video-viewer /dev/video0 rtp://10.0.0.7:5000 --headless```

on the Jetson. 

On the base station, you can just run

```/usr/bin/gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! autovideosink```

---

## Appendix

### Services

Source is the Teleop ESW ICD Sheet Google Sheets
![image](https://user-images.githubusercontent.com/71603173/232089337-c91b6f7f-4400-4b1f-9e74-e2d94fdb08f7.png)
