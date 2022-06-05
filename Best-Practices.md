Representing Poses: 
* Always represent pose with the `SE3` type from our library for internal states
* Function signatures that require a pose should always have an SE3, this creates a unified interface for our libaries. Functions can internally unpack SE3 into the necessary forms for work