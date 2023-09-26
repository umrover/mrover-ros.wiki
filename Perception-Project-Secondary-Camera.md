**Context**: At URC we have to detect ArUco *tags* that are placed upon posts:

> The 3 posts will have GNSS coordinates that are within the vicinity of the posts,
increasing in range from approximately 5-20 m.

**Problem**: The ZED stereo camera can only detect tags around 8 meters away. As such we have to run a spiral search to find the tag.

**Solution**: Longer distance tag detection via a secondary camera (compared to just the ZED):

* Process at higher resolution and lower frame rate
* Use optical magnification via a higher focal length lens
* Detect direction of tag much earlier
* Does not have to be stereo
* Navigation will run a control loop to center the tag on the screen, and then drive forward
* Navigation will obey 3D readings from ZED when close enough
