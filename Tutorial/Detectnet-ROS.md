In this tutorial, we are going to create a ROS package for object detection using DetectNet and SSD MobileNet V2. 


## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Install necessary packages](#Install-packages)
3. [Creating detectnet node](#detectnet)
4. [Create a New Launch File](#Launch)

<a name="Prerequisites"></a>
### Prerequisites

- JetBot environment set up [Jetson Nano and Linux Setup](2.%20Jetson-Nano-Linux-Setup)
- ROS environment set up on your jetson , IF not Check out [HowTo ROS](3.%20ros)
- Basic knowledge of ROS concepts, such as nodes, topics, and messages ,IF not Check out [ROS 101](Ros-101)
- Basic knowledge of  Publisher and Subscriber in Python for ROS ,IF not Check out [ROS PubSubPy](PubSubPy)
- Basic knowledge of Creating new [Packages in ROS](Creating-New-Packages-in-ROS)
- Jetbot Camera publishing [package](Jetbot-Camera-ROS)
- Basic knowledge of Python programming language 


<a name="Install-packages"></a>

### Install necessary packages

These ROS nodes use the DNN objects from the jetson-inference project (aka Hello AI World).

To build and install jetson-inference, see this page or run the commands below:

```bash
sudo apt-get install ros-melodic-image-transport ros-melodic-vision-msgs
```

and : 

```bash
    cd ~
    sudo apt-get install git cmake
    git clone --recursive --depth=1 https://github.com/dusty-nv/jetson-inference
    cd jetson-inference
    mkdir build
    cd build
    cmake ../
    make -j$(nproc)
    sudo make install
    sudo ldconfig
```

<a name="detectnet"></a>

### Creating detectnet node

1. Create a new package named `detectnet` inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src
    catkin_create_pkg detectnet rospy sensor_msgs vision_msgs std_msgs geometry_msgs
```

2. Create a new directory named `scripts` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/detectnet`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/detectnet
    mkdir scripts 
```

3. Create a new source file inside the `scripts` directory. For example, create a Python file named `detectnet_ros_node.py`:

```bash
    cd scripts
    touch detectnet_ros_node.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/detectnet/scripts
    chmod +x detectnet_ros_node.py
```

4. <b> The ``detectnet_ros_node.py``</b>

This script uses the `detectNet` class from the jetson-inference library to perform object detection on images received from the `/camera/image_raw` ROS topic. The detected objects are published to the `/detections/info` `Detection2DArray` ROS topic and `/detections/overlay` `Image` ROS topic.

This Python script for object detection using the SSD MobileNet V2 model.

```python

#!/usr/bin/env python

import sys
import rospy
import cv2
import argparse
from cv_bridge import CvBridge, CvBridgeError
from sensor_msgs.msg import Image
from vision_msgs.msg import Detection2DArray
from std_msgs.msg import Int32MultiArray

from jetson_inference import detectNet 
from jetson_utils import videoSource, videoOutput, Log
import jetson.utils

from vision_msgs.msg import Detection2DArray, Detection2D, BoundingBox2D, ObjectHypothesisWithPose
from geometry_msgs.msg import Pose2D, Vector3
import std_msgs.msg
from cv_bridge import CvBridge, CvBridgeError
import cv2
import numpy as np
from geometry_msgs.msg import Vector3

bridge = CvBridge()

# ROS node initialization
rospy.init_node('object_detection_node', anonymous=True)

# ROS publishers
pub_overlay = rospy.Publisher("/detections/overlay", Image, queue_size=1)
pub_detections = rospy.Publisher("/detections/info", Detection2DArray, queue_size=1)
size_pub = rospy.Publisher('/image_size', Int32MultiArray, queue_size=10)


# CvBridge instance
bridge = CvBridge()

# load the object detection network
net = detectNet("ssd-mobilenet-v2", threshold=0.75)

def image_callback(msg):
    global net

    try:
        # Convert your sensor_msgs/Image message to OpenCV2
        cv2_img = bridge.imgmsg_to_cv2(msg, "bgr8")
        height, width, channels = cv2_img.shape
    except CvBridgeError as e:
        print(e)
        return

    # Convert to RGBA (required by jetson.utils)
    cv2_img = cv2.cvtColor(cv2_img, cv2.COLOR_BGR2RGBA)
    
    # Convert the image to CUDA format
    cuda_img = jetson.utils.cudaFromNumpy(cv2_img)
    
    # Perform the detection
    detections = net.Detect(cuda_img, overlay="box,labels,conf")

    # Convert CUDA image to numpy array
    numpy_img = jetson.utils.cudaToNumpy(cuda_img)

    # render the image and convert it to ROS Image message
    # Convert numpy array to ROS Image message
    overlay_img_msg = CvBridge().cv2_to_imgmsg(numpy_img, encoding="rgba8")

    # convert detections to Detection2DArray message
    detection_msg = convert_detections_to_msg(detections)

    size_msg = Int32MultiArray()
    size_msg.data = [width, height]

    # publish the images and detections
    pub_overlay.publish(overlay_img_msg)
    pub_detections.publish(detection_msg)
    size_pub.publish(size_msg)

def convert_detections_to_msg(detections):
    detection_array_msg = Detection2DArray()
    detection_array_msg.header.stamp = rospy.Time.now()

    filter_id = rospy.get_param('~class_id', None)

    for detection in detections:
        if filter_id is not None and detection.ClassID != filter_id:
            continue

        detection_msg = Detection2D()

        bbox = BoundingBox2D()
        bbox.center.x = detection.Center[0]
        bbox.center.y = detection.Center[1]
        bbox.size_x = detection.Width
        bbox.size_y = detection.Height
        
        detection_msg.bbox = bbox

        # Including class id and confidence
        obj_hypothesis = ObjectHypothesisWithPose()
        obj_hypothesis.id = detection.ClassID
        obj_hypothesis.score = detection.Confidence

        detection_msg.results.append(obj_hypothesis)

        detection_array_msg.detections.append(detection_msg)

    return detection_array_msg


def main(args):
    # ROS subscriber
    rospy.Subscriber("/camera/image_raw", Image, image_callback)

    try:
        rospy.spin()
    except KeyboardInterrupt:
        print("Shutting down ROS object detection module")

if __name__ == '__main__':
    main(sys.argv)


```

5. Build the package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
```

6. Run the node:

<b> make sure camera_publisher is runing </b>
IF not : 

```bash
roslaunch camera_publish camera_publisher.launch
```
And : 

```bash
    rosrun detectnet detectnet_ros_node.py
```
3. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections/overlay` to view the camera `detections`

4. Check the published images:

```bash
    rostopic echo /detections/info
```

<a name="Launch"></a>

### Create a New Launch File

1. Create a new directory named `launch` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/detectnet`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/detectnet
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `detectnet_ros.launch`:

```bash
    cd launch
    touch detectnet_ros.launch
```

3. <b> The ``detectnet_ros.launch``</b>
* This file will be used to run all nodes needed for detection and classification of objects in an
image stream. It will also run the web_video_server node to stream the camera images to a web browser.

* See class_id list at the bottom

```xml
<launch>
  <!-- Start the camera publisher -->
  <include file="$(find camera_publish)/launch/camera_publisher.launch" />

  <!-- Start the object detection node -->
  <node name="object_detection_node" pkg="detectnet" type="detectnet_ros_node.py" output="screen">
    <param name="class_id" value="" />
  </node>

</launch>

```

4. Run the launch file:

```bash
    roslaunch detectnet detectnet_ros.launch
```

5. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections/overlay` to view the camera `detections`

6. Check the published images:

```bash
    rostopic echo /detections/info
```

That's it! You have created a ROS package for object detection using DetectNet and SSD MobileNet V2. The package subscribes to a camera topic, performs object detection, and publishes the detections and an image with bounding boxes. 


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







