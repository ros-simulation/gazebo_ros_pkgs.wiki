# Overview

This pages describes the changes the camera plugins in `gazebo_plugins` for ROS2, including a guide to migrate.

## gazebo_ros_camera

### SDF parameters

| ROS 1 | ROS 2 |
| ----- | ----- |
| `imageTopicName` | `<ros><argument>image_raw:=custom_image_raw</argument></ros>` |
| `cameraInfoTopicName` | `<ros><argument>camera_info:=custom_camera_info</argument></ros>` |
| `hackBaseline` | `hack_baseline` |
| `distortionK1` | `distortion_k1` |
| `distortionK2` | `distortion_k2` |
| `distortionK3` | `distortion_k3` |
| `distortionT1` | `distortion_t1` |
| `distortionT2` | `distortion_t2` |
| `cameraName` | `camera_name` |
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
