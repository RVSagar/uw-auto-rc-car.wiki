## Useful Links
[RPLIDAR-A2 Support Page](http://www.slamtec.com/en/support#rplidar-a2)
[Driver Installation + ROS connection issues](http://answers.ros.org/question/199561/rplidar-driver-installation-problem-on-ubuntu/)
[Stopping LIDAR ROS Issue](http://answers.ros.org/question/267717/i-cant-control-my-rplidarcant-stop/)

To stop LIDAR motor: rosservice call /stop_motor

To run LIDAR with RVIZ: 
`sudo chmod 666 /dev/ttyUSB0`
`roslaunch rplidar_ros view_rplidar.launch`