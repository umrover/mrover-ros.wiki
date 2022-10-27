# Cameras

## Project Overview

The camera node manages the streams for the USB cameras on
the rover. It manages messages that tell it which camera devices to stream, at which
quality, and to which laptops and window streams.

--- 

The camera program running on the Jetson takes in requests of which cameras to stream and then publishes it to specific laptop and window stream. Each laptop should have a unique IP (10.0.0.7 or 10.0.0.8) and the window stream is determined using the port (5000, 5001, 5002, or 5003).
The Jetson can only capture video from 4 devices at one time.
We access the Jetson video devices using /dev/videoX where X is a number.

Because of bandwidth, we are limited in how many streams we can service at a time.

Our program streams the cameras to a specific stream using a library called jetson-utils, which uses GStreamer. Our base station laptops listen to the streams using GStreamer.

When the base station laptop listens to the stream at a particular endpoint and the Jetson is streaming camera feed to that specific endpoint, a screen will pop-up on the laptop. 

---


## Configuration

Configuration can be found in esw.yaml.

---

## Services - Server

The service is "change_cameras" and its service file is ChangeCameras.srv. The server is the cameras node and the client is the gui.

---


## Setup

### Installing jetson-utils

Do the following: 
Clone [jetson-utils](https://github.com/dusty-nv/jetson-utils) on the Jetson in home directory.

We use Python 3.8, so one should change the CMakeLists.txt insdie the jetson-utils/python/ folder and delete the if statement to force 3.8 to be used.

Then cd into the jetson-utils folder, then make a build folder, cd into that and run cmake .. then make.

```
git clone https://github.com/dusty-nv/jetson-utils
cd jetson-utils
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

### Copying systemd services

The systemd services are saved in system_services folder.
To copy the systemd services from the basestation, one should run the following:

```
cp system_services/rover-base-station-gstreamer* /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable rover-base-station-gstreamer-0.service
sudo systemctl enable rover-base-station-gstreamer-1.service
sudo systemctl enable rover-base-station-gstreamer-2.service
sudo systemctl enable rover-base-station-gstreamer-3.service
```

---

Instead of enable, one might also find the following useful: start, stop, restart, disable, and status.

## Running Code


The Jetson streaming service should be integrated in ROS. Just include the cameras node in the launch file.

The basestation service should be running in the background via systemd. Check the setup above for more information.


---
## Alternate Commands

Without the Jetson program, you can just run ```./jetson-utils/build/aarch64/bin/video-viewer /dev/video0 rtp://10.0.0.7:5000 --headless``` on the Jetson. 

On the base station, you can just run ```/usr/bin/gst-launch-1.0 -v udpsrc port=5000 caps="application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! autovideosink```