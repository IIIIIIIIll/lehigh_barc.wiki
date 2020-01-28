## Platform ##  

The project was tested on Ubuntu 16.04 and Linux Mint 18.3 with ROS version Kinetic Kame. No significant modifications were made to the system. 

## Prerequisites ##  

### Camera ###
A 3D camera and its associated packages, for this project a Xtion-Pro was used and openni2 was used as a driver.  

### Navigation stack ###
A modified version of the navigation was used, in this case, one need to obtain the rtabmap_ros package. To make it fully compatible with the current setup, one has to modify it. Detailed instruction can be found in the [Development](https://github.com/IIIIIIIIll/lehigh_barc/wiki/Development) section of this wiki  

### Driver for the car ###
The drivers for the car can be found in this package, to move the car one can run the two nodes: `ros_maestro_node` and `cmd_vel_to_rotate_wheels.py`

## Further Improvements ##  

### Hardwares ###
Although quite powerful at its time, the CPU used onboard hardly holds itself during the experiments, resulting a maximum delay of more than 1.5 seconds  

### Softwares ###
The car can run on itself, however, certain parameters must be fine tuned. Current version is still quite novice. 
