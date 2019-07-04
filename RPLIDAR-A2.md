## Useful Links
* [RPLIDAR-A2 Support Page](http://www.slamtec.com/en/support#rplidar-a2)
* [ROS Wiki](http://wiki.ros.org/rplidar)
* [Driver Installation + ROS connection issues](http://answers.ros.org/question/199561/rplidar-driver-installation-problem-on-ubuntu/)
* [Stopping LIDAR ROS Issue](http://answers.ros.org/question/267717/i-cant-control-my-rplidarcant-stop/)

To run LIDAR with RVIZ: 
1. `sudo chmod 666 /dev/ttyUSB0`
2. `roslaunch rplidar_ros view_rplidar.launch`

Side note on git submodules:
* [Making Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
* [Deleting Git Submodules](https://gist.github.com/myusuf3/7f645819ded92bda6677)

To stop LIDAR motor: rosservice call /stop_motor

