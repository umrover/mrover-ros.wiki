**Context**: [URC rules](https://urc.marssociety.org/home/requirements-guidelines) say that we must detect and drive to ArUco tags that are placed upon posts and that may be far away:

> The 3 posts will have GNSS coordinates that are within the vicinity of the posts,
increasing in range from approximately 5-20 m.

**Problem**: The [ZED stereo camera](https://www.stereolabs.com/zed-2/) can only detect tags around 8 meters away, so to find the tag, we have to run a spiral search until the tag is in the frame of view of the ZED stereo camera. This takes away precious time as the autonomy period is only 30-60 minutes long.

**Solution**: Once the rover goes into the search state (starts the search spiral), it will look for the tag in both the ZED stereo camera and the new secondary camera.

**Interface** (subject to change):

We will receive messages from perception
Receives:

`Tags.msg`
```
Tag[] tags
```

`Tag.msg`
```
uint8 id
float32 bearing
```
**Rough Steps**:
1. Create a data structure/something in context for new messages from the secondary camera. Make sure to keep track of the time we last saw the tag. And since we might not consistently get updates/messages from the secondary camera, create a timeout/expiration of 5-10 seconds for each tag (similar expiration in get_fid_pos).
2. Create a new file for the new state. Add this state to the infrastructure and outline it. 

Description of state: Once the rover goes into the search state (starts the search spiral), look for the tag in both the ZED and new cameras. 
* If the rover sees the tag in the ZED camera (even if the new camera sees it or not), this overrides any information from the new camera so the rover will drive to the tag normally (transition into approach post state).
* If the rover sees the tag only in the new camera, not the ZED camera, the rover will transition into a new state (new approach post state: name of state to be determined). Incorporate this new bearing and use the [DriveController](https://github.com/umrover/mrover-ros/wiki/Navigation#drivecontroller-class-current-architecture-likely-for-urc) to drive towards the tag. We won’t know how far the tag is from the rover since the zoom camera has no depth perception, unlike the ZED camera.
* In this new state, as soon as we see the tag in the ZED camera, we will transition back to the regular approach post state.
<img width="650" alt="Screenshot 2023-10-09 at 7 06 58 PM" src="https://github.com/umrover/mrover-ros/assets/101608185/fe813ad0-d65d-45b6-b6d2-9e71f58abae9">

3. Test in sim
4. Test on the rover
