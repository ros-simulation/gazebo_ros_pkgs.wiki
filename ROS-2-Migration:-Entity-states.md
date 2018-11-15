# Overview

In ROS 1, services for querying and setting the state (position and velocity) of entities in the world were provided by the `gazebo_ros_api_plugin`. In ROS 2, this feature is provided by the `gazebo_ros_state` plugin.

Read more about the migration of `gazebo_ros_api_plugin` at [ROS 2 Migration: gazebo_ros_api_plugin](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-gazebo_ros_api_plugin).

## Summary

* All spawn and delete service topics and messages have been renamed to better reflect the functionality, by including the word "entity", which encompasses models, links and lights in Gazebo.

* There are no longer separate services to get / set link and model states. Both are handled by the same service, which now also handles lights.

|    | ROS 1 | ROS 2 |
| -- | ----- | ----- |
| Service names | `get_model_state` | `get_entity_state` |
|  | `get_link_state` | `get_entity_state` |
|  | `set_model_state` | `get_model_state` |
|  | `set_link_state` | `get_entity_state` |
| | |
| Service types | `gazebo_msgs/GetModelState` | `gazebo_msgs/GetEntityState` |
|  | `gazebo_msgs/GetLinkState` | `gazebo_msgs/GetEntityState` |
|  | `gazebo_msgs/GetLinkState` | `gazebo_msgs/GetEntityState` |
| | |
| Fields | `model_name` | `name` (optional) |
| | `light_name` | `name` (optional) |
| | `model_xml` | `xml` |
| | `robot_namespace` (optional) | `robot_namespace` (optional) |
| | `initial_pose` (optional) | `initial_pose` (optional) |
| | `reference_frame` (optional) | `reference_frame` (optional) |


## Example usage

First, run Gazebo with the plugin:

`gazebo --verbose -s libgazebo_ros_factory.so`

### Spawn SDF models

Now call the spawn service from the command line, for example, to spawn a static SDF model:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "sdf_ball", xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><model name=\"will_be_ignored\"><static>true</static><link name=\"link\"><visual name=\"visual\"><geometry><sphere><radius>1.0</radius></sphere></geometry></visual></link></model></sdf>"}'`

### Spawn SDF lights

To spawn an SDF light, try for example:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "bulb", xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><light name=\"will_be_ignored\" type=\"directional\"></light></sdf>"}'`

### Spawn URDF robot

Now try this URDF robot:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{name: "urdf_ball", xml: "<?xml version=\"1.0\" ?><robot name=\"will_be_ignored\"><link name=\"link\"><visual><geometry><sphere radius=\"1.0\"/></geometry></visual><inertial><mass value=\"1\"/><inertia ixx=\"1\" ixy=\"0.0\" ixz=\"0.0\" iyy=\"1\" iyz=\"0.0\" izz=\"1\"/></inertial></link></robot>"}'`

### `name` field when spawning

Notice that since the `name` field was set in all examples above, the entity's name in the XML description (`will_be_ignored`) is always ignored.

Let's try to spawn another model without setting the `name` field. Run the following command a few times:

`ros2 service call /spawn_entity 'gazebo_msgs/SpawnEntity' '{xml: "<?xml version=\"1.0\" ?><sdf version=\"1.5\"><model name=\"another_model\"><static>true</static><link name=\"link\"><visual name=\"visual\"><geometry><sphere><radius>1.0</radius></sphere></geometry></visual></link></model></sdf>"}'`

You'll see that the first model spawned is called `another_model`, and subsequent ones are called `another_model_0`, `another_model_1`, etc.

### `robot_namespace` field when spawning

Just like in ROS 1, in ROS 2 the service provides the option of adding / changing the ROS namespace for all `gazebo_ros`-powered plugins in the entity being spawned.

However, note that while the convention in ROS 1 was to have a `<robotNamespace>` tag under `<plugin>`, in ROS 2, a `<ros><namespace>` tag is added instead.

This change shouldn't affect developers who are *calling* the service, but it may affect *plugin developers* who are relying on the `<robotNamespace>` tag in their own plugins. When porting your plugins to ROS 2, be sure to let `gazebo_ros::Node` handle the namespace for you and remove code that expects `<robotNamespace>`.

### Delete models

You can delete the ground plane model, for example, as follows:

`ros2 service call /delete_entity 'gazebo_msgs/DeleteEntity' '{name: "ground_plane"}'`

### Delete lights

You can delete the sun light, for example, as follows:

`ros2 service call /delete_entity 'gazebo_msgs/DeleteEntity' '{name: "sun"}'`

## Implementation details

* The ROS 1 version of the spawn service relied on a lot of custom code which used TinyXml to parse SDF and URDF files and update their values before sending a Gazebo factory message. The ROS 2 version is significantly shorter because it leverages the SDFormat library's parser to load both SDF and URDF files and manipulate their values.

