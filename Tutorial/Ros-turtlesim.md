## Title: Getting Started with turtlesim in ROS

Introduction:
In this beginner-level tutorial, you'll learn how to use turtlesim, a simple simulator for the Robot Operating System (ROS). Turtlesim provides an easy way to learn ROS basics, such as publishing, subscribing, and services, by controlling a turtle in a 2D simulation environment.



## Next

* Build your first MorBot Demo with [ROS-Workshop](Ros-Workshop)




Steps:

Launch turtlesim:
To start turtlesim, open a terminal window, and run the following command:
Copy code
roscore
This command starts the ROS Master, which manages communication between nodes. Now, open a new terminal window and run the following command:

Copy code
rosrun turtlesim turtlesim_node
You should see a new window with a blue background, gridlines, and a turtle in the center. This is the turtlesim environment.

Control the turtle using the turtle_teleop_key node:
Open another terminal window and run the following command:
Copy code
rosrun turtlesim turtle_teleop_key
Now, focus on the terminal window where you launched turtle_teleop_key and use the arrow keys to control the turtle. You'll see the turtle moving around the turtlesim environment.

Explore ROS topics in turtlesim:
While the turtlesim is running, open another terminal window and run the following command to list available topics:
Copy code
rostopic list
You will see several topics related to the turtlesim, such as /turtle1/cmd_vel, /turtle1/color_sensor, and /turtle1/pose.

Monitor the turtle's position:
To see the turtle's position in real-time, subscribe to the /turtle1/pose topic using the rostopic echo command:
bash
Copy code
rostopic echo /turtle1/pose
As you move the turtle around using the arrow keys, you'll see its position, orientation, and linear/angular velocities updated in the terminal window.

Control the turtle programmatically:
To control the turtle programmatically, we'll create a simple Python script using rospy. Create a new directory named 'scripts' in your workspace (e.g., ~/catkin_ws/src/scripts). In this directory, create a Python file named 'move_turtle.py' and add the following code:
python
Copy code
#!/usr/bin/env python

import rospy
from geometry_msgs.msg import Twist

def move_turtle():
    rospy.init_node('move_turtle', anonymous=True)
    pub = rospy.Publisher('/turtle1/cmd_vel', Twist, queue_size=10)
    rate = rospy.Rate(1)

    while not rospy.is_shutdown():
        vel = Twist()
        vel.linear.x = 2.0
        vel.angular.z = 1.0

        rospy.loginfo("Moving the turtle: linear_x = %s, angular_z = %s", vel.linear.x, vel.angular.z)
        pub.publish(vel)
        rate.sleep()

if __name__ == '__main__':
    try:
        move_turtle()
    except rospy.ROSInterruptException:
        pass
Make the script executable:

bash
Copy code
chmod +x move_turtle.py
Run the script with the following command:

Copy code
rosrun scripts move_turtle.py
You'll see the turtle moving in a circular pattern in the turtlesim environment.

Conclusion:
Congratulations! You've learned the basics of turtlesim and used it to explore ROS concepts such as topics, publishers, and subscribers. Turtlesim is a valuable tool for understanding how to work with real robots using ROS. Keep



