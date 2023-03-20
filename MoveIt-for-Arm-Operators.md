# MoveIt for Arm Operators
This page is mean for people who do not need to know anything about MoveIt software-wise, but would like to operate the arm using IK and Motion Planning with MoveIt. To get started, launch the arm_control.launch file using ```roslaunch mrover arm_control.launch```.

## RViz Motion Planning Interface
The main way we interact with MoveIt to create motion plans to certain positions with the Arm is through MoveIt's interface in RViz. Once the launch file is opened, you will be met with a screen like this:

![image](https://user-images.githubusercontent.com/71604997/226405349-df05b8fb-8877-4c6b-9873-3d0566d89b43.png)

### Moving the end effector
The large red, green, and blue floating ball on the end of the orange arm is for moving the end effector to a specific point in space. Each of the arrows will move the end effector in cartesian planes and each of the circles will rotate it about it's xyz axes. The lighter blue ball in the middle will move the end effector to any positions you move your mouse to in it's current orientation. For example, if the EE is facing outwards away from the rover and parallel to the ground (like in the above screenshot) the blue ball will only move to positions where the end effector is also parallel to ground and pointing away from the front of the rover.

The colorful arm on the screen represents the current real position of the arm on the rover. 

### Creating a Motion Plan
To make and preview a motion plan, move the end effector where you want it to end up, and hit the "Plan" button in the Motion Planning control panel in the bottom left of the screen. A transparent version of the arm executing the motion plan will appear in the main view to show a preview of the plan.

Plan Button             |  Motion Plan Preview
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/71604997/226407440-845d03d6-d21d-4107-af4e-e7995eead7f0.png)  |  ![image](https://user-images.githubusercontent.com/71604997/226408093-30e4ad28-a9ac-4604-a716-3effb7f0f363.png)

Once you have made sure the motion plan is good and does not collide or narrow avoid any part of the rover, you can hit the execute button to send the commands to the actual rover.

**DO NOT UNDER ANY CIRCUMSTANCES HIT PLAN & EXECUTE!!!!!!!!**

It is very important to preview any motion plan before executing it and if you click this button it will immediately send the commands to the real arm. This can cause colliding motion plans to be executed, and if you click this button you should immediatly click the stop button or hit the "S" key on the keyboard to abort the execution.

### Moving to Preset Poses
There are many different preset positions set up for the arm that set the end effector at a desireable postion. These positions can be selected using the "Goal State" dropdown.

![image](https://user-images.githubusercontent.com/71604997/226409837-93df166a-3b4d-49a4-b796-77998b9e31dc.png)

### Storing Positions on the Fly
MoveIt also allows you to create preset poses on the fly while Rviz is running. Scroll over to the "Stored States" tab of the MotionPlanning window (You may have to click the arrows to scroll over to this tab). To store a position, move the end effector goal to the position you want to store, and click the "Save Goal" button. You will get a warning that Rviz is not connected to a database, this just means that between runs of the launch file the states will not be saved. To set your goal to a saved state, highlight the state you want to plan to and hit the "Set Goal" button.

Selecting Stored State             |  Goal Set to Stored State
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/71604997/226412460-917f8b65-851f-400b-8de8-0ce8796c221e.png)  |  ![image](https://user-images.githubusercontent.com/71604997/226412651-5f174254-d3a0-4216-8bb6-16a2f08c0bd9.png)




 