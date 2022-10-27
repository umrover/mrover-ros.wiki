## Networking Setup

To set up networking on the Jetson, run `source scripts/networking_setup_jetson` on the Jetson.

To set up networking on the base station, run `source scripts/networking_setup_basestation` on the base station.

This will set up the environment variables needed for the ROS nodes to connect.

The IP of the Jetson should be set to 10.0.0.2 by default.

The IP of the base station should be manually set to include both 10.0.0.7/8 and 10.1.0.7/8.
The base station needs 10.0.0.7/8 to be on the same network as the Jetson.
The base station also needs 10.1.0.7/8 to be on the same network as the radios we use (which are 10.1.0.{3/4/5/6}).

To add an IP, one can run `sudo ip address {add/del} {insert_ip} dev {insert_ethernet_interface}`.
One can find the ethernet interface by running `ip addr`.
It is recommended to add 10.0.0.7/8 before adding 10.1.0.7/8.

For example, one might run `sudo ip address add 10.0.0.7/8 dev enp44s0`.

## USB Dev Rules

Our system's custom usb dev rules are located in roles/jetson_service/files/99-usb-serial.rules. To add a new one plug in your usb device and type:
```bash
sudo lsusb -v | grep 'idVendor\|idProduct\|iProduct\|iSerial'
```
Find your device and it's idVendor, idProduct, iProduct and iSerial numbers/tags (it is ok if your device doesn't have all that information). Go into the `/etc/udev/rules.d/99-usb-serial.rules` file on the Jetson and add a new line in this format:
```
SUBSYSTEM=="< your subsystem, normally tty for sub >", ATTRS{idVendor}=="< idVendor >", ATTRS{idProduct}=="< idProduct >", ATTRS{iProduct}=="< iProduct >", ATTRS{serial}=="< serial >", SYMLINK+="< name >"
```
The name can be anything. Save the file and reboot, you now should be able to access your serial device as `/dev/<name>`.

This is useful since we use USB Dev Rules to set up /dev/gps and /dev/imu.

Here are some useful links:
- [First part was useful](https://community.openhab.org/t/how-to-make-symlinks-for-usb-ports-in-linux-extra-java-opts/89615)
- [Further explanation](https://linuxconfig.org/tutorial-on-how-to-write-basic-udev-rules-in-linux)
- [Also helpful](https://inegm.medium.com/persistent-names-for-usb-serial-devices-in-linux-dev-ttyusbx-dev-custom-name-fd49b5db9af1)

### Camera Setup

See the following [link](https://github.com/umrover/mrover-ros/wiki/Cameras#setup) to see how to setup jetson-utils on the Jetson and the systemd services on the base station laptops.