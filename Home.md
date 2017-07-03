# Welcome to the Husky-pick-place wiki!
## Downloading the required packages:
First off, we need to download the right packages. This project requires the following packages:
 husky_ur5_moveit_config, ur_description, husky_viz, gazebo, rviz, turtlebot_rviz_launchers

The urdf file needs to be changed in order for the simulations to work.
Enter the Following commands in the terminal to open the urdf file.

_roscd husky_description/urdf_

_sudo gedit husky.urdf.xacro_

Then look for the joint of the ur5_arm_base and change the origin values to the values shown below. 

 <!-- Join arm -->
      <joint name="ur5_arm_base" type="fixed">
        <parent link="top_plate_link" />
        <child link="ur5_arm_base_link" />
        <origin xyz="-0.2 0 0.0065" rpy="0.0 0.0 -1.57" />
      </joint>

Enter the following command in the terminal to start the simulations in gazebo and rviz (por is the package name).

_roslaunch por por_lvl2.launch_

The following command runs the program to pick and place an object.

_rosrun por VeelWaypoints.py_


## Kinematics

To understand how the UR5 moves, the forward kinematics of the system were calculated.

 
In this calculation, these diagrams representing the UR5 will be used. Circles are joints, rectangles are links and the star stands for the end effector.

Z7= . 
Where   is the angle between link 1 and the z axis, and  is the angle between link 7 and the x axis.

X7= 
Where  is the angle of link 2,4,6 and 7 with the x axis and the angle of link 3 and 5 with the z axis.

Y7=  
Where  is the angle of link 2,4,6 and 7 with the x axis and the angle of link 3 and 5 with the z axis.

