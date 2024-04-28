Ros Workshop can be done <b>ONLY</b> on the ``jetbot``

In this workshop, you will learn how to create a new ROS package named ``jetbot_control_node`` in the morbot_ws workspace.

This package implements ros ``cmd_vel`` ``geometry_msgs/Twist``  topics and JetBot Motion liberis to drive the robot via Ros. 

This package can be a good stepping stone to developing Ros and JetBot projects. 

You will also copy From the MorBot git repository or create a ``jetbot_controller.py`` script in the package's scripts folder and install the necessary ``rospy`` and ``geometry_msgs`` dependencies.


## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Scenarios](#scenarios)
3. [Workshop scenario](#workshop_scenario)
4. [JetBot control package](#jetbot_control_package)
5. [Understand the jetbot_controller.py](#understand_jetbot_controller)
6. [Running the jetbot_controller node](#Running_the_node_jetbot_controller)
7. [Adding Launch File to jetbot_control_node](#Adding_Launch_File_to_jetbot_control_node)
8. [Building the workshop scenario](#building_the_workshop_scenario)
9. [AI driver for jetbot workshop scenario](#AI_driver)
10. ["Look Me In The Eyes" Scenarios for Jetbot](#lmite)
11. ["The Floor Is NOT Lava" Scenarios for Jetbot](#tfinl)

## Create a New ROS Package for JetBot Control Node

<a name="Prerequisites"></a>
### Prerequisites

- JetBot environment set up [Jetson Nano and Linux Setup](2.%20Jetson-Nano-Linux-Setup)
- ROS environment set up on your jetson , IF not Check out [HowTo ROS](3.%20ros)
- Basic knowledge of ROS concepts, such as nodes, topics, and messages ,IF not Check out [ROS 101](Ros-101)
- Basic knowledge of  Publisher and Subscriber in Python for ROS ,IF not Check out [ROS PubSubPy](PubSubPy)
- Basic knowledge of Creating new [Packages in ROS](Creating-New-Packages-in-ROS)  
- Basic knowledge of Python programming language 

### dependencies : 

- rospy:
 
    ``rospy`` is a Python library for the Robot Operating System (ROS) that enables Python programmers to easily interface with the ROS system. With rospy, you can create ROS nodes, subscribe and publish to topics, call and provide services, and interact with the ROS parameter server, among other things. It simplifies the process of developing Python-based ROS applications and helps to manage communication between various nodes in a distributed robot system.

- geometry_msgs:

    ``geometry_msgs`` package contains messages for common geometric primitives such as points, vectors, and poses. These messages are used to interact with the ROS geometry library, which provides a variety of geometry-related functionality, including conversions between rotation matrices, quaternions, and Euler angles; a 2D transform library; and a 2D polygon library.

<a name="scenarios"></a>
### scenarios

One ros workspace can have many projects that utilize the same package but with different purposes 

To better organize different projects we will Create the ``scenarios`` folder inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`): 

```bash
cd ~/MorBot/morbot_ros/morbot_ws/src
mkdir scenarios
``` 
<a name="workshop_scenario"></a>
### workshop scenario

The workshop scenario is a hands-on learning experience, The main goal of a workshop scenario is to provide practical experience and deepen the understanding of ROS concepts, ultimately enabling participants to apply the knowledge in real-world robotics applications.

In this workshop, we will create a new package named `workshop` inside the `scenarios` folder.

```bash
cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios
catkin_create_pkg workshop rospy geometry_msgs
```

<a name="jetbot_control_package"></a>
### Jetbot control package 

The jetbot_control_node package is a ROS package that implements the jetbot_control_node node. This node is responsible for controlling the JetBot robot. It subscribes to the `/cmd_vel` topic and publishes the appropriate motor speeds to the JetBot robot.

`/cmd_vel` is a commonly used ROS topic name for sending velocity commands to a mobile robot. The topic is generally used with messages of the `geometry_msgs/Twist` type, which represents velocities in free space.

The `jetbot_control_node` package can be used in a lot of applications and there it will sit in the `src` folder inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`)
(<b>And Not in a specific scenario</b>)

1. Create a new package named `jetbot_control_node` inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src
    catkin_create_pkg jetbot_control_node rospy geometry_msgs
```

2. Create a new directory named `scripts` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node
    mkdir scripts 
```

3. Create a new source file inside the `scripts` directory. For example, create a Python file named `jetbot_controller.py`:

```bash
    cd scripts
    touch jetbot_controller.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node/scripts
    chmod +x jetbot_controller.py
```
<a name="understand_jetbot_controller"></a>
4. <b>understand the ``jetbot_controller.py``</b> 

This Python script for controlling a JetBot robot using the ROS framework. 
The script subscribes to the ``/cmd_vel`` topic, which provides linear and angular velocity commands, and then sets the robot's motor speeds accordingly.

The script uses the JetBot Python library to control the robot's motors. The library provides a Robot class that can be used to control the robot's motors. The Robot class has a ``set_motors()`` method that can be used to set the motor speeds. The ``set_motors()`` method takes two arguments: the left motor speed and the right motor speed. The motor speeds are specified as floating-point values between -1.0 and 1.0, where -1.0 is full speed backward, 0.0 is stopped, and 1.0 is full speed forward.


```python
#!/usr/bin/env python3

import rospy
from geometry_msgs.msg import Twist
from jetbot import Robot

print("Start jetbot controller")
class JetBotController:
    def __init__(self):
        # Initialize the ROS node
        rospy.init_node('jetbot_controller', anonymous=True)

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

if __name__ == '__main__':
    try:
        # Create a JetBotController object
        jetbot_controller = JetBotController()
    except rospy.ROSInterruptException:
        # Handle the ROSInterruptException gracefully
        pass

```

### let's break down ``jetbot_controller.py`` 

a. Import the necessary modules:

```python
    #!/usr/bin/env python3

    import rospy 
    from geometry_msgs.msg import Twist 
    from jetbot import Robot 
```
   - ``rospy``: A Python library for ROS
   - ``geometry_msgs.msg``: A Python library for ROS messages
   - ``jetbot``: A Python library for controlling the JetBot robot 

b. Create a class named `JetBotController`:

```python
    class JetBotController:
        def __init__(self):
            # Initialize the ROS node
            rospy.init_node('jetbot_controller', anonymous=True)

            # Create a Robot object
            self.robot = Robot()

            # Subscribe to the '/cmd_vel' topic and define the callback function
            rospy.Subscriber('/cmd_vel', Twist, self.cmd_vel_callback)
            rospy.spin()
```

Define the JetBotController class:

- __init__ : The constructor initializes the ROS node, creates a Robot object, subscribes to the ``/cmd_vel`` topic, and starts the ``rospy.spin()`` loop to keep the node alive and process incoming messages. 

c. Create a callback function for the `/cmd_vel` topic:

```python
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
```

- ``cmd_vel_callback`` : A callback function that gets triggered when a new message is received on the ``/cmd_vel`` topic. 
The function extracts linear and angular velocities from the message, calculates the motor speeds, and then sets the motor speeds for the JetBot robot.

d. Create a `main()` function that creates a `JetBotController` object:

```python
    if __name__ == '__main__':
        try:
            # Create a JetBotController object
            jetbot_controller = JetBotController()
        except rospy.ROSInterruptException:
            # Handle the ROSInterruptException gracefully
            pass
```

- ``main()`` : The main function creates a JetBotController object.

- In this code snippet, the ``try`` block attempts to create an instance of the ``JetBotController`` class. This class is responsible for setting up the ROS node and initializing the JetBot robot. The ``try`` block ensures that the program will attempt to execute the code inside it without causing the entire program to crash if an exception occurs.

- The ``except rospy.ROSInterruptException``: block catches any ``ROSInterruptException`` that might be raised during the execution of the code inside the ``try`` block. This specific ``exception`` is raised by ROS when there is an interruption to the normal execution of the node, such as a keyboard interrupt or a shutdown request from the ROS system. By using the except block, the program can handle this exception gracefully, allowing the script to exit without causing a crash or unexpected behavior.

    In this case, the handling of the exception is minimal, as it simply uses the ``pass`` statement to do nothing and exit the block. This means that if a ``ROSInterruptException`` is caught, the program will exit the ``try`` and ``except`` blocks and terminate gracefully without any additional actions.


#### functional version of jetbot controller class-based code:

```python
#!/usr/bin/env python3

import rospy
from geometry_msgs.msg import Twist
from jetbot import Robot

def cmd_vel_callback(msg, robot):
    # Extract linear and angular velocity from the message
    linear_x = msg.linear.x
    angular_z = msg.angular.z

    # Calculate motor speeds based on linear and angular velocities
    left_motor_speed = linear_x - angular_z
    right_motor_speed = linear_x + angular_z

    # Set motor speeds
    robot.set_motors(left_motor_speed, right_motor_speed)

def main():
    print("Start jetbot controller")

    # Initialize the ROS node
    rospy.init_node('jetbot_controller', anonymous=True)

    # Create a Robot object
    robot = Robot()

    # Subscribe to the '/cmd_vel' topic and define the callback function
    rospy.Subscriber('/cmd_vel', Twist, cmd_vel_callback, callback_args=robot)
    rospy.spin()

if __name__ == '__main__':
    try:
        main()
    except rospy.ROSInterruptException:
        # Handle the ROSInterruptException gracefully
        pass

```

<!-- 5. Modify the `CMakeLists.txt` file in your package directory to include the new node during the build process. For example, if you created a Python node, add the following lines:

```bash
    catkin_install_python(PROGRAMS
      scripts/jetbot_controller.py
      DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
    )
``` -->

6. Build the package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
```

<a name="Running_the_node_jetbot_controller"></a>
7. Try Running the node:

1. Launch a new terminal

    ```bash
    roscore
    ```

2. Launch a new terminal

    - `rosrun` is a command-line tool in the ROS used to run individual nodes or packages within a ROS environment. 
    It simplifies launching nodes without needing to create and configure launch files. 

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node/scripts
    rosrun jetbot_control_node jetbot_controller.py
```

8. Test the node by publishing a Twist message to the `/cmd_vel` topic:
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

* Launch a new terminal

```bash
   rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"

```
9. To stop the node, press `Ctrl+C` in the terminal where the node is running. 
#### Attention! The robot will not stop automatically after the node terminates!
#### You must send a new message with zero speed to halt the robot:

```bash
   rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"

```

Your `jetbot_control_node` package is now set up with the `jetbot_controller.py` script  in the scripts folder and all necessary `rospy` and ``geometry_msgs`` dependencies.

In the future, you can extend this package by adding more scripts or nodes to control various aspects of the JetBot robot. Remember to modify the `package.xml` file in the `jetbot_control_node` folder if you need to add more dependencies.

### Adding teleoperate

We using the package `teleop_twist_keyboard` that allows you to control your robot's movements by issuing commands from the keyboard. It publishes `geometry_msgs/Twist` messages to the 
`/cmd_vel` topic. VERY COOL :) 

1. Install the `teleop_twist_keyboard` package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src
    git clone https://github.com/ros-teleop/teleop_twist_keyboard.git
```

2. Build the package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
```

3. Run the `teleop_twist_keyboard` node:

* Ensure that you have `roscore` actively running in one terminal, and `jetbot_controller.py` executing in a separate terminal.

* Launch a new terminal

```bash
    rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

4. Test the node by pressing the keys to control the robot's movements:
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

    - `i` - forward
    - `k` - backward
    - `j` - left
    - `l` - right
    - `u` - forward-left
    - `o` - forward-right
    - `m` - backward-left
    - `.` - backward-right
    - `,` - stop

5. To stop the node, press `Ctrl+C` in the terminal where the node is running.


<a name="Adding_Launch_File_to_jetbot_control_node"></a>
### Adding Launch File to `jetbot_control_node` 

ROS launch files are XML files used to configure and start multiple nodes, parameters, and other settings required for a specific robot application. They provide a convenient way to start a complex system with a single command. Launch files typically have a ".launch" extension and use the roslaunch command-line tool to execute them. They simplify the process of starting and managing multiple nodes, allowing for greater flexibility and organization in robot software development.

To add a new launch file to your package, follow these steps:

1. Add a new directory named `launch` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/jetbot_control_node
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `jetbot_controller.launch`:

```bash
    cd launch
    touch jetbot_controller.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch:

```bash
   <launch>
    <node name="jetbot_controller" pkg="jetbot_control_node" type="jetbot_controller.py" output="screen" />
</launch>

```

4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
```

6. Source the workspace's setup.bash file to make the new launch file available in your ROS environment:

```bash
    source devel/setup.bash
```

7. Run the launch file using the roslaunch command:

```bash
    roslaunch jetbot_control_node jetbot_controller.launch
```

8. To stop the launch file, press `Ctrl+C` in the terminal where the launch file is running.

9. Test the node by publishing a Twist message to the `/cmd_vel` topic:
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

    * Launch a new terminal

```bash
   rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"

```
9. To stop the node, press `Ctrl+C` in the terminal where the node is running. 
#### Attention! The robot will not stop automatically after the node terminates!
#### You must send a new message with zero speed to halt the robot:

```bash
   rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0"

```

#### OR use teleop :  

* Launch a new terminal

```bash
    rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

Now, you have successfully added nodes and launch files to your ROS package. You can continue to develop your package by adding more nodes, launch files, or other resources as needed. Remember to build your package and source the setup.bash file after making changes.

<a name="building_the_workshop_scenario"></a>
## building the workshop scenario 

```bash
cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop
```
#### Add scripts to your workshop scenario

1. Create a new directory named `scripts` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop
    mkdir scripts 
```

2. Create a new source file inside the `scripts` directory. For example, create a Python file named `jetbot_motion_control.py`:

```bash
    cd scripts
    touch jetbot_motion_control.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    chmod +x jetbot_motion_control.py

```

3. <b>understand the ``jetbot_motion_control.py``</b> 

The script starts by initializing the ROS node with `rospy.init_node()`. It then creates a Publisher object that publishes to the `/cmd_vel` topic. The `queue_size=10` parameter sets the outgoing message queue size.

The script enters a loop that continues until the node is shut down. Inside the loop, it creates a `Twist` message and sets the linear and angular velocities. The linear velocity along the x-axis is set to 0.5 (usually meters/second), and the angular velocity around the z-axis is set to 0.1 (usually radians/second).

```python
#!/usr/bin/env python
import rospy
from geometry_msgs.msg import Twist

def driver():
    # Initialize the Publisher Node with name 'jetbot_motion_control'
    rospy.init_node('jetbot_motion_control', anonymous=True)
    
    # Create a Publisher object, publishing to the '/cmd_vel' topic
    pub = rospy.Publisher('/cmd_vel', Twist, queue_size=10)
    
    # Set the publishing rate (Hz)
    rate = rospy.Rate(10) 

    while not rospy.is_shutdown():
        # Initialize a Twist message
        twist_msg = Twist()
        
        # Set the linear and angular velocities
        twist_msg.linear.x = 0.5
        twist_msg.angular.z = 0.1

        # Publish the message
        pub.publish(twist_msg)

        # Sleep for the remaining time of the rate
        rate.sleep()

if __name__ == '__main__':
    try:
        driver()
    except rospy.ROSInterruptException:
        pass

```

#### Adding Launch File to `workshop` 

To add a new launch file to your package, follow these steps:

1. Add a new directory named `launch` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `workshop_jetbot_controller.launch`:

```bash
    cd launch
    touch workshop_jetbot_controller.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch:

```bash
    <launch>
    <node name="jetbot_controller" pkg="jetbot_control_node" type="jetbot_controller.py" output="screen" />
    <node name="jetbot_motion_control" pkg="workshop" type="jetbot_motion_control.py" output="screen" />
    </launch>

```

4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
```

6. Source the workspace's setup.bash file to make the new launch file available in your ROS environment:

```bash
    source devel/setup.bash
```

7. Run the launch file using the roslaunch command:

```bash
    roslaunch workshop workshop_jetbot_controller.launch
```

8. To stop the launch file, press `Ctrl+C` in the terminal where the launch file is running.
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

* To stop the node, press `Ctrl+C` in the terminal where the node is running.


<a name="AI_driver"></a>
## building AI driver scenarios for jetbot 

Let's create an AI driver scenario for Jetbot using ROS, detectNet, and several additional scripts.

### Overview 

The basic idea is to use the camera feed from the `Jetbot`, perform `object detection` on the images using `detectNet`, and then move the `Jetbot` based on the `detected objects` positions.

`AI_driver`: This is a new Python script that subscribes to the detection results and calculates the required movement commands for the Jetbot. It then publishes these commands on the cmd_vel topic. Here's a brief explanation of the code:

`detections_callback(data):` This function is the callback for the object detection results topic. It processes each detection and calculates the required movement commands to make the Jetbot follow the detected object. It publishes these commands on the `cmd_vel` topic.

`size_callback(data):` This function is the callback for the `camera feed` from `camera_publisher` image size topic. It updates the global `image_width` and `image_height` variables each time a new message arrives.

`listener():` This is the main function of the script. It initializes a ROS node, defines the publishers and subscribers, and starts the ROS event loop.

### Prerequisites

- DetectNet [ROS Node](Detectnet-ROS)
- Jetbot Camera publishing [package](Jetbot-Camera-ROS)

1. create a New workshop Python file named `ai_driver.py`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    touch ai_driver.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    chmod +x ai_driver.py
```

2. <b>The ``ai_driver.py``</b>

```python
#!/usr/bin/env python

import rospy
from vision_msgs.msg import Detection2DArray
from std_msgs.msg import Int32MultiArray
from geometry_msgs.msg import Twist

def detections_callback(data):
    global cmd_vel_pub, target_id, image_width, image_height

    # Assume no detection at first
    detection_found = False

    for detection in data.detections:

        # Ensure we only follow the specified target_id
        if detection.results[0].id != target_id:
            continue

        # rospy.loginfo('       Cente_x: %s', detection.bbox.center.x)
        # rospy.loginfo('       size_x: %s', detection.bbox.size_x)        
        # rospy.loginfo('       size_y: %s', detection.bbox.size_y)
        

        twist = Twist()

        # Calculate the error as the distance of the object's center from the image's center
        error = detection.bbox.center.x - image_width / 2

        # Control gain
        Kp = 0.0005  # Lowered for slower movements

        # Calculate the angular speed with a proportional control
        twist.angular.z = -Kp * error

        # Calculate the distance error as the difference of the size of the bounding box from a desired size
        # Use the mean of the width and height of the bounding box
        bbox_size = (detection.bbox.size_x + detection.bbox.size_y) / 2
        desired_size = image_width * 0.4  # let's say we want the object to take up SOME% of the image width 
        size_error = bbox_size - desired_size

        # Proportional control for forward speed
        Kp_distance = 0.0009  # Lowered for slower movements
        twist.linear.x = -Kp_distance * size_error

        # print(twist.linear.x , twist.angular.z)

        cmd_vel_pub.publish(twist)

        # Detection was found
        detection_found = True

    # If no detection was found, stop the robot
    if not detection_found:
        twist = Twist()
        cmd_vel_pub.publish(twist)


def size_callback(data):
    global image_width, image_height

    image_width, image_height = data.data

    # rospy.loginfo('Image size: %s', data.data)

def listener():
    global cmd_vel_pub, image_width, image_height, target_id

    rospy.init_node('detection_listener', anonymous=True)

    image_width = 0
    image_height = 0

    # Fetch the target_id parameter, defaulting to 0 if it's not set
    target_id = rospy.get_param("~target_id", None) # from list ssd_coco_labels.txt

    cmd_vel_pub = rospy.Publisher('cmd_vel', Twist, queue_size=1)

    rospy.Subscriber('/detections/info', Detection2DArray, detections_callback)
    rospy.Subscriber('/image_size', Int32MultiArray, size_callback)
    rospy.spin()

if __name__ == '__main__':
    listener()


##################### more controls ##################


#  if detection.bbox.center.x < image_width / 2:
#             # Move left
#             twist.angular.z = 0.1
#         elif detection.bbox.center.x > image_width / 2:
#             # Move right
#             twist.angular.z = -0.1

#######################################################

```


3. Build the package
    
    ```bash
        cd ~/MorBot/morbot_ros/morbot_ws
        catkin_make
        source devel/setup.bash
    ```

* This AI driver scenario involves the coordination of multiple packages, so it is highly recommended to utilize a comprehensive launch file for a streamlined experience. Launch files in ROS allow you to start up multiple nodes at once and configure parameters, making it a valuable tool for complex systems.
### Create a FTL FULL Demo Launch File

The "Follow the Leader" (FTL) demo enables the Jetbot to track and follow a specific object (in this case, a person). To facilitate this demo, we'll create a launch file that incorporates all necessary ROS nodes.

Start by creating a new launch file in the workshop scenario directory. This launch file will include the `camera_publisher`, `web_video_server`, `detectnet`, `AI_driver`, and `jetbot_controller` nodes.

1. Create a new launch file inside the `launch` directory. For example, create a launch file named `FTL_demo.launch`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/launch
    touch FTL_demo.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch:

```bash
    <launch>
    <!-- Argument for whether to include the jetbot_controller -->
    <arg name="with_controller" default="false"/>

    <!-- Start the camera_publisher node -->
    <node name="camera_publisher" pkg="camera_publish" type="camera_publisher.py" output="screen">
        <param name="camera_type" value="jetbot" /> <!-- "webcam" or "jetbot" -->
    </node>

    <!-- Start the web_video_server node -->
    <node name="web_video_server" pkg="web_video_server" type="web_video_server" output="screen" />

    <!-- Start the detectnet node -->
    <node name="detectnet" pkg="detectnet" type="detectnet_ros_node.py" output="screen" />
    
    <!-- Start the AI_driver node -->
    <node name="AI_driver" pkg="workshop" type="ai_driver.py" output="screen">
        <!-- Set the desired ID (1 for a person) -->
        <param name="target_id" value="1" />
    </node>

    <!-- Start the jetbot_controller node if with_controller argument is true -->
    <group if="$(arg with_controller)">
        <node name="jetbot_controller" pkg="jetbot_control_node" type="jetbot_controller.py" output="screen" />
    </group>
</launch>

```
4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
    
```

* For FTL on `person` class , You'll need to set the `target_id` parameter to `1` for the `AI_driver` node within the launch file. This parameter corresponds to the ID for a `person` in the `ssd_coco_labels list` list (see blow).  

* It's highly recommended to spend time fine-tuning the PID controller values. Manipulating these values will impact the responsiveness and stability of the robot's movements. By adjusting the proportional (P) gains, you can achieve the optimal balance for your specific scenario.

<b>By default</b>, this launch file does not activate the JetBot controller node. This means the robot won't physically move, but the cmd_vel topic will be published. This feature is particularly useful for fine-tuning and testing the system before physically running the robot.

* For fine-tuning and testing run : 

```bash
    roslaunch workshop FTL_demo.launch with_controller:=false
```
* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections/overlay` to view the camera `detections`


* Check the published images:

```bash
    rostopic echo /detections/info
```

* Check the `cmd_vel`

```bash
    rostopic echo /cmd_vel
```


After thoroughly testing and ensuring the system is ready for operation, you can enable the JetBot controller node to initiate physical movement. To do this, launch the system with the with_controller argument set to true:

6. Run the launch file using the roslaunch command:

```bash
roslaunch workshop FTL_demo.launch with_controller:=true
```
* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections/overlay` to view the camera `detections`

* To stop the launch file, press `Ctrl+C` in the terminal where the launch file is running.
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

## Class ID List for ssd coco labels

| Class ID | Class Name |
| --- | --- |
| 1 | person |
| 2 | bicycle |
| 3 | car |
| 4 | motorcycle |
| 5 | airplane |
| 6 | bus |
| 7 | train |
| 8 | truck |
| 9 | boat |
| 10 | traffic light |
| 11 | fire hydrant |
| 12 | street sign |
| 13 | stop sign |
| 14 | parking meter |
| 15 | bench |
| 16 | bird |
| 17 | cat |
| 18 | dog |
| 19 | horse |
| 20 | sheep |
| 21 | cow |
| 22 | elephant |
| 23 | bear |
| 24 | zebra |
| 25 | giraffe |
| 26 | hat |
| 27 | backpack |
| 28 | umbrella |
| 29 | shoe |
| 30 | eye glasses |
| 31 | handbag |
| 32 | tie |
| 33 | suitcase |
| 34 | frisbee |
| 35 | skis |
| 36 | snowboard |
| 37 | sports ball |
| 38 | kite |
| 39 | baseball bat |
| 40 | baseball glove |
| 41 | skateboard |
| 42 | surfboard |
| 43 | tennis racket |
| 44 | bottle |
| 45 | plate |
| 46 | wine glass |
| 47 | cup |
| 48 | fork |
| 49 | knife |
| 50 | spoon |
| 51 | bowl |
| 52 | banana |
| 53 | apple |
| 54 | sandwich |
| 55 | orange |
| 56 | broccoli |
| 57 | carrot |
| 58 | hot dog |
| 59 | pizza |
| 60 | donut |
| 61 | cake |
| 62 | chair |
| 63 | couch |
| 64 | potted plant |
| 65 | bed |
| 66 | mirror |
| 67 | dining table |
| 68 | window |
| 69 | desk |
| 70 | toilet |
| 71 | door |
| 72 | tv |
| 73 | laptop |
| 74 | mouse |
| 75 | remote |
| 76 | keyboard |
| 77 | cell phone |
| 78 | microwave |
| 79 | oven |
| 80 | toaster |
| 81 | sink |
| 82 | refrigerator |
| 83 | blender |
| 84 | book |
| 85 | clock |
| 86 | vase |
| 87 | scissors |
| 88 | teddy bear |
| 89 | hair drier |
| 90 | toothbrush |


<a name="lmite"></a>
## Building "Look Me In The Eyes" Scenarios for Jetbot using PoseNet

### Introduction: 

"Look Me In The Eyes" is an interesting scenario where you get your Jetbot to maintain its orientation to face you directly, regardless of where you move. This is achieved by using PoseNet to identify facial keypoints, and adjusting the bot's direction based on these keypoints.

### Prerequisites

- PoseNet [ROS Node](Posenet-ROS)
- Jetbot Camera publishing [package](Jetbot-Camera-ROS)

1. create a New workshop Python file named `face_control.py`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    touch face_control.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    chmod +x face_control.py
```

2. <b>The ``face_control.py``</b>

```python
#!/usr/bin/env python
import rospy
import time
from posenet.msg import Pose2DArray
from geometry_msgs.msg import Twist

class FaceControlJetbot:
    def __init__(self):
        rospy.init_node('face_control_jetbot', anonymous=True)
        self.cmd_pub = rospy.Publisher('/cmd_vel', Twist, queue_size=10)
        self.subscriber = rospy.Subscriber('/pose_estimations/info', Pose2DArray, self.callback)

        self.reference_center = {"x": None, "y": None}
        self.center_points_sum = {"x": 0, "y": 0}
        self.sample_count = 0
        self.record_time = rospy.Duration(5)  # Record for 5 seconds
        self.start_time = rospy.Time.now()

        # Initializing the PID controller with arbitrary gains
        # PID Controller parameters
        self.kp = 0.005
        self.ki = 0.0
        self.kd = 0.0
        self.previous_error = 0.0
        self.integral = 0.0
        self.max_output = 0.5
        self.min_output = -0.5

        # Deadzone for movement. If movement is within this range, do not move
        self.deadzone_threshold = 5.0  # You can adjust this value


        print("Node initialized. Starting to record reference points for 5 seconds...")

    def compute_pid(self, error):
        self.integral += error
        derivative = error - self.previous_error
        output = self.kp * error + self.ki * self.integral + self.kd * derivative
        self.previous_error = error

        return min(max(output, self.min_output), self.max_output)
    
    def scale_twist_value(self, movement):
        """ Scale the control value based on the magnitude of the movement """
        scaled_value = (abs(movement) / 100.0) * 0.5  # Scales the value such that maximum is 0.5
        return min(scaled_value, 0.5)  # Cap the scaled value to a maximum of 0.5



    def callback(self, data):
        keypoints = data.keypoints
        keypoint_names = data.keypoint_names
        
        # Extract positions of required keypoints
        current_positions = {}
        for i, name in enumerate(keypoint_names):
            if name in ["nose", "left_eye", "right_eye"]:
                current_positions[name] = keypoints[i]

        # If none of the keypoints are detected, stop the robot.
        if not current_positions:
            print("Required keypoints not detected. Stopping the robot.")
            twist = Twist()  # Default is zero velocities.
            self.cmd_pub.publish(twist)
            return

        if rospy.Time.now() - self.start_time < self.record_time:
            # Still in recording phase
            self.sample_count += 1
            for name, pos in current_positions.items():
                self.center_points_sum["x"] += pos.x
                self.center_points_sum["y"] += pos.y

            print("Recording... Sample count: {}".format(self.sample_count))
        else:
            # Control phase
            if self.reference_center["x"] is None: 
                self.reference_center = {
                    "x": self.center_points_sum["x"] / (self.sample_count * 3),  # 3 keypoints
                    "y": self.center_points_sum["y"] / (self.sample_count * 3)
                }
                print("Reference center set to: {}".format(self.reference_center))
                
            current_center = {
                "x": sum(pos.x for pos in current_positions.values()) / 3,
                "y": sum(pos.y for pos in current_positions.values()) / 3
            }

           
            # movement = current_center["x"] - self.reference_center["x"]
            movement = self.reference_center["x"] - current_center["x"]

            print("Current X: {}, Reference X: {}, Movement: {}".format(current_center["x"], self.reference_center["x"], movement))  # Diagnostic print

            # Check if movement is within the deadzone
            if abs(movement) < self.deadzone_threshold:
                print("Robot is centered. No movement applied.")
                self.cmd_pub.publish(Twist())  # Send zero velocities
                return

            control_value = self.compute_pid(movement)
            print("Control Value after PID: ", control_value)

            twist = Twist()
            # Multiply the PID control value by the scaled value based on movement magnitude
            twist.angular.z = control_value * self.scale_twist_value(movement)

            if control_value < 0:
                print("Detected movement to the left. Sending command to move left.")
            elif control_value > 0:
                print("Detected movement to the right. Sending command to move right.")
                
            self.cmd_pub.publish(twist)

if __name__ == '__main__':
    try:
        time.sleep(11)
        controller = FaceControlJetbot()
        rospy.spin()
    except rospy.ROSInterruptException:
        pass

```
3. Build the package
    
    ```bash
        cd ~/MorBot/morbot_ros/morbot_ws
        catkin_make
        source devel/setup.bash
    ```

#### Explanation of the Node:

* Initialization:
    - Define PID controller parameters to calculate how much the robot should adjust its orientation.
    - Define a deadzone threshold to prevent the robot from moving when it is already centered.
    - Initialize variables to store reference face positions and collect samples for 5 seconds at the start.

* Callback:
    - Extract the keypoints of interest (nose, left eye, right eye) from the PoseNet output.
    - If none of the keypoints are detected, stop the robot.
    - If in the recording phase, gather samples to calculate the reference center point.
    - If in the control phase, calculate the movement required to center the robot, and apply PID control to calculate the angular velocity to send to the robot.
    - Calculate the distance between each sample and the current position of the nose.
    - Command the Jetbot to move using the `/cmd_vel` topic.

### Create a LMITE FULL Demo Launch File

"Look Me In The Eyes" is a fun and interactive way to showcase the power of PoseNet and ROS in robot-human interaction. With this foundation, there are numerous directions for enhancements, including gesture-based controls, distance tracking, and multi-person interactions.

To facilitate this demo, we'll create a launch file that incorporates all necessary ROS nodes.

Start by creating a new launch file in the workshop scenario directory. This launch file will include the `camera_publisher`, `web_video_server`, `posenet`, `face_control`, and `jetbot_controller` nodes.

1. Create a new launch file inside the `launch` directory. For example, create a launch file named `LMITE_demo.launch`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/launch
    touch LMITE_demo.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch:

```bash
<launch>
    <!-- Argument for whether to include the jetbot_controller -->
    <arg name="with_controller" default="false"/>

    <!-- Start the camera_publisher node -->
    <node name="camera_publisher" pkg="camera_publish" type="camera_publisher.py" output="screen">
        <param name="camera_type" value="jetbot" /> <!-- "webcam" or "jetbot" -->
    </node>

    <!-- Start the web_video_server node -->
    <node name="web_video_server" pkg="web_video_server" type="web_video_server" output="screen" />

    <!-- Start the posenet node -->
    <node name="posenet_node" pkg="posenet" type="posenet_ros_node.py" output="screen" />
    
    <!-- Start the AI_driver node -->
    <node name="face_control" pkg="workshop" type="face_control.py" output="screen" />
     
    <!-- Start the jetbot_controller node if with_controller argument is true -->
    <group if="$(arg with_controller)">
        <node name="jetbot_controller" pkg="jetbot_control_node" type="jetbot_controller.py" output="screen" />
    </group>
</launch>

```
4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
    
```

* It's highly recommended to spend time fine-tuning the PID controller values. Manipulating these values will impact the responsiveness and stability of the robot's movements. By adjusting the proportional (P) gains, you can achieve the optimal balance for your specific scenario.

<b>By default</b>, this launch file does not activate the JetBot controller node. This means the robot won't physically move, but the cmd_vel topic will be published. This feature is particularly useful for fine-tuning and testing the system before physically running the robot.

* For fine-tuning and testing run : 

```bash
    roslaunch workshop LMITE_demo.launch with_controller:=false
```
* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/pose_estimations/overlay` to view the camera `pose_estimations`

* Check the published images info:

```bash
    rostopic echo /pose_estimations/info
```

* Check the `cmd_vel`

```bash
    rostopic echo /cmd_vel
```

After thoroughly testing and ensuring the system is ready for operation, you can enable the JetBot controller node to initiate physical movement. To do this, launch the system with the with_controller argument set to true:

6. Run the launch file using the roslaunch command:

```bash
roslaunch workshop LMITE_demo.launch with_controller:=true
```
* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/pose_estimations/overlay` to view the camera `pose_estimations`

- To stop the launch file, press `Ctrl+C` in the terminal where the launch file is running.
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.


<a name="tfinl"></a>
## Building "The Floor Is NOT Lava" Scenarios for Jetbot using PoseNet

### Introduction: 

The Floor Is NOT Lava" is an intriguing scenario in which a robot is required to navigate an environment by solely detecting and driving on the floor using semantic segmentation. In a twist from the popular children's game "The Floor Is Lava," instead of avoiding the floor, our robot must stay on it!

Using the power of the SegNet deep learning architecture, the robot distinguishes the floor from other elements in its environment, ensuring it remains on safe ground.

* Objective:

Navigate an environment while ensuring the robot stays solely on the floor.

* Operation:

1. Floor Detection:

    - The robot captures real-time visual data using its onboard camera.
    - SegNet processes this data, classifying pixels into different categories.
    - Pixels identified as "floor" are highlighted or masked, and a centroid of this floor area is calculated.

2. Navigation:

    - The robot aims to keep the floor's centroid at its center of vision, ensuring it remains on the floor.
    - If the centroid deviates from the center (indicating a potential turn in the floor path), the robot adjusts its direction to keep aligned.
    - Speed and steering decisions are made based on the floor's continuity and the distance to potential obstacles.

3. Safety Protocols:

    - If the floor disappears from view or is obstructed significantly, the robot stops to avoid potential pitfalls or "lava zones".
    - Additional sensors can be used to ensure collision avoidance and safety. 

### Prerequisites

- SegNet [ROS Node](Segnet-ROS)
- Jetbot Camera publishing [package](Jetbot-Camera-ROS)

1. create a New workshop Python file named `seg_floor_drive.py`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    touch seg_floor_drive.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/scripts
    chmod +x seg_floor_drive.py
```

2. <b>The ``seg_floor_drive.py``</b>

```python
#!/usr/bin/env python

import rospy
from sensor_msgs.msg import PointCloud
from std_msgs.msg import Int32MultiArray
from geometry_msgs.msg import Twist

# Initialize node and publisher
rospy.init_node('drive_based_on_floor')
cmd_vel_pub = rospy.Publisher("/cmd_vel", Twist, queue_size=10)

def size_callback(data):
    global image_width, image_height

    image_width, image_height = data.data

def point_cloud_callback(msg):
    # Image dimensions
    width = image_width
    height = image_height

    # Middle point (bottom center) of the image
    center_x = width / 2.0
    bottom_y = height

    # Extract the centroid's x and y coords
    centroid_x = msg.points[0].x
    centroid_y = msg.points[0].y
    safety_param = 80 #(in pixseles)

    # Calculate distance from the centroid to the bottom center of the image
    distance = ((centroid_x - center_x) ** 2 + (centroid_y - bottom_y) ** 2) ** 0.5
    print(distance)

    # Safety check: If the distance is below the safety parameter, stop the robot
    if distance < safety_param:
        twist_msg = Twist()
        cmd_vel_pub.publish(twist_msg)
        return  # Exit the callback

    # Determine speed proportional to the distance (you may want to add a scaling factor)
    speed_factor = distance * 0.002  # This gives a value between 0 and 1, assuming diagonal is max distance

    # Limit speed_factor between 0 and 1 (in case of any outliers)
    speed_factor = min(max(speed_factor, 0), 1)

    # Steering: Adjust the angular.z based on the difference between the centroid's x and the center_x
    steering_error = center_x - centroid_x  # Positive if centroid is to the left, negative if to the right
    steering_correction = steering_error / width  # Normalize by width
    steering_angle = 0.9 * steering_correction  # This doubles the effect. Adjust the multiplier as necessary.

    # Publish cmd_vel
    twist_msg = Twist()
    twist_msg.linear.x = speed_factor  # Modify this value with a multiplier if you want higher speeds
    twist_msg.angular.z = steering_angle  # Set the turning direction and magnitude
    cmd_vel_pub.publish(twist_msg)

rospy.Subscriber('/image_size', Int32MultiArray, size_callback)
rospy.Subscriber("/segnet_estimations/positions", PointCloud, point_cloud_callback)
rospy.spin()


```
3. Build the package
    
    ```bash
        cd ~/MorBot/morbot_ros/morbot_ws
        catkin_make
        source devel/setup.bash
    ```

#### Explanation of the Node:



### Create a TFINL FULL Demo Launch File

"The Floor Is NOT Lava" scenario demonstrates the capability of modern robotics combined with deep learning to adapt to game-like scenarios, showing potential for more complex navigational and decision-making tasks in dynamic environments. Whether in a fun setting or real-world applications, the fusion of semantic segmentation with robotics promises exciting possibilities for the future.

Start by creating a new launch file in the workshop scenario directory. This launch file will include the `camera_publisher`, `web_video_server`, `segnet`, `seg_floor_drive`, and `jetbot_controller` nodes.

1. Create a new launch file inside the `launch` directory. For example, create a launch file named `TFINL_demo.launch`:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/scenarios/workshop/launch
    touch TFINL_demo.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch:

```bash
<launch>
    <!-- Argument for whether to include the jetbot_controller -->
    <arg name="with_controller" default="false"/>

    <!-- Start the camera_publisher node -->
    <node name="camera_publisher" pkg="camera_publish" type="camera_publisher.py" output="screen">
        <param name="camera_type" value="jetbot" /> <!-- "webcam" or "jetbot" -->
    </node>

    <!-- Start the web_video_server node -->
    <node name="web_video_server" pkg="web_video_server" type="web_video_server" output="screen" />

    <!-- Start the segnet node -->
    <node name="segnet_node" pkg="segnet" type="segnet_ros_node.py" output="screen" />
    
    <!-- Start the TFINL node -->
    <node name="seg_drive" pkg="workshop" type="seg_floor_drive.py" output="screen" />
     
    <!-- Start the jetbot_controller node if with_controller argument is true -->
    <group if="$(arg with_controller)">
        <node name="jetbot_controller" pkg="jetbot_control_node" type="jetbot_controller.py" output="screen" />
    </group>
</launch>


```
4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
    
```


* It's highly recommended to spend time fine-tuning the PID controller values. Manipulating these values will impact the responsiveness and stability of the robot's movements. By adjusting the proportional (P) gains, you can achieve the optimal balance for your specific scenario.

<b>By default</b>, this launch file does not activate the JetBot controller node. This means the robot won't physically move, but the cmd_vel topic will be published. This feature is particularly useful for fine-tuning and testing the system before physically running the robot.

* For fine-tuning and testing run : 

```bash
    roslaunch workshop TFINL_demo.launch with_controller:=false
```

* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/segnet_estimations/overlay` to view the camera `segnet_estimations`

* Check the published info:

```bash
    rostopic echo /segnet_estimations/positions
```

* Check the `cmd_vel`

```bash
    rostopic echo /cmd_vel
```

After thoroughly testing and ensuring the system is ready for operation, you can enable the JetBot controller node to initiate physical movement. To do this, launch the system with the with_controller argument set to true:

6. Run the launch file using the roslaunch command:

```bash
roslaunch workshop TFINL_demo.launch with_controller:=true
```
* Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/segnet_estimations/overlay` to view the camera `segnet_estimations`

- To stop the launch file, press `Ctrl+C` in the terminal where the launch file is running.
    > Caution!!!! JetBot will physically move , make sure it has enough space to move around.

## SUN RGB-D : 
The SUN RGB-D dataset provides segmentation ground-truth for many indoor objects and scenes commonly found in office spaces and homes.

The dataset contains 10,335 RGB-D images, where each image is annotated with:

<a href="segmentation-sun-legend.jpg"><img src="images/segmentation-sun-legend.jpg" width="25%" height="auto"></a>



