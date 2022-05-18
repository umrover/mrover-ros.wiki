## ARUCO 

We use a modified version of the [aruco_detect](http://wiki.ros.org/aruco_detect) package to detect AR tags. [OpenCV](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) is used to run detection on the camera stream. This gives us information about where the tag is in pixel space, which we then fuse with pointcloud data to get an accurate transform relative to the rover.

## Visual Odometery

## Obstacle Detection 

## Starter project: use OpenCV to detect the target