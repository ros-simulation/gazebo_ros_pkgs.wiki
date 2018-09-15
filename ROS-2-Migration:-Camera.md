# Overview

This pages describes the changes the camera plugins in `gazebo_plugins` for ROS2, including a guide to migrate.

# Table of Contents
1. [Deprecation of gazebo_ros_camera_utils](#gazebo_ros_camera_utils)
1. [Shared Migration Steps](#Shared)
    1. [SDF Parameters](#sdf_parameters)
1. [Additional steps for gazebo_ros_camera](#gazebo_ros_camera)
1. [Additional steps for gazebo_ros_triggered_camera](#gazebo_ros_triggered_camera)
1. [Additional steps for gazebo_ros_multi_camera](#gazebo_ros_multi_camera)
1. [Additional steps for gazebo_ros_triggered_multi_camera](#gazebo_ros_triggered_multi_camera)
1. [Additional steps for gazebo_ros_depth_camera](#gazebo_ros_depth_camera)
1. [Additional steps for gazebo_ros_openni_kinect](#gazebo_ros_openni_kinect)

## gazebo_ros_camera_utils

On ROS 1, this file provided the class `GazeboRosCameraUtils`, which served as a base class for several plugins. On ROS 2, the functionality which used to be provided by this class is now provided directly by `gazebo_ros_camera`, which can be configured via SDF to behave like the plugins which used to depend on camera utils.

Some of the problems with the ROS 1 approach were:

1. Plugins had multiple inheritance, from `GazeboRosCameraUtils` and `CameraPlugin`, and had to copy inherited variables like `parentSensor` between these classes.

1. `GazeboRosCameraUtils`, instead of being a thin base class which only provided functionality which is common among plugins, would also provide features that some inherited classes wouldn't use, like triggering. So we might as well expose this functionality in a single plugin and reduce code duplication.

## Shared

* **Topic names**: they should be given by remapping arguments inside `<ros>`, so `<imageTopicName>` and `<cameraInfoTopicName>` are deprecated.

* **Distortion**: On ROS1, distortion had to either be:
    * duplicated between the camera sensor and the plugin
    * or the `<auto_distortion>` flag had to be set to true so the plugin would use the distortion from the sensor

    On ROS2, all these flags are deprecated, and the distortion from the camera is always used.

* **Update rate**: set the rate on the sensor.

* **TF Frame ID**: The use of tf prefixes has been [deprecated entirely](http://wiki.ros.org/tf2/Migration#Removal_of_support_for_tf_prefix). The TF frame will by default be the name of the link the sensor is attached to, but may be overridden by setting the ```<frame_name>``` tag.

* **Namespaces**: ROS 1 used a combination of 2 tags to set the node's namespace: ```<robotNamespace>```/`<cameraName>`. On ROS 2, the namespace is [given by](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-integration#open_file_folder-gazebo_ros) ```<ros><namespace>my_namespace</namespace></ros>``` and `<camera_name>` is prepended to all the advertized topics, but is not part of the namespace.

### SDF parameters

| ROS 1 | ROS 2 |
| ----- | ----- |
| `imageTopicName` | `<ros><argument>image_raw:=custom_image_raw</argument></ros>` |
| `cameraInfoTopicName` | `<ros><argument>camera_info:=custom_camera_info</argument></ros>` |
| `robotNamespace` | ```<ros><namespace>my_namespace</namespace></ros>``` |
| `cameraName` | `camera_name` |
| `frameName` | `frame_name` |
| `hackBaseline` | `hack_baseline` |
| `autoDistortion` | :x: |
| `distortionK1` | :x: |
| `distortionK2` | :x: |
| `distortionK3` | :x: |
| `distortionT1` | :x: |
| `distortionT2` | :x: |
| `udpateRate` | :x: |

## gazebo_ros_camera

No additional changes.

### Example Migration
# ROS1
```
  <sensor name="my_camera" type="camera">
    <plugin name="my_camera_plugin" filename="libgazebo_ros_camera.so">
    </plugin>
  </sensor>
```

# ROS2
```
  <sensor name="my_camera" type="camera">
    <plugin name="my_camera_plugin" filename="libgazebo_ros_camera.so">
    </plugin>
  </sensor>
```

## gazebo_ros_triggered_camera

TODO

### Example Migration
# ROS1
```
  <sensor name="my_camera" type="camera">
    <plugin name="my_camera_plugin" filename="libgazebo_ros_camera.so">
    </plugin>
  </sensor>
```

# ROS2
```
  <sensor name="my_camera" type="camera">
    <plugin name="my_camera_plugin" filename="libgazebo_ros_camera.so">
    </plugin>
  </sensor>
```

## gazebo_ros_multi_camera

TODO

## gazebo_ros_triggered_multi_camera

TODO


## gazebo_ros_depth_camera

TODO

## gazebo_ros_openni_kinect

TODO
