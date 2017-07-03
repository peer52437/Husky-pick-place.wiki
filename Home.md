# Welcome to the Husky-pick-place wiki!
## Downloading the required packages:
First off, we need to download the right packages. This project requires the following packages:
 husky_ur5_moveit_config, ur_description, husky_viz, gazebo, rviz, turtlebot_rviz_launchers

The urdf file needs to be changed in order for the simulations to work.
Enter the Following commands in the terminal to open the urdf file.

_roscd husky_description/urdf_

_sudo gedit husky.urdf.xacro_

Then look for the joint of the ur5_arm_base and change the origin values to the values shown below. 

_ <!-- Join arm -->_
      _<joint name="ur5_arm_base" type="fixed">_
        _<parent link="top_plate_link" />_
        _<child link="ur5_arm_base_link" />_
        _<origin xyz="-0.2 0 0.0065" rpy="0.0 0.0 -1.57" />_
      _</joint>_

Enter the following command in the terminal to start the simulations in gazebo and rviz (por is the package name).

_roslaunch por por_lvl2.launch_

The following command runs the program to pick and place an object.

_rosrun por VeelWaypoints.py_