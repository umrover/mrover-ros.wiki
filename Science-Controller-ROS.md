**Context**: On our rover, we have a PCB that is responsible for the science system (excluding motors). Take a look at the below picture to see a draft of all the devices on the rover and see where the science PCB fits into the system.

![ESW System 2024 drawio](https://github.com/umrover/mrover-ros/assets/71603173/13eb49e7-a9c3-4e05-b9bf-7684708c8dbd)

![ESW Software drawio](https://github.com/umrover/mrover-ros/assets/71603173/a55d9f73-6df6-4c02-932a-4935b6ff1c42)

**Problem**: We have to write a ROS node to connect the science PCB to teleop.
