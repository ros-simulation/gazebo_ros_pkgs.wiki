Thank you in advance for helping to port `gazebo_plugins` from ROS 1 to ROS 2! This guide has some guidelines to help contributors interested in porting plugins contained in this repository, and may also be helpful for developers migrating 3rd-party plugins or contributing new features to ROS 2 code in this repository.

> Note that this is a **guide for contributors** - for a guide on how to migrate to **use** `gazebo_ros_pkgs` with ROS 2, see the specific guide in the [wiki](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki).

You can check [#512](https://github.com/ros-simulation/gazebo_ros_pkgs/issues/512) and [#779](https://github.com/ros-simulation/gazebo_ros_pkgs/issues/779) to see which plugins haven't been ported yet.

These guidelines are meant to make sure that:

* The plugins are working as expected
* The code can be maintained for a longer time (by reducing duplication, standardizing style, having tests)
* Plugins can be easily tested both by newcomers and by experienced users

## Guidelines

### High level

* Delete the old files / parts of files from `.ros1_unported`

### In the code

* Follow ROS 2's [style guidelines](https://index.ros.org/doc/ros2/Developer-Guide/#id1).
* Remove all `ifdefs` for `GAZEBO_MAJOR_VERSION` for Gazebo 8 and below.
* Use the PIMPL pattern, see for example how the `GazeboRosTemplate` plugin has a [GazeboRosTemplatePrivate](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/e18bbab59c725ec33ef089bb7f599d4c38b5e7d6/gazebo_plugins/src/gazebo_ros_template.cpp#L25) class.
* Use `gazebo_ros::Node` instead of `rclcpp::Node`, and pass it the `sdf::ElementPtr` as shown in [this example](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/e18bbab59c725ec33ef089bb7f599d4c38b5e7d6/gazebo_plugins/src/gazebo_ros_template.cpp#L49).
* Avoid using `boost`, migrate to `std` types whenever possible, such as `std::mutex`, `std::bind`, `std::shared_ptr`... Boost should only be used when it can't be avoided, like when it comes from Gazebo's API.
* Double-check if all member variables are actually being used, and need to be held as member variables.
* Remove `<robotNamespace>` tags. Instead, use `<ros><namespace>`.
* Remove any SDF tags to set topic names, such as `<odomTopic>`. Instead, use remapping rules like `<ros><argument>odom:=custom_odom</argument></ros>`.
* Remove `tf_prefix` usage, since it is [deprecated](http://wiki.ros.org/hydro/Migration#tf2.2BAC8-Migration.Removal_of_support_for_tf_prefix).
* Remove `<updateRate>` tags from sensors, since that can be set directly in the sensor.
* `<gaussianNoise>`:
    * In sensors: Remove tags and use noise from [SDFormat](http://sdformat.org/spec?ver=1.6&elem=sensor#camera_noise) and [gazebo::sensors](http://gazebosim.org/api/dev/classgazebo_1_1sensors_1_1GaussianNoiseModel.html) instead.
    * Elsewhere: Use Ignition Math's [Random number generator](https://ignitionrobotics.org/api/math/6.0/classignition_1_1math_1_1Rand.html).
* Use the new [conversion](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/ros2/gazebo_ros/include/gazebo_ros/conversions) functions instead of manually converting types.
* When porting messages and services, remove `status_message` fields, which would be better suited for console logging.
* Use `nullptr` instead of `NULL`
* Use terms that match Gazebo and SDF concepts, i.e.:
    * API that refers to links should use the word "link" instead of "body"
    * API that works for any entity, such as models and lights, should use "entity" instead of "model"

### Testing

* Make sure all tests and linters pass, by running `colcon test`
* Add a basic test for the plugin. You should be able to start from one of the [tests for plugins already ported](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/ros2/gazebo_plugins/test).

### Documentation

* Document all functions and member variables, even if they're not documented in ROS 1.
* Add usage documentation to the header, see the [other plugins](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/ros2/gazebo_plugins/include/gazebo_plugins) for examples.
* Add a demo world with instructions similar to the ones [here](https://github.com/ros-simulation/gazebo_ros_pkgs/tree/ros2/gazebo_plugins/worlds).
* Add a migration guide for downstream users to the [wiki](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki).
