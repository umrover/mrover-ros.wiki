# Moteus

## Project Overview

The Moteus controllers are used to control the brushless motors on the rover.

---

# Important (last updated 2/13/2023)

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

We use this motor for all 6 motors: https://us.nanotec.com/products/1787-df45l024048-a2

---

## Configuration and PID tuning

To configure the moteus, you would first like to change some of the settings through the GUI called tview. Settings you'd like to change include the current limit, PID values, CAN ID, and others.

To save a particular configuration, use `sudo moteus_tool -t X --dump-config > filename.cfg`. Run this through the the moteusConfigCalib.py script found in /scripts/moteusConfigCalib.py. It will spit out "filename_write.cfg". You can these use `sudo moteus_tool -t X --write-config filename_write.cfg` to write the config to moteus X.

To open tview, run ```python3 -m moteus_gui.tview```. If you would like to run various targets, run something like ```python3 -m moteus_gui.tview --target 1,2```. If you are unable to detect a CAN-FD transport (if you have the fdcanusb connected), you should run the command ```sudo chmod a+rw /dev/ttyACM0```.

Changing the I limit does not do anything if the ilimit is 0 (which is fine for basic velocity control applications).

## Raspberry Pi

A Raspberry Pi will be used to control the moteus, along with a moteus pi3hat which is able to support multiple CAN buses.

The arm motors will be on a CAN bus that is separate from the drive motors.

## Watchdog

A watchdog timeout of 1.0 seconds is used.

If communication between the base station and rover is lost (after 1.0s), then the rover will tell the moteus to turn its velocity to 0.

If communication between the rover node and moteus is lost (if the moteus does not receive a new CAN message after 1.0s), then the moteus driver will be disengaged from the motor. 

# Drive

There are six moteus being used for each of the six wheel motors on the rover.

Each motor is assigned a unique CAN ID as defined in the esw.yaml. It is currently 0, 1, 2, 3, 4, and 5.
Each moteus uses a hall sensor to control the commutation for the motor.

The moteus operates in velocity control.
