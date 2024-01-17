# Brushless Motors (Moteus)

## Project Overview

The Moteus controllers are used to control the brushless motors on the rover. We use the Raspberry Pi and the Pi3Hat to communicate to the motei that are located by the drive and arm joints via CAN. The three arm brushless motors (Joints C, D, and E) are connected on one CAN bus, all the left drive wheels are connected on another CAN bus, and all the right drive wheels are connected on the last CAN bus (result in three total CAN buses).

---

# Important (last updated 2/13/2023)


## 2024 DRIVE (updated 1/17/2024)

- To calibrate: `moteus_tool --calibrate --cal-hall --cal-motor-poles 28`
- Use AUX1
- Use hall pins 0, 1, 2

## FOR DRIVE and ARM JOINT C:
To calibrate
```bash
moteus_tool -t 1 --calibrate --cal-hall --cal-motor-poles 14 --cal-ll-resistance-voltage 0.8 --cal-bw-hz 160 --encoder-bw-hz 30
```
Where 1 can be swapped between 0,1,2,3,4,5 for the drive system and 6 for joint c. 

The current limit should be changed in the config file to 4.8 A (max rated current is 9.28 of the motor).

The PID values are P=0.5, I=0.0, D=0.05.

The max torque is 0.3 Nm

We use this motor for all 6 motors: https://www.maxongroup.com/maxon/view/product/614949

## FOR ARM JOINT D AND E

```bash
moteus_tool -t 7 --calibrate --cal-hall --cal-motor-poles 16 --cal-bw-hz 160 --encoder-bw-hz 30
```
Where 7 can be swapped between 7 and 8. 

The current limit should be changed in the config file to 2.5 (rated current of nanotec motors is 3.26 A).

The PID values are P=0.5, I=0.0, D=0.05.

The max torque is 0.13 Nm.

We use this motor for joint D and E motors: https://us.nanotec.com/products/1787-df45l024048-a2

---

## Configuration and PID tuning

To configure the moteus, you would first like to change some of the settings through the GUI called tview. Settings you'd like to change include the current limit, PID values, CAN ID, and others.

To save a particular configuration, use `sudo moteus_tool -t X --dump-config > filename.cfg`. Run this through the the moteusConfigCalib.py script found in /scripts/moteusConfigCalib.py. It will spit out "filename_write.cfg". You can use `sudo moteus_tool -t X --write-config filename_write.cfg` to write the config to moteus X.

To open tview, run ```python3 -m moteus_gui.tview```. If you would like to run various targets, run something like ```python3 -m moteus_gui.tview --target 1,2```. If you are unable to detect a CAN-FD transport (if you have the fdcanusb connected), you should run the command ```sudo chmod a+rw /dev/ttyACM0```.
  
In case you want to configure the Moteus Manually you can follow these steps: 
* In order to set the CAN ID open config > id > change value to desired ID
![2023-02-24-004111_1920x1080_scrot](https://user-images.githubusercontent.com/45600974/224767434-1aabc0b0-ecf4-44b8-9a19-664bfe6c779b.png)
* Re-open tview and run `conf write`
* Open aux 2 or the port (your hall lines are on) int the config page of tview
* Disable spi
* Set hall enable to true
* Set pins 2 and 3 to work on hall mode (these are the debug pins on the Moteus), also enable pull ups
* Find out if the 3rd pin is connected to pin 1 or pin 0 [here](https://github.com/mjbots/moteus/blob/main/docs/reference.md#aux2--abs), set that to work on hall mode also enable pull ups.
![2023-02-24-004159_1920x1080_scrot](https://user-images.githubusercontent.com/45600974/224767679-a2110b0a-faf7-4f45-a012-8614be7283e7.png)
* Go to motor position > sources > 0 > aux number and set it to 2, also set it to hall mode
![2023-02-24-004235_1920x1080_scrot](https://user-images.githubusercontent.com/45600974/224767776-bcc2e86a-0ea6-4e47-b42b-956edfb1e0da.png)
* Go to config => servo => pid_position; set the PID values 
  kp = 0.5; ki = 0; kd = 0.05 for the Maxon motors.
* Set max current to 4 A
* Set max_position_slip to 10
![2023-02-24-004304_1920x1080_scrot](https://user-images.githubusercontent.com/45600974/224767880-270bd5f1-536a-4951-9a50-a2b72657797a.png)
* config > servopos  > position_min = nan
* config > servopos  > position_max = nan
![2023-02-24-004323_1920x1080_scrot](https://user-images.githubusercontent.com/45600974/224767917-8f0d06cb-3df7-4bc7-8048-20cae6f73e3e.png)
* Run `conf write` to save the configuration to memory

Changing the I limit does not do anything if the ilimit is 0 (which is fine for basic velocity control applications).

## Watchdog

A watchdog timeout of 1.0 seconds is used.
If communication between the jetson_teleop node and the brushless_motors node is lost (after 0.1s), then the brushless_motors node will tell the moteus to turn its velocity to 0. This basically means means that jetson_teleop stopped receiving updated commands from the basestation (or from navigation).

If communication between the rover node and moteus is lost (if the moteus does not receive a new CAN message after 0.1s), then the moteus driver will be placed in brake mode. 

MOTEUS_RESPONSE_TIME_INDICATING_DISCONNECTED_S = 0.01
ROVER_NODE_TO_MOTEUS_WATCHDOG_TIMEOUT_S = 0.1

# Appendix

### Pinout

Source is Moteus Documentation Google Sheet
![image](https://user-images.githubusercontent.com/71603173/232091633-c050fcc9-e785-41a2-868f-a25930c68b9d.png)

### Topics

Source is Teleop ESW ICD Sheet Google Sheets
![image](https://user-images.githubusercontent.com/71603173/232092947-f2d5ca7d-614e-49f6-bd63-a4b3e74e78f0.png)

