### Status as of commit [e3f1727](https://github.com/mattskone/robot_maze/commit/e3f1727038f6d7517c6f64536827163e2f4c4d30)
When placed in any position and orientation in a straight corridor, the robot will navigate the corridor until it detects the end, defined as:
 - The corridor is blocked by an obstacle (dead end), or
 - The corridor opens into a void space in the left, right, or straight ahead directions.

#### Notes on getting here
 - (Construction) The rear-left "roof" support post interferes with the micro-USB power plug, so I just left it off.
 - (Construction) The location of the sensor mount at the extreme front of the robot caused a problem with distance measurement because a turn or rotate motion could result in an inaccurate measurement.  For example, if the robot sensed an obstacle 20cm at 90 degrees to the right, then rotated 30 degrees to the left, the sensor would read a greater distance because the front of the robot had swung away from the obstacle, even though the body of the robot hadn't displaced any further from the obstacle.  I corrected this by remounting the sensor on the "roof" panel, directly over the axis of the drive wheels.
 - (Operation) On battery power, a `speed` setting of 60 was sufficient to perform the commanded movements.  However, on cable power, no `speed` setting below 120 would actually make the wheels turn.
 - (Operation) Out of the box, the GoPiGo is unlikely to drive in a straight line ([demo here](https://www.youtube.com/watch?v=4XvIpAYGqWs)).  This can be corrected using the `trim_write` function on the `gopigo` module.
 - (Operation) Early experiments indicated that the ultrasonic sensor readings included some amount of error.  A linear regression on the results of controlled experiments revealed that the error was predictable according to an approximately linear function.
 - (Algorithms) The speed of the sensor mount servo and the (in)accuracy of the sensor have been the principle limitations on development so far.  Even at the slowest possible speed, the robot needs to be highly efficient with its distance measurements if it is to collect enough data to make a movement decision before it's too late to take corrective action (turn, stop, etc).  To be efficient, the robot needs to know precisely in which direction to sense.  Initially, I coded the robot to sense a 30-degree "swath" in various directions, but this took too long.  I needed the robot to know exactly which direction to sense, which meant measuring, and keeping track of, the direction straight down the corridor, which also would indicate the direction to the walls (perpendicular to the corridor direction).  I implemented a histogram filter to keep track of the corridor direction, adjusting the histogram with the robot's turn and rotation movements.
 - (Algorithms) To navigate the corridor, I implemented a Proportional-Differential (PD) controller algorithm in which the reference trajectory is the centerline of the corridor.  The PD algorithm uses measurements of the distance to one of the corridor walls to determine cross-track error, then computes and issues a corrective steering command.

#### Outstanding issues
Open issues are documented in the [Issues list](https://github.com/mattskone/robot_maze/issues).

#### Next steps
 - Let the robot respond to a true dead end by reversing course.  (Is this part of the CorridorState, or a new DeadEndState?)
 - Let the robot respond to openings to void spaces on the right or left by choosing to turn and enter the space, which implies something like a TurnOptionState.
 - Implement localization and path planning.  I should be able to provide the robot a "map" of the corridor (in some fashion), and the robot should be able to locate its position within the corridor, then plan and follow a route to the exit/goal state.
 - Increase the complexity of the maze beyond a single, straight corridor with one exit.
 - Let the robot conduct Simultaneous Localization And Mapping (SLAM).