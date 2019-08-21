# Overview

This pages describes the changes in `gazebo_ros_paths` plugin in `gazebo_ros` for ROS 2. 

## Summary
* The functionality is offered by `gazebo_ros_paths.py` in `gazebo_ros`.
* It is no longer a plugin but a python script which is used by `gzserver.launch.py` and `gzclient.launch.py` while launch `gzserver` and `gzclient` respectively. 
* The plugin no longer sources gazebo's `setup.sh`.