Welcome to the ampru wiki!

Installing the Arduino firmware  
`$ catkin_make ampru_base_firmware_ampru_wheel_base-upload`

Set USB persmissions  
`$ sudo usermod -a -G dialout $USER`  
`$ sudo chmod a+rw /dev/ttyUSB0`  


Creating Arduino custom message  
`$ catkin_make install ampru_msgs`  
`$ source install/setup.bash`  
`$ rm -rf ~/sketchbook/libraries/ros_lib`  
`$ rosrun rosserial_client make_libraries ~/sketchbook/libraries`  
