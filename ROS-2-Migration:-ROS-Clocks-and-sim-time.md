# Overview
This pages describes simulation time in ROS 2, which works very similarly to simulation time in ROS 1.

## Sim time
As in ROS 1, nodes in ROS 2 can be configured to use _ROS time_, which is fed by an external source publishing to the `/clock` topic, such as a simulator or data playback.
See [this article](http://design.ros2.org/articles/clock_and_time.html) for more details.

To enable use of the simulation time for a ROS 2 node's clock, the node should have the `use_sim_time` parameter set on it.

## The clock publisher
The `gazebo_ros_init` plugin publishes the current time of the Gazebo simulation to the `/clock` topic.

To enable time publishing, you can load the plugin as Gazebo is launched using the `-s` option, i.e.:

`gazebo -s libgazebo_ros_init.so`

> :hourglass: **Coming up**: This plugin will be loaded automatically from `gazebo_ros` launch files

You can check time is being published correctly by echoing the `/clock` topic:

`ros2 topic echo /clock`

The publisher's Quality of Service settings are configured with a queue depth of 10 and transient local durability (see [this page](https://github.com/ros2/ros2/wiki/About-Quality-of-Service-Settings) for details).

No messages will be published to the `/clock` topic if the simulation is paused (this is the same in ROS 1).
Subscribers can opt to receive the previously-published time message(s) when the simulation is paused by requesting transient local durability in their Quality of Service settings.