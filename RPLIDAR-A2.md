## Useful Links
[RPLIDAR-A2 Support Page](http://www.slamtec.com/en/support#rplidar-a2)

To stop LIDAR motor: rosservice call /stop_motor

To run LIDAR with RVIZ: 
`sudo chmod 666 /dev/ttyUSB0`
`roslaunch rplidar_ros view_rplidar.launch`