## State machine diagram 


## State descriptions 

### Base State:

The Base State is a custom parent class created to more cleanly handle termination of states. When developing states be sure to inherit from Base State and override evaluate() instead of execute(). Execute() has been defined within BaseState to call evaluate() and has logic to stop state machine execution if the software is terminated early.


### Drive State:


### AR Tag State:


### Search State (In development):

## get_drive_command function

The get_drive_command function is used by many states and its job is to determine the Twist command to send the rover to a desired point.

Its signature is as follows: `def get_drive_command(target_pos: np.ndarray, rover_pose: SE3,
                      completion_thresh: float, turn_in_place_thresh: float) -> Tuple[Twist, bool]:`

Inputs: 

* The target position (a 3D position vector)
* The Rovers pose as an SE3 object
* A completion threshold (in meters)
* A turn-in place threshold (representing the minimum dot-product between the rover's direction and the vector towards the target position)

Output:

* A Twist message containing the desired command velocities for the left and right sides of the drivetrain
* A boolean that is true if the drive is complete and false if it is not complete


Summary of drive algorithm:

The current drive algorithm is quite simple. At a high level, we start by turning to face the target point and then drive straight towards it. This is implemented via calculating first whether we are within the tolerance of facing towards the target (and if we are we add an x component to the output vector) and then calculating a corrective turning factor based on our angular offset from our current direction vector and the vector facing towards the target. This will result in us either driving towards the target while trying to correct for any angular errors if we are within the dot product tolerance or just simply turning in place until we are within the dotproduct tolerance.


## Starter project: add a new state 