# ROS 2 integration

## :clipboard: Overview

This document describes the design and status of the integration between Gazebo and ROS 2.

* The currently targeted versions are Gazebo 9 and ROS Bouncy.
* The code will live in the `ros2` branch of this repository.

## :chart_with_upwards_trend: Status

| Package            |                                  | Status |
| ------------------ | -------------------------------- | ------ |
| gazebo_dev         |                                  | :heavy_check_mark: |
| gazebo_msgs        |                                  | :heavy_check_mark: |
| gazebo_plugins     |                                  |  |
|                    | gazebo_ros_block_laser           |  |
|                    | gazebo_ros_bumper                |  |
|                    | gazebo_ros_camera                |  |
|                    | gazebo_ros_camera_utils          |  |
|                    | gazebo_ros_depth_camera          |  |
|                    | gazebo_ros_diff_drive            |  |
|                    | gazebo_ros_elevator              |  |
|                    | gazebo_ros_f3d                   |  |
|                    | gazebo_ros_force                 |  |
|                    | gazebo_ros_ft_sensor             |  |
|                    | gazebo_ros_gpu_laser             |  |
|                    | gazebo_ros_hand_of_god           |  |
|                    | gazebo_ros_harness               |  |
|                    | gazebo_ros_imu                   |  |
|                    | gazebo_ros_imu_sensor            |  |
|                    | gazebo_ros_joint_pose_trajectory |  |
|                    | gazebo_ros_joint_state_publisher |  |
|                    | gazebo_ros_joint_trajectory      |  |
|                    | gazebo_ros_laser                 |  |
|                    | gazebo_ros_multicamera           |  |
|                    | gazebo_ros_openni_kinect         |  |
|                    | gazebo_ros_p3d                   |  |
|                    | gazebo_ros_planar_move           |  |
|                    | gazebo_ros_projector             |  |
|                    | gazebo_ros_prosilica             |  |
|                    | gazebo_ros_range                 |  |
|                    | gazebo_ros_skid_steer_drive      |  |
|                    | gazebo_ros_template              |  |
|                    | gazebo_ros_tricycle_drive        |  |
|                    | gazebo_ros_triggered_camera      |  |
|                    | gazebo_ros_triggered_multicamera |  |
|                    | gazebo_ros_utils                 |  |
|                    | gazebo_ros_vacuum_gripper        |  |
|                    | gazebo_ros_video                 |  |
|                    | MultiCameraPlugin                |  |
|                    | PubQueue                         |  |
|                    | vision_reconfigure               |  |
| gazebo_ros         |                                  |  |
|                    | gazebo_ros_api_plugin            | [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) |
|                    | gazebo_ros_paths_plugin          |  |
|                    | gazebo_interface.py              |  |
|                    | elevator_world.launch            |  |
|                    | empty_world.launch               |  |
|                    | mud_world.launch                 |  |
|                    | range_world.launch               |  |
|                    | rubble_world.launch              |  |
|                    | shapes_world.launch              |  |
|                    | willowgarage_world.launch        |  |
|                    | debug                            |  |
|                    | gazebo                           |  |
|                    | gdbrun                           |  |
|                    | gzclient                         |  |
|                    | gzserver                         |  |
|                    | libcommon.sh                     |  |
|                    | perf                             |  |
|                    | spawn_model                      |  |
| gazebo_ros_control |                                  |  |
|                    | default_robot_hw_sim             |  |
|                    | gazebo_ros_control_plugin        |  |
|                    | robot_hw_sim                     |  |
| gazebo_ros_pkgs    |                                  |  |

## :open_file_folder: gazebo_dev

**Description**: Provides a cmake config for the default version of Gazebo for the ROS distribution.

**Status**: :heavy_check_mark: Done

### Migration notes

N/A

## :open_file_folder: gazebo_msgs

**Description**: Message and service data structures for interacting with Gazebo from ROS.

**Status**: :heavy_check_mark: Done

### Migration notes

N/A

## :open_file_folder: gazebo_plugins

**Description**: Robot-independent Gazebo plugins for sensors, motors and dynamic reconfigurable components.

**Status**: :hourglass_flowing_sand: Pending

### Migration notes

TODO

## :open_file_folder: gazebo_ros

**Description**: Provides ROS plugins that offer message and service publishers for interfacing with Gazebo through ROS.

**Status**: :hourglass_flowing_sand: Pending

### Migration notes

TODO

## :open_file_folder: gazebo_ros_control

**Description**: Provides an interface between Gazebo and ROS control.

**Status**: :hourglass_flowing_sand: Pending

### Migration notes

TODO

## :open_file_folder: gazebo_ros_pkgs

**Description**: Metapackage which provides interfaces for using ROS with Gazebo.

**Status**: :hourglass_flowing_sand: Pending

### Migration notes

TODO