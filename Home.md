* [Release versions according to distro](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/Version-per-distro)
* [Tutorials](http://gazebosim.org/tutorials?cat=connect_ros)
* [ROS 2 Contribution guide](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-contribution-guide)
* [ROS 2 CI](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-CI)


ROS 1 | ROS 2 | Migration guide | ROS 2 Demo
-- | -- | -- | --
. | `gazebo_ros_ackermann_drive` | | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ackermann_drive_demo.world)
`gazebo_ros_bumper` | `gazebo_ros_bumper` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Bumper) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_bumper_demo.world)
`gazebo_ros_camera` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) | worlds: [camera](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_camera_demo.world), [barrel distortion](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_camera_distortion_barrel_demo.world), [pincushion distortion](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_camera_distortion_pincushion_demo.world)
`gazebo_ros_triggered_camera` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) | [triggered](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_camera_triggered_demo.world)
`gazebo_ros_multicamera` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_multi_camera_demo.world)
`gazebo_ros_triggered_multicamera` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) |
`gazebo_ros_depth_camera` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_depth_camera_demo.world)
`gazebo_ros_openni_kinect` | `gazebo_ros_camera` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera) |
`gazebo_ros_prosilica` | deprecated | |
`gazebo_ros_diff_drive` | `gazebo_ros_diff_drive` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Diff-drive) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_diff_drive_demo.world)
`gazebo_ros_skid_steer_drive` | `gazebo_ros_diff_drive` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Skid-Steer-drive) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_skid_steer_drive_demo.world)
`gazebo_ros_tricycle_drive` | `gazebo_ros_tricycle_drive` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Tricycle-drive) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_tricycle_drive_demo.world)
`gazebo_ros_elevator` | `gazebo_ros_elevator` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Elevator) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_elevator_demo.world)
`gazebo_ros_f3d` | `gazebo_ros_ft_sensor` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-F3D) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ft_sensor_demo.world)
`gazebo_ros_ft_sensor` | `gazebo_ros_ft_sensor` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-FT-sensor) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ft_sensor_demo.world)
`gazebo_ros_force` | `gazebo_ros_force` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Force) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_force_demo.world)
. | `gazebo_ros_gps_sensor` | | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_gps_sensor_demo.world)
`gazebo_ros_hand_of_god` | `gazebo_ros_hand_of_god` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Hand-of-God) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_hand_of_god_demo.world)
`gazebo_ros_harness` | `gazebo_ros_harness` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Harness) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_harness_demo.world)
`gazebo_ros_imu` | `gazebo_ros_imu_sensor` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-IMU-Sensors) |
`gazebo_ros_imu_sensor` | `gazebo_ros_imu_sensor` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-IMU-Sensors) |
`gazebo_ros_joint_pose_trajectory` | `gazebo_ros_joint_pose_trajectory` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Joint-Pose-Trajectory) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_joint_pose_trajectory_demo.world)
`gazebo_ros_joint_state_publisher` | `gazebo_ros_joint_state_publisher` |  | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_joint_state_publisher_demo.world)
`gazebo_ros_p3d` | `gazebo_ros_p3d` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-P3D) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_p3d_demo.world)
`gazebo_ros_planar_move` | `gazebo_ros_planar_move` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Planar-Move) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_planar_move_demo.world)
`gazebo_ros_projector` | `gazebo_ros_projector` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Projector) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_projector_demo.world)
`gazebo_ros_template` | `gazebo_ros_template` | | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_template_demo.world)
`gazebo_ros_vacuum_gripper` | `gazebo_ros_vacuum_gripper` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Vacuum-Gripper) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_vacuum_gripper_demo.world)
`gazebo_ros_video` | `gazebo_ros_video` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Video) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_video_demo.world)
`gazebo_ros_laser` | `gazebo_ros_ray` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Ray-sensors) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ray_sensor_demo.world)
`gazebo_ros_gpu_laser` | `gazebo_ros_ray` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Ray-sensors) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ray_sensor_demo.world)
`gazebo_ros_block_laser` | `gazebo_ros_ray` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Ray-sensors) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ray_sensor_demo.world)
`gazebo_ros_range` | `gazebo_ros_ray` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Ray-sensors) | [world](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/dashing/gazebo_plugins/worlds/gazebo_ros_ray_sensor_demo.world)
`gazebo_ros_paths` | `gazebo_ros_paths.py` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Gazebo-ROS-Paths) |
`gazebo_ros_api_plugin` | `gazebo_ros_init` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-ROS-Clocks-and-sim-time) |
`gazebo_ros_api_plugin` | `gazebo_ros_factory` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Spawn-and-delete) |
`gazebo_ros_api_plugin` | `gazebo_ros_state` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Entity-states) |
`gazebo_ros_api_plugin` | `gazebo_ros_force_system` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Body-Wrench-and-Joint-Effort) |
`gazebo_ros_api_plugin` | `gazebo_ros_properties` |  |
`gazebo_ros_utils` | deprecated | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-gazebo_ros_utils) |
run / launch | `gazebo.launch.py` | [migration](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Launch-Scripts) |

