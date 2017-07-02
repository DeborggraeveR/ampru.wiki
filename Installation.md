`sudo su`  
`source /opt/ros/kinetic/setup.bash`  
`mkdir -p /opt/ros_ampru/src`  
`cd /opt/ros_ampru/src`  
`git clone https://github.com/DeborggraeveR/ampru.git .`  
`cd ..`  
`rosdep install --from-paths src --ignore-src`  
`catkin_make install`  
`source /opt/ros_ampru/install/setup.bash`  
`rosrun robot_upstart install ampru_base/launch/base.launch`  
`systemctl daemon-reload && systemctl start ampru`  
`reboot`  

