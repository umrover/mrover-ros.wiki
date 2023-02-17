## ArUco Markers

### Overview

ArUco markers (which are a type of fiducial markers) are special patterns than encode numbers. Often time the course will have these placed around so we can orient our rover and execute a certain task.

![image](https://user-images.githubusercontent.com/20666629/172561442-05b84fd3-aab9-4d5b-88d1-87579985dcff.png)

### High Level Detection Method

We use a modified version of the [aruco_detect](http://wiki.ros.org/aruco_detect) package to detect AR tags. [OpenCV](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) is used to run detection on the camera stream. This gives us information about where the tag is in pixel space, specifically its four corners. We can then fuse this with point cloud data, which gives us the xyz position for any given pixel relative to the camera. Specifically, we query the pointcloud at the center of the marker and thus find its transform relative to the rover.

![image](https://user-images.githubusercontent.com/20666629/168959240-7a4b6670-731c-42c0-8a82-066cf0825432.png)

We then publish the tags to the [tf](http://wiki.ros.org/tf) tree.

### Details

Update Loop:
1) Detect the vertices in pixel space of ArUco fiducials currently on screen.
2) Remove any fiducials that we no longer see from the "immediate" buffer. The immediate buffer is what is currently visible to the rover on the camera feed.
3) Add any new fiducials detected or update existing ones. We calculate the center here by finding the average of the four vertices.
4) Iterate each immediate fiducials and check if we have fused data from the point cloud readings. This will be the fiducials position in space relative to the rover. If we do, add to the ROS transform tree. Importantly it is now under the rover frame, we can then use ROS to calculate what it is in the global (AKA `odom`) frame. Add this global positioning to a filter that smooths out values the more readings we get. 
5) Convert any immediate fiducials to a temporary intermediate buffer - these will not continue to the following steps until they have been seen for a specified length of time, but do collect XYZ filter values for accurate positioning once pushed.
6) Iterate over the intermediate fiducials, and if they have been seen long enough, publish the most recent smoothed position from the filter to the transform tree under new transforms that are relative to the global frame instead of the rover frame.
6) If debugging, draw on the detected ArUco fiducials and publish them to an image stream.

## Glossary

- **AruCo**: Special pattern of black and white blocks that encode a number. Often times called markers/tags/targets
- **Stereo Camera**: A camera that uses [stereo rectification](https://en.wikipedia.org/wiki/Image_rectification) to produce point clouds
- [**Zed 2i**](https://www.stereolabs.com/zed-2i/): The stereo camera that we use
- [**OpenCV**](https://opencv.org/): A computer vision library
- **Point Cloud**: A collection of 3D points that roughly describe a scene
- **Odometry**: The "pose" of an object, in other words description of where it is in the world (usually position and rotation)
- **Pixel Space (or Camera Space)**: x and y coordinates of where a pixel is in an image

## Stereo Odometry

We currently use rtabmap for stereo visual odometry. It subscribes to the left and right images along with their respective camera infos. This mean it does depth estimation itself instead of the ZED.

Links:
- https://github.com/introlab/rtabmap
- http://wiki.ros.org/rtabmap_ros