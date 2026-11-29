#1
src/：写的源码包都放这里。catkin 只认这一层里的包. 
build/：CMake 的临时构建目录，缓存和中间文件，一般不用管.
devel/：开发空间。编译出来的可执行文件、库、Python 模块在这里，还有 setup.zsh / setup.bash。.
install/：安装空间，类似 devel/ 的"正式版"，也可以 source 它的 setup.zsh.

#2
先在airhust_ws中进行catkin_make，然后执行
```
1. 系统 ROS 环境
source /opt/ros/noetic/setup.zsh

2. 仿真工作空间（提供 simulation 包）
source ~/airhust_ws/devel/setup.zsh

3. PX4 的包路径
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$HOME/PX4-Autopilot
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$HOME/PX4-Autopilot/Tools/simulation/gazebo/sitl_gazebo

4. 验证三个包都能找到
rospack find simulation
rospack find px4
rospack find mavlink_sitl_gazebo

5. 启动
roslaunch simulation sim.launch（这一步可以在另一个终端写了source devel后执行）
启动仿真环境；
```


然后在另一个终端：
```


cd ~/airhust_tutorial2026_ws/2关/airhust_tutorial26_template
catkin_make
source devel/setup.zsh
rosparam load src/template/config/template.yaml
rosrun template template
```

#3
