# Overview

On ROS 1, `gazebo_ros_api_plugin` was a large plugin which offered a lot of functionality in a bundle, giving users little flexibility to opt-in/out of features. On ROS 2, this plugin is being split into smaller, more focused plugins.

The progress of this task is being tracked on [issue #779](https://github.com/ros-simulation/gazebo_ros_pkgs/issues/779). As features are ported to ROS 2, this migration page will be updated.

## gazebo_ros_init

This is a system plugin which:

* Forwards command line arguments to `rclcpp::init`
* Publishes sim time on `/clock`

See more details on [ROS 2 Migration: ROS clocks and sim time](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-ROS-Clocks-and-sim-time).

## gazebo_ros_factory

This is a system plugin which:

* Forwards command line arguments to `rclcpp::init`
* Provides the `spawn_entity` ROS service for spawning SDF/URDF models and lights into simulation.

See more details on [ROS 2 Migration: ROS clocks and sim time](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Spawn-and-delete).




