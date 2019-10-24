## Setup
1. We need three repositories for this sensor:
- [serial](http://wiki.ros.org/serial)
- [imu_tools](https://github.com/ccny-ros-pkg/imu_tools)
- [yostlab_imu](https://github.com/SoonerRobotics/yostlab_imu)

2. Note: the yostlab_imu driver has been forked from the original source so we can modify it to suit our needs
3. Download serial and imu_tools and extract the contents into igvc_ws/src. Also, navigate to igvc_ws/src and clone yostlab_imu as a submodule of the repository.
4. Run the following command to test the IMU
```
roslaunch yostlab_imu yost_imu_test.launch
```
5. Visualize the IMU rotations in rviz with the following command:
```
rosrun rviz rviz -d src/yostlab_imu/rviz/imu.rviz
```