**Context**: At URC we have to detect ArUco *tags* that are placed upon posts:

> The 3 posts will have GNSS coordinates that are within the vicinity of the posts,
increasing in range from approximately 5-20 m.

**Problem**: The ZED stereo camera can only detect tags around 8 meters away. As such we have to run a spiral search to find the tag. This takes precious time since the autonomy period is only 30 minutes long.

**Solution**: Longer distance tag detection via a secondary camera (compared to just the ZED):

* Process at higher resolution and lower frame rate
* Use optical magnification via a higher focal length lens
* Detect direction of tag much earlier
* Does not have to be stereo
* Navigation will run a control loop to center the tag on the screen, and then drive forward
* Navigation will obey 3D readings from ZED when close enough

**Interface** (subject to change)

Node: `LongRangeTagDetector`

Subscribes: [sensor_msgs/Image](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Image.html)

Publishes: `LongRangeTag.msg`
```
uint8 tag_id
float32 tag_x
float32 tag_y
```

Note: This will most likely have to run as a [nodelet](http://wiki.ros.org/nodelet) since passing Image messages is costly otherwise.

**Rough Steps**

1. Create a new C++ ROS node (a lead will take care of this)
2. Use [`cv::VideoCapture`](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) to start reading frames from a USB camera into a `cv::Mat`
3. Use the [OpenCV ArUco module](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) to detect tags in the RGB image
4. Define a 