## Released branches

Pull request CI is running on both the ROS buildfarm and the OSRF buildfarm for released branches:

For example, for Dashing:

* ROS farm: http://build.ros2.org/job/Dpr__gazebo_ros_pkgs__ubuntu_bionic_amd64/
* OSRF farm: https://build.osrfoundation.org/job/ros2_gazebo_pkgs-ci-pr_any_dashing-bionic-amd64/

To retrigger these builds, make the following comments on the pull request:

* ROS farm: `@ros-pull-request-builder retest this please`
* OSRF farm: `@osrf-jenkins run tests please`

## Next-turtle

For the `ros2` branch, there's no automated CI setup yet. It can be run manually by someone who has the correct permissions:

* Use this job: https://ci.ros2.org/job/ci_linux/
* Use a `CI_ROS2_SUPPLEMENTAL_REPOS_URL` like [this one](https://bitbucket.org/!api/2.0/snippets/chapulina/AeBk5n/410fc2655b33d8b6a3ce893e5f707967784137ea/files/ros2.repos), which has `gazebo_ros_pkgs`, `image_common` and `vision_opencv`.
* Set `CI_SCRIPTS_BRANCH` to one of the following so that extra dependencies are installed, and other necessary dependencies are not ignored:
  * Ubuntu 18.04 (Bionic)
    * `gazebo_ros_pkgs` 
  * Ubuntu 20.04 (Focal)
    * `gazebo_ros_pkgs_focal`
* Add `--packages-up-to gazebo_ros_pkgs` to `CI_BUILD_ARGS`
* Add `--packages-above gazebo_msgs` to `CI_TEST_ARGS`

Here's an example run: https://ci.ros2.org/job/ci_linux/6511/
