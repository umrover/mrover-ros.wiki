# Software Rover Operating Manual BRIEF

Below are the primary steps you need to take before turning on the rover.

---

## Part 1 (same for both auton missions and non-auton missions)

* On the base station, plug in all the connections (ethernet to POE and radio, XBox, joystick, charger).
* Set up the radio on the base station end. On the basestation end, make sure that the POE is turned on, the power (aka data out) slot is connected to the radio (which should be connected to an antenna), and make sure that the data in slot is connected to the laptop. The radios can be configured either as a station or an access point, and by convention we place the station on the rover and the access point at the base station (these should be labeled on it). The 900 MHz radios we used are labeled 10.1.0.5 and 10.1.0.6 and these should be connected to the much larger antenna (big chungus) and be used for the long range missions. The 2.4 GHz radios we used are labeled 10.2.0.2 and 10.2.0.3 (TODO - or was it 10.2.0.1?) and these should be connected to the smaller but still medium-sized antenna (small chungus, which should be right behind big chungus) and be used for the smaller range missions.
* Plug in all connections for the rover then turn it on using the E-Stop. Make sure that all EBox connectors are connected properlyand that there are no loose wires inside the EBox or outside the EBox.
* Wait for the radios to be connected. There are 6 lights on each radio. The colors of each light itself don't mean much (it's just for you to more easily tell which light is which). Here are what the lights do from left to right: Light 1 tells you if it is powered, Light 2 tells you if it is connected to a device via ethernet, and Lights 3-6 tell you if it a connection has been made (with the amount of lights representing strength). Lights 5 and 6 are hard to see. Once you see any of the lights 3-6 turn on, then that means that you have connection.
* Turn on the base station, password is “mrover”
* Open a terminal on the base station and then ping 10.0.0.2 by typing `ping 10.0.0.2` and wait a couple of minutes (approx 1-2 minutes) until you get a connection.
* You can now ssh into the Jetson by doing `ssh 10.0.0.2`. Password is “mrover”.
* In the terminal ssh'd to the jetson, open tmux by typing `tmux`. 
* In this first jetson terminal, type in roscore.
* Open a new second terminal ssh'd to the jetson (technically called a new tmux session) using tmux by running ctrl+B and then afterwards, click the button C. To alternate between tmux sessions, press ctrl+B and then click the button representing the number of the session you want to swap to. To close a tmux pane, run ctrl+B and then click the button X and then type y to confirm. 

---

## Part 2 (Version A) for non-auton missions

* On this second terminal, run `roslaunch mrover jetson_teleop.launch`. But then ctrl+c that (we just wanted the parameters). And then run `rosrun mrover imu_driver.py`.
* Then also create a third terminal ssh’d to the jetson and run `roslaunch mrover jetson_teleop.launch`.
---

## Part 2 (Version B) for auton missions

* On this second terminal, run `roslaunch mrover jetson_auton.launch`. But then ctrl+c that (we just wanted the parameters). And then run `rosrun mrover imu_driver.py`.
* Then also create a third terminal ssh’d to the jetson and run `roslaunch mrover jetson_auton.launch`.
---

## Part 3 (same for both auton missions and non-auton missions)
 
* On a new terminal, ssh into the Pi by running `ssh root@10.0.0.3` (password is “mrover”). Then, run `roslaunch mrover pi.launch`
* On a new terminal (stay on the base station), run `roslaunch mrover basestation.launch`
* Open firefox and open “localhost:8080” and then click on any of the GUIs.
* You should now be able to control the rover using the joystick. You can use the xbox controller if you enable open-loop on the arm.
* You would likely want to calibrate the IMU depending on the mission you are in. In most GUIs (all except for equipment servicing), there is a IMU calibration status indicator. Refer to the [IMU calibration guide](https://github.com/umrover/mrover-ros/wiki/How-to-Calibrate-the-IMU) for more information on how to interpret this information.
* If you want to operate the arm, don't forget to enable open-loop.
* Feel free to rename cameras and/or add/drop waypoints if needed/applicable.
* When you’re done, kill the program on the jetson terminal by running ctrl+c. Then safely turn off the Jetson by running “sudo poweroff”.
* Open the EBox and wait up to a minute for the Jetson to turn off (the green LED should stop lighting up). Then you can power off the rover using the E-Stop.


