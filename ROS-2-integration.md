# ROS 2 integration

## :clipboard: Overview

This document contains the current design of the integration between Gazebo and ROS 2.

* The currently targeted versions are Gazebo 9 and ROS Bouncy.
* The code will live in the `ros2` branch of this repository.
* This is currently under active development and this document is being updated over time. Comments are welcome on [issue #512](https://github.com/ros-simulation/gazebo_ros_pkgs/issues/512).

### Highlights

* `gazebo_ros_api_plugin` will be broken into smaller, optional plugins.
* Gazebo-ROS plugins can be loaded at runtime even if Gazebo wasn't launched with a specific `SystemPlugin`.
* Common SDF parameters across plugins to set things like namespace and remapping rules.
* More to come!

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

* :heavy_check_mark:  [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) Plugins in `gazebo_plugins` typically had one or more ```NodeHandle``` instances to interact with ROS. In ROS2, plugins will use ```gazebo_ros::Node``` instead (see [gazebo_ros](#migration-notes-3)). This will allow each plugin to exist as its own Node in the ROS graph, with its own parameters, namespace, loggers, etc.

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

* :heavy_check_mark:  [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) There is a new class in ROS2, ```gazebo_ros::Node``` which is a child of ```rclcpp::Node```. Plugins will use this instead of directly using ```rclcpp::Node```. 

* :heavy_check_mark: [PR #771](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/771) ```gazebo_ros::Node``` has a static ```rclcpp::Executor``` shared among all instances to handle spinning. This executor will be started when the first ```gazebo_ros::Node``` is created and destroyed when the last ```gazebo_ros::Node``` is destroyed.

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

* :heavy_check_mark: [PR #776](https://github.com/ros-simulation/gazebo_ros_pkgs/pull/776) In the ROS1 version of `gazebo_ros`, the `gazebo_ros_api` plugin handled ROS initialization and setting up threads to "spin" (process network traffic and call callbacks), requiring users to run the api plugin before loading any gazebo plugins which use ROS. In ROS2, there will be a new plugin ```gazebo_ros_init``` which will simply initialize ROS with the system arguments passed to gazebo. If this plugin is not loaded, ROS will be initialized with no arguments when the first ```gazebo_ros::Node``` is constructed.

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

* :hourglass_flowing_sand: It is possible that having one ROS Node per plugin will add too much overhead. To overcome that, the architecture could be updated in a way that allows different plugins sharing the same node, for example, if they're in the same robot. This is not a priority at the moment, but the API can be updated to make this transition easier in the future.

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