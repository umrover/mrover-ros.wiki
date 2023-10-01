## Context

We have temperature, current, and voltage (?) sensors on the PDB to keep tabs on how the PDB is doing. 
This diagram shows how this ROS node fits in with the rest of ESW
![ESW Software drawio](https://github.com/umrover/mrover-ros/assets/71603173/0fd93cbc-5830-46c7-a8be-69e6d66915bc)

## Problem

The data from the sensors need to get from the the sensors to teleop to be displayed on the basestation.

## Solution

* Develop ROS software (C++) to process the information from the CAN Node
* Send a service to teleop (pdb.srv)

