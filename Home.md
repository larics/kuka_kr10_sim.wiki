Welcome to the kuka_kr10_sim wiki!

This repo contains packages to run robot KUKA KR10 R1100 sixx in Gazebo simulator. These packages are developed and tested on ROS Noetic distribution.

# Prerequirements
Check ros-control and ros-controllers packages are installed.

`sudo apt-get install ros-noetic-ros-control`

`sudo apt-get install ros-noetic-ros-controllers`

Install RQT Joint Trajectory Controller

`sudo apt-get install ros-noetic-rqt-joint-trajectory-controller`

Install scipy

`pip install scipy==1.2.0`

# Gazebo simulator
To launch KUKA KR10 Gazebo simulator run:

`roslaunch kuka_kr10_gazebo kr10_gazebo.launch`


# Control robot
To control the robot ROS-Control is used. Robot is controlled using JointTrajectoryController. Kuka KR10 ROS-Control package is launched though kr10_gazebo launch file.


## Moving robot
### Using RQT Joint Trajectory Controller

To move robot you can use ROS RQT Joint Trajectory controller.
To install Rqt Joint Trajectory controller run:

`sudo apt-get install ros-noetic-rqt-joint-trajectory-controller`

To run Rqt Joint trajectory controller run:

`rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller`

In Rqt GUI you need to choose arm_controller from controller_manager. Once you start controller, you can use sliders to move each joint of the robot.

### Through ROS-node.
In order to send robot to goal position through python ROS-Node, please check prepared script under kuka_kr10_gazebo/scripts/robotTest.py
