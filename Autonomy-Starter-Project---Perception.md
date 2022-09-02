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
