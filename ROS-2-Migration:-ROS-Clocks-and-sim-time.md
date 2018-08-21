# Overview
This pages describes simulation time in ROS 2, which works very similarly to simulation time in ROS 1.

## Sim time
As in ROS 1, nodes in ROS 2 can be configured to use _ROS time_, which is fed by an external source publishing to the `/clock` topic, such as a simulator or data playback.
See [this article](http://design.ros2.org/articles/clock_and_time.html) for more details.

To enable use of the simulation time for a ROS 2 node's clock, the node should have the `use_sim_time` parameter set on it.

## The clock publisher
The `gazebo_ros_init` plugin (loaded automatically from `gazebo_ros` launch files) will publish the current time of the Gazebo simulation to the `/clock` topic.
The publisher's Quality of Service settings are configured with a queue depth of 10 and transient local durability (see [this page](https://github.com/ros2/ros2/wiki/About-Quality-of-Service-Settings) for details).

No messages will be published to the `/clock` topic if the simulation is paused (this is the same in ROS 1).
Subscribers can opt to receive the previously-published time message(s) when the simulation is paused by requesting transient local durability in their Quality of Service settings.