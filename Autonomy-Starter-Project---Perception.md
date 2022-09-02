### Detecting ArUco tags

Direct your attention to the `Perception::findTagsInImage` function. Our first task will be to extract the ArUco tags from the `image` parameter and place them into the `tags` output vector.

You will want to use the [`cv::aruco::detectMarkers`](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) function for this. Read the hint to understand what parameters you need to pass.

### Selecting the Center-most Tag

Next you will want to select the tag from this vector that is closest to the center of the camera. In other words the distance to (0,0) is smallest. Go ahead and fill in the `Perception::selectTag` function.

### Publishing the Tag

Now that we have our desired tag, it is time to publish it to the proper topic. Implement `Perception::publishTag`.

### Creating a Custom Tag Message

One can think of an entire ROS project as a collection of nodes that talk to each other via named [topics](http://wiki.ros.org/Topics). Without any extra info, the data flowing between the nodes are just bytes. [Messages](http://wiki.ros.org/msg) identify how this data is structured (go ahead and read the linked Wiki page). We want to make a message that tells Navigation where the tag is in camera space. Here is one possible solution:

```
int32 tag_id
float32 x
float32 y
```

Make this a new file called `StarterProjectTag.msg` under the `msg` folder in the top-level `mrover` directory. You know you are in the right place if you see the `Course` and `Waypoint` messages already.

You may be asking now, how do I use this in C++? I just made some text file? The answer is that you have to now add your file to the `CMakeList.txt` file present in the top-level directory. CMake will *automatically* generate the C++ code for this message!

```cmake
add_message_files(
        FILES
        Course.msg
        Waypoint.msg
        StarterProjectTag.msg    <------ add your new message here
)
```

### Extra Work

If you are done early, try to subscribe to the point cloud topic and generate a 3D location for the tag.
