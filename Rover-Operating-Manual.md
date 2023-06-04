Software Rover Operating Manual BRIEF (last updated 5/24)
See below for the Software Rover Operating Manual with IMAGES (removed since outdated)

1. Plug in all connections for the rover then turn it on.
2. On the base station, plug in all the connections (ethernet, xbox, joystick, charger)
3. Turn on the base station, password is “mrover”
4. Open a terminal on the base station and then ping 10.0.0.2 by typing “ping 10.0.0.2” and wait a couple of minutes (approx 1-2 minutes) until you get a connection.
5.  You can now ssh into the Jetson by doing “ssh 10.0.0.2”. Password is “mrover”.
6. In the terminal ssh’d to the jetson, run “roscd mrover” and then “git checkout master” and then “catkin build” and then “roscore”.
7. On a new terminal ssh’d to the jetson, run “roslaunch mrover jetson_teleop.launch”. But then ctrl+c that (we just wanted the parameters). And then run “rosrun mrover imu_driver.py”.
8. Then also create a new terminal ssh’d to the jetson and run “roslaunch mrover jetson_teleop.launch”.
9. On a new terminal, ssh into the Pi by running “ssh root@10.0.0.3” (password is “mrover”). Then, run “roscd mrover” and then run “git checkout master” and then “catkin build” and then “roslaunch mrover pi.launch”
10. On a new terminal (stay on the base station), run “roscd mrover” and then “source scripts/networking_setup_basestation” then run “git checkout master” and then “catkin  build” and then “roslaunch mrover basestation.launch”
11. Open firefox and open “localhost:8080” and then click on any of the GUIs.
12. You should now be able to control the rover using the joystick. You can use the xbox controller if you enable open-loop on the arm.
13. When you’re done, kill the program on the jetson terminal by running ctrl+c. Then safely turn off the Jetson by running “sudo poweroff”.
14. Now turn off everything.


