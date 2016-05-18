
| Topic        | Type           | Description  |
| ------------- |-------------| -----|
| **Base Motion** |
| /cmd_vel      | geometry_msgs/Twist | Commanded velocity (will be filtered by vehicle_controller |
| /cmd_vel_raw  | geometry_msgs/Twist      | Commanded velocity to robot base (directly applied) |
| /move_base/simple_goal  | geometry_msgs/PoseStamped     | Goal for robot to drive to (mainly used from rviz) |
| /move_base/goal  | hector_move_base_msgs/MoveBaseActionGoal     | Goal for robot to drive to (to be changed back to standard Action interface) |
| /drivepath  | nav_msgs/Path | Path planned for robot to follow |
| **Arm Motion** |
| /move_group/goal      | [moveit_msgs/MoveGroupActionGoal](http://docs.ros.org/api/moveit_msgs/html/action/MoveGroup.html) | Action interface for commanding arm motion (standard MoveIt! move_group interface) |
| /tracker_controllers/arm_traj_controller/follow_joint_trajectory/goal      | [control_msgs/FollowJointTrajectoryAction](https://github.com/ros-controls/control_msgs/blob/indigo-devel/control_msgs/action/FollowJointTrajectory.action) | Action interface for commanding arm trajectories |
| /tracker_controllers/arm_traj_controller/command   | [trajectory_msgs/JointTrajectory](http://docs.ros.org/jade/api/trajectory_msgs/html/msg/JointTrajectory.html)      | Topic interface for commanding arm trajectories |
| /tracker_controllers/sensor_head_traj_controller/follow_joint_trajectory/goal      | [control_msgs/FollowJointTrajectoryAction](https://github.com/ros-controls/control_msgs/blob/indigo-devel/control_msgs/action/FollowJointTrajectory.action) | Action interface for commanding sensor head trajectories |
| /tracker_controllers/sensor_head_traj_controller/command   | [trajectory_msgs/JointTrajectory](http://docs.ros.org/jade/api/trajectory_msgs/html/msg/JointTrajectory.html)      | Topic interface for commanding sensor head trajectories |
| **Internal Sensing** |
| /imu_quat      | sensor_msgs/Imu | Estimated orientation quaternion from IMU |
| /odom      | nav_msgs/Odometry | Estimated odometry |
| **External Sensing** |
| /arm_rgbd_cam/rgb/image_raw      | sensor_msgs/Image | Raw RGB image from sensor head camera |
| /arm_rgbd_cam/depth/image_raw      | sensor_msgs/Image | Raw depth image from sensor head camera |
| /arm_thermal_cam/image      | sensor_msgs/Image | Image from thermal camera (Float temp value per pixel) |
| /gripper_cam/image_raw      | sensor_msgs/Image | Image from gripper camera |
| /spin_laser/scan      | sensor_msgs/LaserScan | (Unfiltered) spinning LIDAR scan |
| /stab_laser/scan      | sensor_msgs/LaserScan | (Unfiltered) stabilized LIDAR scan |
| **Processed Sensor Data** |
| /arm_thermal_cam/image_converted | sensor_msgs/Image | Thermal image in 8bit grayscale format|
| /move_group/scan_filtered | sensor_msgs/LaserScan | Scan filtered for shadow, intensity and distance (NOT self filtered) |
| /move_group/scan_self_filtered | sensor_msgs/LaserScan | Scan filtered for shadow, intensity, distance and self seeing |
| /scan_cloud_aggregated | sensor_msgs/PointCloud2 | Aggregated cloud from LIDAR at 1Hz (odom frame)|
| **Worldmodel Aggregated Data** |
| /worldmodel_main/grid_map_low_level | nav_msgs/OccupancyGrid | Grid map generated from Octomap relative to base_link 0.15m to 0.7m slice **(used for 2D map currently)**|
| /worldmodel_main/grid_map_upper_mid_level | nav_msgs/OccupancyGrid | Grid map generated from Octomap relative to base_link 0.7m to 1.5m slice|

