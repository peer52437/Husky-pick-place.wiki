# VeelWaypoints.py
This page will explain the python code that's used in the project. This code will start a menu where the operator can input a specific location or make the robot loop through the locations. These locations are changed using the parameters in this code.
When the robot has arrived at said location, the UR5 arm will be extended to simulate a pickup. The angles of the joints can also be changed in the file pos1_ur5.py

    #!/usr/bin/env python

This allows the file to be executed as a python script.
Next up is importing all the necessary libraries for this project to work. This includes the action library, which will move the robot, moveit to move the arm and basic geometry and system libraries.

    import sys
    import copy
    import rospy
    import actionlib
    import moveit_commander
    import moveit_msgs.msg
    import geometry_msgs.msg
    from geometry_msgs.msg import Point
    from move_base_msgs.msg import MoveBaseAction, MoveBaseGoal
    from math import radians, degrees
    from actionlib_msgs.msg import *
    import os

This piece of code will give the user a menu, where the user can individually call to three points, start, waypoint one and two. The next option is to perform a full round of these waypoints. It will also return a number which will be used in the next code block.

    class map_navigation():
        def choose(self):

            choice = 'q'

            rospy.loginfo("|-------------------------------|")
            rospy.loginfo("|PRESS A KEY:")
            rospy.loginfo("|'0': Start ")
            rospy.loginfo("|'1': Waypoint 1 ")
            rospy.loginfo("|'2': Waypoint 2 ")
            rospy.loginfo("|'10': Rondje ")
            rospy.loginfo("|'q': Quit ")
            rospy.loginfo("|-------------------------------|")
            rospy.loginfo("|WHERE TO GO?")
            choice = input()
            return choice

This is the initialization phase of the python script. It initializes the coordinates and attaches the node to the project.

            def __init__(self):


            # declare the coordinates of interest
            self.xStart = 0.028
            self.yStart = 0.024
            self.zStart = 0.001
            self.wStart = 1.000

            self.xWaypoint_1 = -1.466
            self.yWaypoint_1 = -3.253
            self.zWaypoint_1 = -0.489
            self.wWaypoint_1 = 0.872

            self.xWaypoint_2 = 1.975
            self.yWaypoint_2 = 7.534
            self.zWaypoint_2 = 0.984
            self.wWaypoint_2 = 0.175


            self.goalReached = False
            # initiliaze
            rospy.init_node('map_navigation', anonymous=False)

    	    rospy.sleep(10)							
            choice = self.choose()


After the choice has been made, the value of choice decides which snippet of code to enable. All of the if statements will send the coordinates to the robot, which will then use path planning to reach it's goal. WHen it has reached it's goal it will run the python script that moves the arm. This will either be in stow mode, where the arm will be during transport or in grabbing mode, where the robot is during pickup.
If the goal cannot be reached for whatever reason, it will give an error message: Hard Luck!.

        if (choice == 0):

            	self.goalReached = self.moveToGoal(self.xStart, self.yStart, self.zStart, self.wStart)
		if (self.goalReached):
                	rospy.loginfo("Stowing ur5")
			os.system('rosrun husky_control stow_ur5')


        elif (choice == 1):

	        self.goalReached = self.moveToGoal(self.xWaypoint_1, self.yWaypoint_1, self.zWaypoint_1, self.wWaypoint_1)
		if (self.goalReached):
                	rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
			rospy.loginfo("Stowing ur5")



        elif (choice == 2):

            	self.goalReached = self.moveToGoal(self.xWaypoint_2, self.yWaypoint_2, self.zWaypoint_2, self.wWaypoint_2)
		if (self.goalReached):
			rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
                	rospy.loginfo("Stowing ur5")


        elif (choice == 10):

            self.goalReached = self.moveToGoal(self.xStart, self.yStart, self.zStart, self.wStart)

            if (self.goalReached):
                rospy.loginfo("Stowing ur5")
		os.system('rosrun husky_control stow_ur5')
                # rospy.spin()


            # rospy.spin()

            else:
                rospy.loginfo("Hard Luck!")

            import time
            time.sleep(5)

            self.goalReached = self.moveToGoal(self.xWaypoint_1, self.yWaypoint_1, self.zWaypoint_1, self.wWaypoint_1)

            if (self.goalReached):
		rospy.loginfo("Grabbing stuff")
		os.system('rosrun husky_control pos1_ur5')
                rospy.loginfo("Stowing ur5")
                # rospy.spin()


            # rospy.spin()

            else:
                rospy.loginfo("Hard Luck!")

            import time
            time.sleep(5)

            self.goalReached = self.moveToGoal(self.xWaypoint_2, self.yWaypoint_2, self.zWaypoint_2, self.wWaypoint_2)

            if (self.goalReached):
		rospy.loginfo("Grabbing stuff")
		os.system('rosrun husky_control pos1_ur5')
                rospy.loginfo("Stowing ur5")

                # rospy.spin()


            # rospy.spin()

            else:
                rospy.loginfo("Hard Luck!")

            
        while choice != 'q':
            choice = self.choose()
            if (choice == 0):

                self.goalReached = self.moveToGoal(self.xStart, self.yStart, self.zStart, self.wStart)
		if (self.goalReached):
                	rospy.loginfo("Stowing ur5")
			os.system('rosrun husky_control stow_ur5')

            elif (choice == 1):

                self.goalReached = self.moveToGoal(self.xWaypoint_1, self.yWaypoint_1, self.zWaypoint_1,
                                                   self.wWaypoint_1)
		if (self.goalReached):
                	rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
			rospy.loginfo("Stowing ur5")


            elif (choice == 2):

                self.goalReached = self.moveToGoal(self.xWaypoint_2, self.yWaypoint_2, self.zWaypoint_2,
                                                   self.wWaypoint_2)
		if (self.goalReached):
			rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
                	rospy.loginfo("Stowing ur5")

												   
            elif (choice == 10):

                self.goalReached = self.moveToGoal(self.xStart, self.yStart, self.zStart, self.wStart)

                if (self.goalReached):
                	rospy.loginfo("Stowing ur5")
			os.system('rosrun husky_control stow_ur5')
                    # rospy.spin()


                # rospy.spin()

                else:
                    rospy.loginfo("Hard Luck!")

                import time
                time.sleep(5)

                self.goalReached = self.moveToGoal(self.xWaypoint_1, self.yWaypoint_1, self.zWaypoint_1,
                                                   self.wWaypoint_1)

                if (self.goalReached):
			rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
                 	rospy.loginfo("Stowing ur5")

                    # rospy.spin()


                # rospy.spin()

                else:
                    rospy.loginfo("Hard Luck!")

                import time
                time.sleep(5)

                self.goalReached = self.moveToGoal(self.xWaypoint_2, self.yWaypoint_2, self.zWaypoint_2,
                                                   self.wWaypoint_2)

                if (self.goalReached):
			rospy.loginfo("Grabbing stuff")
			os.system('rosrun husky_control pos1_ur5')
                    	rospy.loginfo("Stowing ur5")

                    # rospy.spin()

                    
                # rospy.spin()

                else:
                    rospy.loginfo("Hard Luck!")
                    
If 'q' is pressed in the menu, the program will shut down and stop the robot.       

    def shutdown(self):
        # stop turtlebot
        rospy.loginfo("Quit program")
        rospy.sleep()

This defines a client to send the coordinates to. It uses SimpleActionClient to make requests to the move_base server, which mvoes the robot.

    def moveToGoal(self, xGoal, yGoal, zGoal, wGoal):

        ac = actionlib.SimpleActionClient("move_base", MoveBaseAction)

        # wait for the action server to come up
        while (not ac.wait_for_server(rospy.Duration.from_sec(5.0))):
            rospy.loginfo("Waiting for the move_base action server to come up")

        goal = MoveBaseGoal()

        # set up the frame parameters
        goal.target_pose.header.frame_id = "map"
        goal.target_pose.header.stamp = rospy.Time.now()

        # moving towards the goal*/

        goal.target_pose.pose.position = Point(xGoal, yGoal, 0)
        goal.target_pose.pose.orientation.x = 0.0
        goal.target_pose.pose.orientation.y = 0.0
        goal.target_pose.pose.orientation.z = zGoal
        goal.target_pose.pose.orientation.w = wGoal

        rospy.loginfo("Sending goal location ...")
        ac.send_goal(goal)

        ac.wait_for_result(rospy.Duration(60))

        if (ac.get_state() == GoalStatus.SUCCEEDED):
            rospy.loginfo("You have reached the destination")
            return True

        else:
            rospy.loginfo("The robot failed to reach the destination")
            return False

This is the main loop, this will call the functions described above.

    if __name__ == '__main__':
        try:

            rospy.loginfo("You have reached the destination")
            map_navigation()
            rospy.spin()
        except rospy.ROSInterruptException:
    rospy.loginfo("map_navigation node terminated.")