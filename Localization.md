## EKF

## Stater project: filter data with a KF

## Map frame vs Odom frame
When determining and defining where the robot is, we have to deal with an inherent tradeoff in data quality. Usually data sources can be either locally accurate but subject to long term drift, or they can be consistently accurate on a global scale but subject to local jumps, but it is much more difficult to get data that is both globally and locally accurate.

This problem is addressed by the standards introduced in [REP 105](https://www.ros.org/reps/rep-0105.html) (which you should read to get a general overview). Unfortunately, the REP uses some misleading terms and gives a somewhat confusing explanation, so here is a hopefully more clear way of explaining it:

### local vs global accuracy
TODO

### `map`
Since pose is relative (see SE3 wiki entry), we need to define where the robot is relative to some "fixed" frame. Fixed in this case means it does not move relative to the thing/place we are navigating in, which we will call the world. We will use the "map" frame as our fixed frame, and the pose of the robot will be defined relative to that frame, i.e. it will be defined as a transform from map to the robot.

### `base_link`
The base_link frame is simply the frame of the robot. It is rigidly attached to the robot, and in our case is located at the center of the chassis (TODO: is this true?).

### `odom`
The odom frame is an intermediate frame in between map and base_link. It doesn't really have a physical representation, but it gives us a good way to separate local and global data sources. Odom essentially acts as a local reference frame for the robot. This means that the pose of the robot relative to the odom frame should always be locally accurate, but doesn't need to be globally accurate.

TODO: transforms between frames and how they solve the problem, how to use them etc


