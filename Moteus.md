# Moteus

## Project Overview

The Moteus controllers are used to control the brushless motors on the rover.

## Raspberry Pi

A Raspberry Pi will be used to control the moteus, along with a moteus pi3hat which is able to support multiple CAN buses.

The arm motors will be on a CAN bus that is separate from the drive motors.

## Drive

There are six moteus being used for each of the six wheel motors on the rover.

Each motor is assigned a unique CAN ID as defined in the esw.yaml.
Each moteus uses a hall sensor to control the commutation for the motor.

The moteus operates in velocity control.

## Watchdog

A watchdog timeout of 1.0 seconds is used.

If communication between the base station and rover is lost (after 1.0s), then the rover will tell the moteus to turn its velocity to 0.

If communication between the rover node and moteus is lost (if the moteus does not receive a new CAN message after 1.0s), then the moteus driver will be disengaged from the motor. 
