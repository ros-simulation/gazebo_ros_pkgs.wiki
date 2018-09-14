# Overview

This pages describes the changes the camera plugins in `gazebo_plugins` for ROS2, including a guide to migrate.

## gazebo_ros_camera

* **Topic names**: they should be given by remapping arguments inside `<ros>`, so `<imageTopicName>` and `<cameraInfoTopicName>` are deprecated.

* **Distortion**: On ROS1, distortion had to either be:
    * duplicated between the camera sensor and the plugin
    * or the `<auto_distortion>` flag had to be set to true so the plugin would use the distortion from the sensor

    On ROS2, all these flags are deprecated, and the distortion from the camera is always used.

* **Update rate**: set the rate on the sensor.

* **TF Frame ID**: The use of tf prefixes has been [deprecated entirely](http://wiki.ros.org/tf2/Migration#Removal_of_support_for_tf_prefix). The TF frame will by default be the name of the link the sensor is attached to, but may be overridden by setting the ```<frame_name>``` tag.

### SDF parameters

| ROS 1 | ROS 2 |
| ----- | ----- |
| `imageTopicName` | `<ros><argument>image_raw:=custom_image_raw</argument></ros>` |
| `cameraInfoTopicName` | `<ros><argument>camera_info:=custom_camera_info</argument></ros>` |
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

## gazebo_ros_camera_utils

TODO

## gazebo_ros_depth_camera

TODO


## gazebo_ros_openni_kinect

TODO

## gazebo_ros_triggered_camera

TODO

## gazebo_ros_multi_camera

TODO

## gazebo_ros_triggered_multi_camera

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
