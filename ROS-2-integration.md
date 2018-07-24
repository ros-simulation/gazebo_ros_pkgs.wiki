# ROS 2 integration

## :clipboard: Overview

This document describes the design and status of the integration between Gazebo and ROS 2.

* The currently targeted versions are Gazebo 9 and ROS Bouncy.
* The code will live in the `ros2` branch of this repository.
* This is currently under active development and this document is being updated over time. Comments are welcome on [issue #512](https://github.com/ros-simulation/gazebo_ros_pkgs/issues/512).

## :chart_with_upwards_trend: Status

| Package            |                                  | Status |
| ------------------ | -------------------------------- | ------ |
| gazebo_dev         |                                  | :heavy_check_mark: [PR #770](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/770) |
| gazebo_msgs        |                                  | :heavy_check_mark: [PR #769](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/769) |
| gazebo_plugins     |                                  |  |
|                    | gazebo_ros_block_laser           |  |
|                    | gazebo_ros_bumper                |  |
|                    | gazebo_ros_camera                | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | gazebo_ros_camera_utils          | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | gazebo_ros_depth_camera          | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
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
|                    | gazebo_ros_openni_kinect         | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | gazebo_ros_p3d                   |  |
|                    | gazebo_ros_planar_move           |  |
|                    | gazebo_ros_projector             |  |
|                    | gazebo_ros_prosilica             | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | gazebo_ros_range                 |  |
|                    | gazebo_ros_skid_steer_drive      |  |
|                    | gazebo_ros_template              |  |
|                    | gazebo_ros_tricycle_drive        |  |
|                    | gazebo_ros_triggered_camera      | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | gazebo_ros_triggered_multicamera |  |
|                    | gazebo_ros_utils                 |  |
|                    | gazebo_ros_vacuum_gripper        |  |
|                    | gazebo_ros_video                 | :no_entry_sign: Blocked by [image_transport](https://github.com/ros2/ros2/issues/531) |
|                    | MultiCameraPlugin                |  |
|                    | PubQueue                         |  |
|                    | vision_reconfigure               |  |
| gazebo_ros         |                                  |  |
|                    | :new: node                       | :heavy_check_mark: [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) |
|                    | :new: executor                   | :heavy_check_mark: [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) |
|                    | gazebo_ros_api_plugin            |  |
|                    | ├── :new: gazebo_ros_init        |:heavy_check_mark: [PR #776](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/776) |
|                    | ├── :new: gazebo_ros_physics     |  |
|                    | ├── :new: gazebo_ros_factory     |  |
|                    | └── :new: ...                    |  |
|                    | gazebo_ros_paths_plugin          |  |
|                    | gazebo_interface.py              |  |
|                    | elevator_world.launch            |  |
|                    | empty_world.launch(.py)          | :heavy_check_mark: [PR #776](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/776) (args missing due to [ros2/launch](https://github.com/ros2/launch/issues/107)) |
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
| gazebo_ros_control |                                  | :no_entry_sign: Blocked by [ros2_control](https://github.com/ros-controls/ros2_control/issues/1) |
|                    | default_robot_hw_sim             |  |
|                    | gazebo_ros_control_plugin        |  |
|                    | robot_hw_sim                     |  |
| gazebo_ros_pkgs    |                                  | :heavy_check_mark: [PR #777](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/777)  |

## :open_file_folder: gazebo_dev

**Description**: Provides a cmake config for the default version of Gazebo for the ROS distribution.

**Status**: :heavy_check_mark: Done [PR #770](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/770)

### Migration notes

N/A

## :open_file_folder: gazebo_msgs

**Description**: Message and service data structures for interacting with Gazebo from ROS.

**Status**: :heavy_check_mark: Done [PR #769](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/769)

### Migration notes

N/A

## :open_file_folder: gazebo_plugins

**Description**: Robot-independent Gazebo plugins for sensors, motors and dynamic reconfigurable components.

**Status**: :hourglass_flowing_sand: Pending

### Migration notes

* :hourglass_flowing_sand: Plugins in `gazebo_plugins` typically had one or more ```NodeHandle``` instances to interact with ROS. In ROS2, plugins will use ```gazebo_ros::Node``` instead (see [gazebo_ros](#migration-notes-3)). This will allow each plugin to exist as its own Node in the ROS graph, with its own parameters, namespace, loggers, etc.

* :hourglass_flowing_sand: In ROS1, plugins were inconsistent in their handling of namespaces, but generally used the ```<robotNamespace>``` tag.  In ROS2, this will be handled in the ```gazebo_ros::Node``` implementation using ```<namespace>``` tag (see [gazebo_ros](#migration-notes-3)).

* :hourglass_flowing_sand: In ROS1, plugins often had SDF fields like ```<odomTopic>``` for setting the topic name of its output. In ROS2, this will be handled in the ```gazebo_ros::Node``` implementation using remapping rules (see [gazebo_ros](#migration-notes-3)).

* :hourglass_flowing_sand: Plugin's usage of `tf_prefix` functionality will be removed, as it was deprecated long ago

* :hourglass_flowing_sand: Sensor plugins will remove ```<updateRate>``` tags, as this functionality is better handled by setting the update rate in the sensor SDF.

* :hourglass_flowing_sand: Sensor plugins will remove noise functionality (such as the ```<gaussianNoise>``` tag), as noise can already by added in the gazebo sensor SDF. ROS Messages which have covariance attributes will be filled with the noise set in Gazebo.

* :hourglass_flowing_sand: Plugins with very similar functionality will be merged into one, with configuration options to get the desired features:
  * `gazebo_ros_depth_camera` and `gazebo_ros_openni_kinect` as `gazebo_ros_depth_camera`, like in PR #757
  * `gazebo_ros_laser`, `gazebo_ros_block_laser`, and `gazebo_ros_gpu_laser` as `gazebo_ros_ray_sensor`
  * `gazebo_ros_imu` will be removed. Users should instead use `gazebo_ros_imu_sensor` which uses gazebo's imu sensor instead of simulating an imu within the plugin.

## :open_file_folder: gazebo_ros

**Description**: Provides ROS plugins that offer message and service publishers for interfacing with Gazebo through ROS.

**Status**: :construction: Under development

### Migration notes

* :heavy_check_mark:  [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) There is a new class In ROS2, ```gazebo_ros::Node``` which is a child of ```rclcpp::Node```. Plugins will use this instead of directly using ```rclcpp::Node```.

* :heavy_check_mark: [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) ```gazebo_ros::Node``` has a static ```rclcpp::Executor``` shared among all instances to handle spinning. This executor will be started when the first ```gazebo_ros::Node``` is created and destroyed when the last ```gazebo_ros::Node``` is destroyed.

* :heavy_check_mark: [PR #776](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/776) In the ROS1 version of `gazebo_ros`, the `gazebo_ros_api` plugin handled ROS initialization and setting up threads to "spin" (process network traffic and call callbacks), requiring users to run the api plugin before loading any gazebo plugins which use ROS. In ROS2, there will be a new plugin ```gazebo_ros_init``` which will simply initialize ROS with the system arguments passed to gazebo. If this plugin is not loaded, ROS will be initialized with no arguments when the first ```gazebo_ros::Node``` is constructed.

* :construction: ```gazebo_ros::Node``` can optionally be constructed with an SDF element which will set the node's namespace, remapping rules, and initial arguments based on the SDF. This will allow plugins to share a standard mechanism for these operations and avoid inconsistencies/duplicate code. The SDF will follow this format:

  ```
   <!-- Optional configurations for a plugin's Node -->
   <ros>
     <!-- Name of node, only use if plugin is one node -->
     <node_name></node_name>
     <!-- Namespace of the node -->
     <namespace></namespace>
     <!-- Command line arguments sent to Node's contructor for remappings -->
     <arguments>
        <argument>my_topic:=new_topic</argument>
        <argument>__name:=super_cool_node</argument>
     </arguments>
     <!-- Initial ROS params set for node -->
     <parameters>
        <parameter name="max_velocity">55</parameter>
        <parameter name="publish_odom">True</parameter>
     </parameters>
   </ros>
  ```
* :hourglass_flowing_sand: The rest of the functionality provided by ```gazebo_ros_api``` on ROS 1 will be broken into smaller plugins on ROS 2, for example:

| Plugin | Topic name | Message / Service |
| ------ | ---------- | ----------------- |
| gazebo_ros_physics | pause_physics          | service |
|                    | unpause_physics        | service |
|                    | set_physics_properties | service |
|                    | get_physics_properties | service |
|                    | clock                  | service |
| gazebo_ros_factory | spawn_sdf_model        | service |
|                    | spawn_urdf_model       | service |
|                    | delete_model           | service |
|                    | delete_light           | service |
|  _etc..._          |                        |         |

* :hourglass_flowing_sand: On ROS 1, launch files made use of a few [bash scripts](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/kinetic-devel/gazebo_ros/scripts) to setup environment variables and load plugins before running Gazebo executables. On ROS 2, launch files are not XML-based anymore, but Python-based. This means we can embed the logic which was previously on these bash scripts into the launch files themselves.

## :open_file_folder: gazebo_ros_control

**Description**: Provides an interface between Gazebo and ROS control.

**Status**: :no_entry_sign: Blocked

### Migration notes

Blocked by `ros2_control`, see its current status [here](https://github.com/ros-controls/ros2_control/issues/1).

## :open_file_folder: gazebo_ros_pkgs

**Description**: Metapackage which provides interfaces for using ROS with Gazebo.

**Status**: :heavy_check_mark: Done [PR #777](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/777)

### Migration notes

Basic migration using `ament_package` since special metapackage logic doesn't exist yet, see its status [here](https://github.com/ros2/ros2/issues/408).