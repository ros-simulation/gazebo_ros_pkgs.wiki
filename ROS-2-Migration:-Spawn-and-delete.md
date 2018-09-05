# Overview

On ROS 1, services for spawning and deleting models and lights into simulation were provided by the `gazebo_ros_api_plugin`. On ROS 2, this feature is provided by the `gazebo_ros_factory` plugin.

Read more about the migration of `gazebo_ros_api_plugin` on [ROS 2 Migration: gazebo_ros_api_plugin](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-gazebo_ros_api_plugin).

## Summary

* Both the service topic and message have been changed to better reflect the functionality. The word "entity" encompasses both models and lights in Gazebo.
* On ROS 1, the `model_name` field was required. On ROS 2, the `name` field is optional:
    * If set, the service will fail to spawn an entity if there's already an entity with this name
    * If not set, the service won't check whether the name is already used. In case it is, Gazebo will automatically append numbers to the entity name.

|    | ROS 1 | ROS 2 |
| -- | ----- | ----- |
| Service topic | `spawn_model` | `spawn_entity` |
| Service message | `gazebo_msgs/SpawnModel` | `gazebo_msgs/SpawnEntity` |
| Message fields | `model_name` | `name` |
|                | `model_xml` | `xml` |

## Example usage

First, run Gazebo with the plugin:

`gazebo --verbose -s libgazebo_ros_factory.so`

### SDF models

Now call the spawn service from the command line, for example, to spawn a static SDF model:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "sdf_ball", xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><model name=\"will_be_ignored\"><static>true</static><link name=\"link\"><visual name=\"visual\"><geometry><sphere><radius>1.0</radius></sphere></geometry></visual></link></model></sdf>"}'`

### SDF lights

To spawn an SDF light, try for example:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "bulb", xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><light name=\"will_be_ignored\" type=\"directional\"></light></sdf>"}'`

### URDF robot

Now try this URDF robot:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "urdf_ball", xml: "<?xml version=\"1.0\" ?><robot name=\"will_be_ignored\"><link name=\"link\"><visual><geometry><sphere radius=\"1.0\"/></geometry></visual><inertial><mass value=\"1\"/><inertia ixx=\"1\" ixy=\"0.0\" ixz=\"0.0\" iyy=\"1\" iyz=\"0.0\" izz=\"1\"/></inertial></link></robot>"}'`

### `name` field

Notice that since the `name` field was set on all examples above, the entity's name in the XML description (`will_be_ignored`) is always ignored.

Let's try to spawn another model without setting the `name` field. Run the following command a few times:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><model name=\"another_model\"><static>true</static><link name=\"link\"><visual name=\"visual\"><geometry><sphere><radius>1.0</radius></sphere></geometry></visual></link></model></sdf>"}'`

You'll see that the first model spawned is called `another_model`, and subsequent ones are called `another_model_0`, `another_model_1`, etc.

### `robot_namespace` field

Just like in ROS 1, on ROS 2 the service provides the option of adding / changing the ROS namespace for all `gazebo_ros`-powered plugins in the entity being spawned.

However, note that while the convention on ROS 1 was to have a `<robotNamespace>` tag under `<plugin>`, on ROS 2, a `<ros><namespace>` tag is added instead.

This change shouldn't affect developers who are *calling* the service, but it may affect *plugin developers* who are relying on the `<robotNamespace>` tag in their own plugins. When porting your plugins to ROS 2, be sure to let `gazebo_ros::Node` handle the namespace for you and remove code that expects `<robotNamespace>`

## Implementation details

* The ROS 1 version of the spawn service relied on a lot of custom code which used TinyXml to parse SDF and URDF files and update their values before sending a Gazebo factory message. The ROS 2 version is significantly shorter because it leverages the SDFormat library's parser to load both SDF and URDF files and manipulate their values.

