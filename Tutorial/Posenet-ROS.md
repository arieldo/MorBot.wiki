In this tutorial, we are going to create a ROS package for incorporate body pose estimation using the poseNet model from jetson_inference

## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Creating posenet node](#posenet)
3. [Create a New Launch File](#Launch)

<a name="Prerequisites"></a>
### Prerequisites

- JetBot environment set up [Jetson Nano and Linux Setup](2.%20Jetson-Nano-Linux-Setup)
- ROS environment set up on your jetson , IF not Check out [HowTo ROS](3.%20ros)
- Basic knowledge of ROS concepts, such as nodes, topics, and messages ,IF not Check out [ROS 101](Ros-101)
- Basic knowledge of  Publisher and Subscriber in Python for ROS ,IF not Check out [ROS PubSubPy](PubSubPy)
- Basic knowledge of Creating new [Packages in ROS](Creating-New-Packages-in-ROS)
- Jetbot Camera publishing [package](Jetbot-Camera-ROS)
- Basic knowledge of Python programming language 


<a name="posenet"></a>

### Creating Posenet node

1. Create a new package named `posenet` inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src
    catkin_create_pkg posenet rospy sensor_msgs vision_msgs std_msgs geometry_msgs message_generation
```

2. Create a new directory named `scripts` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/posenet`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/posenet
    mkdir scripts 
```

3. Create a new source file inside the `scripts` directory. For example, create a Python file named `posenet_ros_node.py`:

```bash
    cd scripts
    touch posenet_ros_node.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/posenet/scripts
    chmod +x posenet_ros_node.py
```

4. <b> The ``posenet_ros_node.py``</b>

```python
#!/usr/bin/env python

import sys
import rospy
import cv2

import jetson.utils
from jetson_utils import videoSource, videoOutput, Log
from jetson_inference import poseNet

from cv_bridge import CvBridge , CvBridgeError
from sensor_msgs.msg import Image
from posenet.msg import Pose2DArray   # Import the custom message type
from geometry_msgs.msg import Point


bridge = CvBridge()
rospy.init_node('pose_estimation_node', anonymous=True)
pub_overlay = rospy.Publisher("/detections/overlay", Image, queue_size=1)
pub_poses = rospy.Publisher("/pose_estimations", Pose2DArray, queue_size=1)  # Publish custom message

net = poseNet("resnet18-body", threshold=0.40)

def image_callback(msg):
    global net

    try:
        cv2_img = bridge.imgmsg_to_cv2(msg, "bgr8")
    except CvBridgeError as e:
        print(e)
        return

    cv2_img = cv2.cvtColor(cv2_img, cv2.COLOR_BGR2RGBA)
    cuda_img = jetson.utils.cudaFromNumpy(cv2_img)
    
    detections = net.Process(cuda_img, overlay="links,keypoints")
    numpy_img = jetson.utils.cudaToNumpy(cuda_img)
    overlay_img_msg = bridge.cv2_to_imgmsg(numpy_img, encoding="rgba8")

    pose_msg = convert_detections_to_pose_msg(detections)  # Convert detections to pose message

    pub_overlay.publish(overlay_img_msg)
    pub_poses.publish(pose_msg)  # Publish the custom message

def convert_detections_to_pose_msg(detections):
    pose_array_msg = Pose2DArray()

    for detection in detections:
        for keypoint, name in zip(detection.Keypoints, ["nose", "left_eye", "right_eye", "left_ear", "right_ear", "left_shoulder", "right_shoulder", "left_elbow", "right_elbow", "left_wrist", "right_wrist", "left_hip", "right_hip", "left_knee", "right_knee", "left_ankle", "right_ankle"]):  # Assuming these are the keypoints you have, modify as needed
            pt = Point(x=keypoint.x, y=keypoint.y, z=0)  # z is set to 0 since it's a 2D keypoint
            pose_array_msg.keypoints.append(pt)
            pose_array_msg.keypoint_names.append(name)

    return pose_array_msg

def main(args):
    rospy.Subscriber("/camera/image_raw", Image, image_callback)
    try:
        rospy.spin()
    except KeyboardInterrupt:
        print("Shutting down ROS pose estimation module")

if __name__ == '__main__':
    main(sys.argv)

```
5. Define the Custom Message Type:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/posenet
    mkdir msg
    cd msg
    touch Pose2DArray.msg
```

6. <b> The ``Pose2DArray.msg``</b>

```xml
# Pose2DArray.msg

geometry_msgs/Point[] keypoints  # Array of 2D keypoints
string[] keypoint_names          # Names of the keypoints (like "elbow", "knee", etc.)
```

7. Configuring `CMakeLists.txt` for Custom ROS Messages : 

To properly integrate custom messages into your ROS package, certain configurations in the `CMakeLists.txt` file are essential. This ensures that your message files are recognized and correctly processed during the build process.

Follow these streamlined steps to ensure your custom messages are seamlessly integrated into your ROS package:

    1. Open the Configuration File:
        * Open the `CMakeLists.txt` file in your package directory (`~/MorBot/morbot_ros/morbot_ws/src/posenet`):

        Launch your preferred text editor and open the CMakeLists.txt file from your ROS package directory.
    
    2. Locate Message Declarations:

        Scroll or search for the section that resembles:

        ```cmake
        ## Generate messages in the 'msg' folder
        # add_message_files(
        #   FILES
        #   Message1.msg
        #   Message2.msg
        # )
        ```

        3. Declare Your Custom Message:

        * Uncomment the `add_message_files()` function and add your custom message file to the list of messages to be generated. For example, if your custom message file is named `Pose2DArray.msg`, the section should resemble:

        ```cmake
        ## Generate messages in the 'msg' folder
        add_message_files(
        FILES
        Pose2DArray.msg
        )
        ```
        4. Find Message Dependencies Section:
        
        * Continue scrolling or search for a section similar to:

        ```cmake
        ## Generate added messages and services with any dependencies listed here
        # generate_messages(
        #   DEPENDENCIES
        #   geometry_msgs#   sensor_msgs#   std_msgs#   vision_msgs
        # )
        ```

        5. Specify Message Dependencies:

        * Uncomment the `generate_messages()` function and add your message dependencies to the list. For example, if your custom message file depends on the `geometry_msgs`, `sensor_msgs`, `std_msgs`, and `vision_msgs` packages, the section should resemble:

        ```cmake
        generate_messages(
        DEPENDENCIES
        geometry_msgs sensor_msgs std_msgs vision_msgs
        )
        ```

* By following these steps, you ensure that your custom message Pose2DArray.msg and its dependencies will be recognized and processed correctly during the ROS package build.

8. Configuring `package.xml` for Custom ROS Messages : 

    1. Open the Configuration File:
        * Open the `package.xml` file in your package directory (`~/MorBot/morbot_ros/morbot_ws/src/posenet`):

        Launch your preferred text editor and open the package.xml file from your ROS package directory.
    
    2. Locate Message Declarations:

        Scroll or search for the section that resembles:

          ```xml
        <build_depend>message_generation</build_depend>
        <exec_depend>message_runtime</exec_depend>
          ```
    3. Uncomment the above section and modify it to include your custom message, like so: 

        ```xml
<?xml version="1.0"?>
<package format="2">
  <name>detectnet</name>
  <version>0.0.0</version>
  <description>The detectnet package</description>

  <!-- One maintainer tag required, multiple allowed, one person per tag -->
  <!-- Example:  -->
  <!-- <maintainer email="jane.doe@example.com">Jane Doe</maintainer> -->
  <maintainer email="jetbot@todo.todo">jetbot</maintainer>


  <!-- One license tag required, multiple allowed, one license per tag -->
  <!-- Commonly used license strings: -->
  <!--   BSD, MIT, Boost Software License, GPLv2, GPLv3, LGPLv2.1, LGPLv3 -->
  <license>TODO</license>


  <!-- Url tags are optional, but multiple are allowed, one per tag -->
  <!-- Optional attribute type can be: website, bugtracker, or repository -->
  <!-- Example: -->
  <!-- <url type="website">http://wiki.ros.org/detectnet</url> -->


  <!-- Author tags are optional, multiple are allowed, one per tag -->
  <!-- Authors do not have to be maintainers, but could be -->
  <!-- Example: -->
  <!-- <author email="jane.doe@example.com">Jane Doe</author> -->


  <!-- The *depend tags are used to specify dependencies -->
  <!-- Dependencies can be catkin packages or system dependencies -->
  <!-- Examples: -->
  <!-- Use depend as a shortcut for packages that are both build and exec dependencies -->
  <!--   <depend>roscpp</depend> -->
  <!--   Note that this is equivalent to the following: -->
  <!--   <build_depend>roscpp</build_depend> -->
  <!--   <exec_depend>roscpp</exec_depend> -->
  <!-- Use build_depend for packages you need at compile time: -->
<build_depend>message_generation</build_depend>
  <!-- Use build_export_depend for packages you need in order to build against this package: -->
  <!--   <build_export_depend>message_generation</build_export_depend> -->
  <!-- Use buildtool_depend for build tool packages: -->
  <!--   <buildtool_depend>catkin</buildtool_depend> -->
  <!-- Use exec_depend for packages you need at runtime: -->
<exec_depend>message_runtime</exec_depend>
  <!-- Use test_depend for packages you need only for testing: -->
  <!--   <test_depend>gtest</test_depend> -->
  <!-- Use doc_depend for packages you need only for building documentation: -->
  <!--   <doc_depend>doxygen</doc_depend> -->
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>geometry_msgs</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>sensor_msgs</build_depend>
  <build_depend>std_msgs</build_depend>
  <build_depend>vision_msgs</build_depend>
  <build_export_depend>geometry_msgs</build_export_depend>
  <build_export_depend>rospy</build_export_depend>
  <build_export_depend>sensor_msgs</build_export_depend>
  <build_export_depend>std_msgs</build_export_depend>
  <build_export_depend>vision_msgs</build_export_depend>
  <exec_depend>geometry_msgs</exec_depend>
  <exec_depend>rospy</exec_depend>
  <exec_depend>sensor_msgs</exec_depend>
  <exec_depend>std_msgs</exec_depend>
  <exec_depend>vision_msgs</exec_depend>


  <!-- The export tag contains other, unspecified, tags -->
  <export>
    <!-- Other tools can request additional information be placed here -->

  </export>
</package>
```

* Build the package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
```

<a name="Launch"></a>

### Create a New Launch File

1. Create a new directory named `launch` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/posenet`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/posenet
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `posenet_ros.launch`:

```bash
    cd launch
    touch posenet_ros.launch
```

3. <b> The ``posenet_ros.launch``</b>
* This file will be used to run all nodes needed for detection and classification of objects in an
image stream. It will also run the web_video_server node to stream the camera images to a web browser.

* See class_id list at the bottom

```xml
<launch>
  <!-- Start the camera publisher -->
  <include file="$(find camera_publish)/launch/camera_publisher.launch" />

  <!-- Start the object detection node -->
  <node name="object_detection_node" pkg="posenet" type="posenet_ros_node.py" output="screen">
    <param name="class_id" value="" />
  </node>

</launch>

```

4. Run the launch file:

```bash
    roslaunch posenet posenet_ros.launch
```

5. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections/overlay` to view the camera `detections`

6. Check the published images:

```bash
    rostopic echo /detections/info
```

That's it! You have created a ROS package for object detection using poseNet and SSD MobileNet V2. The package subscribes to a camera topic, performs object detection, and publishes the detections and an image with bounding boxes. 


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







