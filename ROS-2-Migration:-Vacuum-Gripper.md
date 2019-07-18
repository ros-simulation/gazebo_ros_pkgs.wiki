# Overview
This pages describes the changes in the vacuum gripper plugin in `gazebo_plugins` for ROS 2, including a migration guide.

### Summary

* All SDF parameters are now `snake_cased`
* Use remapping argument to change default topic and service name(`grasping` and `switch`)
* `<max_distance>` and `<min_distance>` allow adjusting the range of the applied vacuum force
* `<max_force>` allows adjusting the maximum force the vacuum can apply on an object.
* A list of entities can be specified which are required to be unaffected by the vacuum force using `<fixed>`. Multiple entities can be specified using `<fixed>` multiple times. 

### SDF parameters

| ROS 1 | ROS 2 |
| ----- | ----- |
| `bodyName` | `link_name` |
| `topicName` | `<ros><argument>grasping:=custom_grasping</argument></ros>` |
| `robotNamespace` | :x: |

### Example Migration

#### ROS1
```.xml
    <plugin name='vacuum_gripper' filename='libgazebo_ros_vacuum_gripper.so'>

      <!-- Add a namespace -->
      <robotNamespace>/demo</robotNamespace>
      
      <!-- Link associated with gripper -->
      <bodyName>link</bodyName>

      <!-- Publisher topic name --> 
      <topicName>custom_grasping</topicName>

    </plugin>
```

#### ROS2
```.xml
    <plugin name='vacuum_gripper' filename='libgazebo_ros_vacuum_gripper.so'>

      <ros>
        <!-- Add a namespace -->
        <namespace>/demo</namespace>

        <!-- Remap service name -->
        <argument>switch:=custom_switch</argument>

        <!-- Remap publisher topic name -->
        <argument>grasping:=custom_grasping</argument>
      </ros>

      <!-- Link associated with gripper -->
      <link_name>link</link_name>

      <!-- Max and min distance to attract entities -->
      <max_distance>10.0</max_distance>
      <min_distance>0.01</min_distance>

      <!-- Max force applied while attracting entities -->
      <max_force>2</max_force>

      <!-- List of entities to be not attracted by the gripper -->
      <fixed>ground_plane</fixed>
      <fixed>wall</fixed>

    </plugin>
```