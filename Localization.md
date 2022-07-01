## EKF

## Starter project: filter data with a KF

## TODO: copy/adapt [David's RTK wiki page](https://github.com/umrover/mrover-workspace/wiki/Introduction-to-RTK) (and any other useful pages) from the old mrover workspace into here 

## Map frame vs Odom frame
When determining and defining where the robot is, we have to deal with an inherent tradeoff in data quality. Usually data sources can be either locally accurate but subject to long term drift, or they can be consistently accurate on a global scale but subject to discrete jumps, but it is much more difficult to get data that is both globally and locally accurate.

This problem is addressed by the standards introduced in [REP 105](https://www.ros.org/reps/rep-0105.html) (which you should read to get a general overview). Unfortunately, the REP uses some misleading terms and gives a somewhat confusing explanation, so here is a hopefully more clear way of explaining it.

First, a few important notes and definitions:

### local vs global accuracy
In the context of localization, we often talk about local and global accuracy, so we need to be very clear about what these things mean. TODO

### abstraction of sensor data sources into transforms, global sensor tf vs local sensor tf
TODO

![image](https://user-images.githubusercontent.com/32557768/176823827-a4c61cc4-6ba2-439a-bf2e-8cc24bcfda09.png)

### `map`
Since pose is relative (see SE3 wiki entry), we need to define where the robot is relative to some "fixed" frame. Fixed in this case means it does not move relative to the thing/place we are navigating in, which we will call the world. We will use the "map" frame as our fixed frame, and the pose of the robot will be defined relative to that frame, i.e. it will be defined as a transform from map to the robot.

### `base_link`
The base_link frame is simply the frame of the robot. It is rigidly attached to the robot, and in our case is located at the center of the chassis (TODO: is this true?).

### `odom`
The odom frame is an intermediate frame in between map and base_link. It doesn't really have a physical representation, but it gives us a good way to separate local and global data sources. Odom essentially acts as a local reference frame for the robot. This means that the pose of the robot relative to the odom frame should always be locally accurate, but doesn't need to be globally accurate.

There are two transforms we need to define in order to connect these three frames, which thereby defines the pose of the robot:

### `odom_to_base_link`
The transform from the odom frame to the base_link frame, which we will call odom_to_base_link, will be defined using locally accurate sensor data. This means the pose of the robot in the odom frame (which is the exact same thing as this transform) will be locally accurate, i.e it can drift over time, but must always change smoothly and continuously without discrete jumps.

### `map_to_odom`
The transform from the map frame to the odom frame, which we will call map_to_odom in this case, will be defined using globally accurate sensor data. Our goal here is to use this data to make the transform from map to baseframe (which is equal to map_to_odom * odom_to_baselink) globally accurate, i.e it will not drift over time, but it may change non-continuously with discrete jumps. We want to do this by only changing the map_to_odom frame, which means we have to figure out what the odom_to_base_link transform is (by asking the TF tree) and then "subtract" that from our global sensor transform in order to determine the correct map_to_odom transform.

TODO: figure out how to insert some latex so I can do some simple equations explaining how the tfs are calculated

TODO: how to use these frames for different auton tasks




