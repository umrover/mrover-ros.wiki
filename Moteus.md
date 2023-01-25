# Moteus

## Project Overview

The Moteus controllers are used to control the brushless motors on the rover.

## Configuration and PID tuning

To configure the moteus, you would first like to change some of the settings through the GUI called tview. Settings you'd like to change include the current limit, PID values, CAN ID, and others.

To open tview, run ```python3 -m moteus_gui.tview```. If you would like to run various targets, run something like ```python3 -m moteus_gui.tview --target 1,2```. If you are unable to detect a CAN-FD transport (if you have the fdcanusb connected), you should run the command ```sudo chmod a+rw /dev/ttyACM0```.

To calibrate using the hall sensors that we use, run the following, while changing the pole pairs and bandwidth as needed:
```bash
moteus_tool -t 1 --calibrate --cal-hall --cal-motor-poles 14 --cal-ll-resistance-voltage 0.8 --cal-bw-hz 220 --encoder-bw-hz 220
```

Values of PID that are somewhat reasonable: P=0.5, I=0.0, D=0.05. P=0.4, I=0.0, D=0.03. P=0.5, I=0.0, D=0.04.

Changing the I limit does not do anything if the ilimit is 0 (which is fine for basic velocity control applications).

## Raspberry Pi

A Raspberry Pi will be used to control the moteus, along with a moteus pi3hat which is able to support multiple CAN buses.

The arm motors will be on a CAN bus that is separate from the drive motors.

## Drive

There are six moteus being used for each of the six wheel motors on the rover.

Each motor is assigned a unique CAN ID as defined in the esw.yaml.
Each moteus uses a hall sensor to control the commutation for the motor.

The moteus operates in velocity control.

### Configuring Moteus for Drive  
#### TODO

## Watchdog

A watchdog timeout of 1.0 seconds is used.

If communication between the base station and rover is lost (after 1.0s), then the rover will tell the moteus to turn its velocity to 0.

If communication between the rover node and moteus is lost (if the moteus does not receive a new CAN message after 1.0s), then the moteus driver will be disengaged from the motor. 
