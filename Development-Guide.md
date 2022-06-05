## Representing Poses
First, some backround information:

### Quaternions
A quaternion is a 4 element vector [x,y,z,w] used to represent the orientation of an object in 3D space.

### Pose
An object's pose refers to both its position and orientation in space.

### SE(3)
The Special Euclidean group in 3 dimensions, denoted as SE(3), is a topological space consisting of 3D rotations and translations. You can think of it as the set of all possible 3D poses (?).

We created the `SE3` class in order to represent 3D poses. This is essentially just a wrapper class around ROS's own geometry_msgs/Pose that provides utility functions for common operations on poses. See the docstrings in SE3.py for details on creating and using `SE3` objects.
