
| Topic        | Type           | Description  |
| ------------- |-------------| -----|
| **Base Motion** |
| /cmd_vel      | geometry_msgs/Twist | Commanded velocity (will be filtered by vehicle_controller |
| /cmd_vel_raw  | geometry_msgs/Twist      | Commanded velocity to robot base (directly applied) |
| /move_base/simple_goal  | geometry_msgs/PoseStamped     | Goal for robot to drive to (mainly used from rviz) |
| /drivepath  | nav_msgs/Path | Path planned for robot to follow |