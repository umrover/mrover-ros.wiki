### Turn on Rover
* Connect battery (yellow)
* Turn on power on rover, turn clockwise (should be between 35-41V)
* Plug in radio to power and basestation (through ethernet). Turn on the radio's power by holding the button for 3 seconds.

* Mwireless wifi and Apple hotspot don’t work
  * `nmcli connection down MWireless`
  * `nmcli connection up <hotspot>`

### Indoors
* Wait a few minutes for jetson to turn on
* `nmcli connection show` (:wq to escape)

Launch jetson
* `cd catkin_ws/src/mrover`
* `source scripts/networking_setup_basestation`
* `ssh 10.0.0.2` (jetson) 
  * Password: mrover
* If we need to pull code, `ping google.com` or `ping 8.8.8.8` to make sure there is a connection then `git pull` to get latest code
* `roslaunch mrover jetson_auton.launch`

Launch basestation
* New tab 
* Make sure you are still in the `catkin_ws/src/mrover` directory 
* `source scripts/networking_setup_basestation`
* `roslaunch mrover basestation.launch`

Firefox
* Open Firefox localhost:8080/
* Autonomy mission
* Plug in joystick to basestation

### Outside
* `rostopic echo /imu/calibration/` (want all 3s for the last three)
* Take black box with grey tape and arrow and pick an axis to rotate it on, rotate 45 degrees and hold for 10 seconds before rotating again. Continue until all are 3s
* Move rover to a spot 
* `rostopic echo tf`

* In debug_course_publisher change x and y
* Bring rover back 

* `rosrun mrover debug_course_publisher` in tab that is on jetson 

If oscillating
* `rosnode kill /nav` to stop
* Go to drive.py variable sign and take away negative 
* `rosrun mrover navigation.py`

### Turn off
* ^C everything, don’t close tabs
* `sudo shutdown -r now` in jetson tab 
* Close tabs 
* Push red button on rover