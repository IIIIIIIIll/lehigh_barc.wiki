## Running the project ##

### The commands ###
There are total of five commands need for this project. 
```
roslaunch openni2_launch openni2.launch depth_registration:=true

roslaunch rtabmap_ros demo_turtlebot_mapping.launch localization:=true rgbd_odometry:=true

roslaunch rtabmap_ros demo_turtlebot_rviz.launch

rosrun ros_maestro ros_maestro_node   

rosrun ros_maestro cmd_vel_to_rotate_wheels.py
```

The first command is used to stream the camera, this is then used by the rtabmap server.  

The second command is used to start the navigation server, please replace the `demo_turtlebot_mapping.launch` file with the one provided in the repo. When one needs to map a new location, simply remove the `localization:=true` tag to start mapping  

The third command is used to start the visualization tool  

The forth tool start the maestro board, enabling it to send commands to the servos  

The fifth command connects the maestro board to the navigation stack  

