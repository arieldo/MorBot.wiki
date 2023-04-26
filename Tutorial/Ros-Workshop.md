## ros workshop 

1. Install ROS

2. in src mkdir scenarios 

3. copy jetbot_control_node /MorBot/resources/ROS/jetbot_control_node to morbot_ws/src

    bash 
    '''
    cd ~/resources/ROS 
    cp -r jetbot_control_node ~/morbot_ws/src
    catkin_make
    '''

4. make new packeg "workshop " in src/scenarios

    how to make new packeg 

    if not know how - [howto](Creating-New-Packages-in-ROS)
    if know how  - 

    1. mkdir ~/morbot_ws/src/scenarios
    2. cd ~/morbot_ws/src/scenarios
    3. catkin_create_pkg workshop rospy add more


    make lunch fils for jetbot_control_node 

5. run demo 

    1. roscore
    2. rosrun jetbot_control_node jetbot_control_node.py
    3. rostopic pub /cmd_vel geometry_msgs/Twist "linear:
      x: 0.1
      y: 0.0
      z: 0.0
    angular:
      x: 0.0
      y: 0.0
      z: 0.0"



<!-- 
######################################################################################
Here is the Python file with added in-line documentation:

#!/usr/bin/env python3

import rospy
from geometry_msgs.msg import Twist
from jetbot import Robot

print("jetbot controller")

Define the JetBotController class

class JetBotController:
def init(self):
# Initialize the ROS node
rospy.init_node('jetbot_controller', anonymous=True)

ruby
Copy code
    # Create a Robot object
    self.robot = Robot()

    # Subscribe to the '/cmd_vel' topic and define the callback function
    rospy.Subscriber('/cmd_vel', Twist, self.cmd_vel_callback)
    rospy.spin()

# Callback function for the '/cmd_vel' topic
def cmd_vel_callback(self, msg):
    # Extract linear and angular velocity from the message
    linear_x = msg.linear.x
    angular_z = msg.angular.z

    # Calculate motor speeds based on linear and angular velocities
    left_motor_speed = linear_x - angular_z
    right_motor_speed = linear_x + angular_z

    # Set motor speeds
    self.robot.set_motors(left_motor_speed, right_motor_speed)
Main function

if name == 'main':
try:
# Create a JetBotController object
jetbot_controller = JetBotController()
except rospy.ROSInterruptException:
# Handle the ROSInterruptException gracefully
pass

###############################################################

This code is a Python script for controlling a JetBot robot using the ROS (Robot Operating System) framework. The script subscribes to the /cmd_vel topic, which provides linear and angular velocity commands, and then sets the robot's motor speeds accordingly.

Here is an explanation of the main components of the code:

Import necessary libraries:
rospy: A Python library for interacting with the ROS framework.
geometry_msgs.msg: A package containing the Twist message type, which represents velocity in free space.
jetbot: A library for controlling the JetBot robot.
Print a message to indicate the script is running:
print("jetbot controller")
Define the JetBotController class:
__init__: The constructor initializes the ROS node, creates a Robot object, subscribes to the /cmd_vel topic, and starts the rospy.spin() loop to keep the node alive and process incoming messages.
cmd_vel_callback: A callback function that gets triggered when a new message is received on the /cmd_vel topic. The function extracts linear and angular velocities from the message, calculates the motor speeds, and then sets the motor speeds for the JetBot robot.
The if __name__ == '__main__': block is the main entry point of the script. It creates a JetBotController object and handles any rospy.ROSInterruptException exceptions that may occur, allowing the script to exit gracefully if needed.
When this script is executed, it will control the JetBot robot based on the velocity commands received from the /cmd_vel topic.


######################################################################################

6. run demo 

    1. roscore
    2. rosrun jetbot_control_node jetbot_controller.py
    3. rostopic pub /cmd_vel geometry_msgs/Twist "linear:
    x: 0.5
    y: 0.0
    z: 0.0
    angular:
    x: 0.0
    y: 0.0
    z: 0.0" -r 10

######################################################################################


    Title: How To Create a New ROS Package: "jetbot_control_node" with jetbot_controller.py and rospy Dependencies

Objective:
In this workshop, you will learn how to create a new ROS package called "jetbot_control_node" that contains a Python script named "jetbot_controller.py" in the "scripts" folder. You'll also learn how to add rospy dependencies to your package.

Prerequisites:

Basic understanding of ROS (Robot Operating System)
ROS installed on your computer
Basic Python programming knowledge
Step 1: Create the new ROS package

Open a terminal window.
Navigate to your ROS workspace's 'src' folder. Replace 'your_workspace' with the name of your workspace:
bash
Copy code
cd ~/your_workspace/src
Create a new package called "jetbot_control_node" with rospy as a dependency:
Copy code
catkin_create_pkg jetbot_control_node rospy
Your new package should now be created within the 'src' folder.
Step 2: Create the "scripts" folder and the "jetbot_controller.py" script

Navigate to the newly created "jetbot_control_node" folder:
bash
Copy code
cd jetbot_control_node
Create a "scripts" folder:
arduino
Copy code
mkdir scripts
Navigate to the "scripts" folder:
bash
Copy code
cd scripts
Create a new Python script named "jetbot_controller.py":
bash
Copy code
touch jetbot_controller.py
Make the script executable:
bash
Copy code
chmod +x jetbot_controller.py
Open "jetbot_controller.py" in your preferred text editor and copy the provided JetBot controller code. Save and close the file.
Step 3: Add rospy dependencies to the package

In the "jetbot_control_node" folder, open the "package.xml" file in your preferred text editor..

######################################################################################
 -->
