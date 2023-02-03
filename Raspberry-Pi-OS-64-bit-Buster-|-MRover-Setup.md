# Requirements
Raspberry Pi 4 Model B (2GB+ is recommended)\
Micro SD Card (32GB+ recommended)\
Computer with SD card slot\
Micro SD card adapter (To SD card or usb)\
Flashing tool like [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [Balena Etcher](https://www.balena.io/etcher/)\
Monitor with HDMI (And a micro-HDMI to HDMI cable)\
Keyboard\
Mouse

# Start
Be wary using the RPi imager. 64-bit buster is NOT the default buster image on the Raspberry Pi Imager. \
Download 64-bit image from [here](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2021-05-28/). 

# Flashing
Use your preferred flashing tool to flash the image to the SD card. If flashing using a windows machine, windows will attempt to open the SD card as a drive. Sometimes this resets after flashing and windows re-enumerates it as a drive or fails to find the old drive. Basically just ignore the windows file system while flashing. Once RPi Imager or Balena Etcher say the flashing is done and the SD card can be ejected, then you are done.

## Using RPi Imager
You can configure WiFi and SSH settings as part of the flashing process. Click the gear icon in the bottom right. This will work for regular private networks and hotspots. This will not work for unsecured networks (no password) or wpa2 enterprise networks such as MWireless or Eduroam.

# Internet
You can edit the network settings to set up internet in 3 ways.
1. If using the Raspberry Pi Imager, edit the wireless LAN settings (Bottom right gear icon). WiFi should connect shortly after booting. This will only work for networkds/SSID's that have passwords. Michigan WiFi will not work (MWireless or Eduroam).
2. After flashing the SD card, edit the `network-config` file. 
3. Once on the Pi edit the netplan file with `sudo nano /etc/netplan/50-cloud-init.yaml`. Add SSID and password. For networks without passwords, add the network as so `"network":{}`, without the password field below. After changing the netplan file, run `sudo netplan apply` to apply changes and connect. After setup, wifi should connect automatically.
4. Use an ethernet cable.

# SSH
If you are on a private LAN or hotspot, you should be able to SSH into the Pi given that you enabled it when flashing. To find the IP address of the Pi, you can either type `ifconfig` into the console and look for the wlan0 ipv4 or hover your mouse over the WiFi symbol in the top right of the desktop. You can run `ping <ip>` to see if your host device can see the Pi on the network. SSH from the host by running `ssh pi@<ip>` for example `ssh pi@10.0.0.1`. The default username is `pi` and the default password is `rasbperry`. These can be set during the flashing process.

# Packages
The OS image should come with python3. Make sure it is python >= 3.7 with `python3 --version`. If not, install with `sudo apt install python3.7`.
Make sure you have the latest pip version too, pip >= 22. Check with `python3 -m pip --version`. If not, upgrade with `python3 -m pip install --upgrade pip`.

# Moteus, Pi3Hat, and Tview
Install Moteus with `python3 -m pip install moteus`\
Install Moteus Pi3Hat with `python3 -m pip install moteus-pi3hat`\
Install Moteus Tview with:\
`sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole`\
`sudo pip3 install asyncqt importlib_metadata pyelftools`\
`sudo pip3 install --no-deps moteus moteus_gui`

Run tview with `python3 -m moteus_gui.tview --devices=1` OR `tview`\
You can select the number of motei to connect to with `-t` followed by ids\
Ex. `tview -1 0 1 2` will attempt to connect to 3 motei of id 0, 1, and 2.

For more info, see [this](https://github.com/mjbots/moteus/blob/main/docs/getting_started.md).

# Ros-noetic and catkin
Follow the tutorial for installing ros-noetic and setting up the mrover-ros repo on Ubuntu 20.04 located [here](https://github.com/umrover/mrover-ros/wiki/2.-Install-ROS). Since Ubuntu and Buster are both debian based - this is ok.
NOTE: You can skip the NodeJS and Yarn steps.
## Important
#### Update: The packages being built on the RPi should not be too intense anymore. Building with `catkin build` works. However, the preferred method is to build with the following command `catkin build --cmake-args -D DEVICE=raspi4`. This should only build what is necessary for the Pi.
(For Raspberry Pi's with 2G or less of RAM) Do not run just `catkin build`. The default build command will attempt to use all processor cores on the Raspberry Pi to speed up building. At least for the mrover package this could cause the Pi to run out of memory. Instead run `catkin build -j 1`. The `-j` options specifies the maximum amount of jobs to start - essentially it limits the amount of cores the build process can use. Keep in mind when building on Pi's with more memory. You can also keep track of memory usage on the Pi by opening another terminal and using the command `top`.

# Sourcing setup
The ROS node launched on the Pi typically gets launched through root SSH during rover operation. Therefore, it is most convenient to source upon root shell startup. 
1. Open root shell with `sudo su`.
2. Open bashrc with `nano ~/.bashrc`.
3. Add these lines to the bottom.\
`source /opt/ros/noetic/setup.bash`\
`source /home/pi/catkin_ws/devel/setup.bash`\
`source /home/pi/catkin_ws/src/mrover/scripts/networking_setup_pi`
4. Press Ctrl + X and then press enter to save

## Building
Flags can be added to the build process by invoking the `--cmake-args` argument. \
Build on the Pi with this command: 'catkin build -j1 --cmake-args -D DEVICE=raspi4'\
The command `catkin build -j1 --cmake-args -D DEVICE=raspi4` will create the variable `DEVICE` with value "raspi4" as part of the build context. It can be accessed in the CMakeLists.txt file and printed out to console like so: `message("test message: ${DEVICE}")`\
Flags like these will stay until overwritten. This means if the following command is run `catkin build -j1` without the DEVICE variable set, the last set value of TEST_FLAG will be used.\

## Launching
The Pi ROS node can be launched with `roslaunch mrover pi.launch`
 