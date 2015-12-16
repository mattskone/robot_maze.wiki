### Status as of commit [e3f1727](https://github.com/mattskone/robot_maze/commit/e3f1727038f6d7517c6f64536827163e2f4c4d30)
When placed in any position and orientation in a straight corridor, the robot will navigate the corridor until it detects the end, defined as:
 - The corridor is blocked by an obstacle (dead end), or
 - The corridor opens into a void space in the left, right, or straight ahead directions.
The practical minimum width of the corridor is about 50 cm.

#### Notes on getting here
 - Out of the box, the GoPiGo is unlikely to drive in a straight line ([demo here](https://www.youtube.com/watch?v=4XvIpAYGqWs)).

#### Outstanding issues

#### Next steps