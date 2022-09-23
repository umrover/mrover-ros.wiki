### Download NVIDIA SDKManager on Host Computer

Download the proper version for your system here: https://developer.nvidia.com/nvidia-sdk-manager

You may have to make a NVIDIA developer account prior to this

I used Ubuntu 20.04.5 LTS so I installed the `.deb` version, for that run `sudo apt install ./sdkmanager_*.deb`

Make sure `tlp` is not installed on your system!!! For some reason it breaks the flashing.

### Boot the Jetson in recovery mode

First power off the Jetson completely. Use a jumper cable to connect pins 9 and 10 (see this video for help: https://youtu.be/s1QDsa6SzuQ). There should be two free pins on the right after hooking it up.

Plug in power to boot up.

Connect to the Micro USB port on the Jetson with the other side of the cable going into your host computer.

Run `sdkmanager` in terminal to open the flasher.

### Install Jetpack

Install the latest version of Jetpack. As of writing this it was 5.0.2

### Building OpenCV for the Jetson

The default OpenCV that ships with the Jetson does not have the libopencv-contrib-dev package installable for some reason. So I cloned https://salsa.debian.org/science-team/opencv and ran `debuild -uc -us -b` in the root directory to generate `.deb` pacakges. I then transfered them to the Jetson and installed them.

