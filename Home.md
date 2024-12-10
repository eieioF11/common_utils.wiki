# How to use extension_node
# Use in ROS2
https://github.com/eieioF11/ros2_common_tools.git
## Install
### Installation with apt
Go to the following site to add a repository \
※Installation by rosdep is also possible by adding a repository. 

https://eieiof11.github.io/ppa/

Execute the following command to install
```bash
sudo apt install ros-$ROS_DISTRO-common-utils
```
### Build Manually
```bash
cd ros2_ws/src
git clone --recursive https://github.com/eieioF11/ros2_common_tools.git
cd ../
colcon build --symlink-install
```