In this tutorial, we are going to create a ROS node that captures images from a Jetbot camera and publishes them to a ROS topic. We'll then use a web server to visualize the published camera images in a web browser. Lastly, we'll use a YOLO3 model to detect objects in these images and publish the results.


## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Creating camera publish node](#camera_publish)
3. [Installing the Web Video Server](#Web_Video_Server)
4. [Create a New Launch File](#Launch)
5. [Yolov3 with Pytorch and ROS](#yolov3_pytorch_ros)

## Create a New ROS Package for Camera publishing Node

<a name="Prerequisites"></a>
### Prerequisites

- JetBot environment set up [Jetson Nano and Linux Setup](2.%20Jetson-Nano-Linux-Setup)
- ROS environment set up on your jetson , IF not Check out [HowTo ROS](3.%20ros)
- Basic knowledge of ROS concepts, such as nodes, topics, and messages ,IF not Check out [ROS 101](Ros-101)
- Basic knowledge of  Publisher and Subscriber in Python for ROS ,IF not Check out [ROS PubSubPy](PubSubPy)
- Basic knowledge of Creating new [Packages in ROS](Creating-New-Packages-in-ROS)  
- Basic knowledge of Python programming language 


<a name="camera_publish"></a>
### Creating camera publish node

* install cv bridge :

```bash
sudo apt-get install ros-melodic-cv-bridge
```

1. Create a new package named `camera_publish` inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src
    catkin_create_pkg camera_publish rospy sensor_msgs
```

2. Create a new directory named `scripts` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/camera_publish`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/camera_publish
    mkdir scripts 
```

3. Create a new source file inside the `scripts` directory. For example, create a Python file named `camera_publisher.py`:

```bash
    cd scripts
    touch camera_publisher.py
```

Make the script executable:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/camera_publish/scripts
    chmod +x camera_publisher.py
```

4. <b> The ``camera_publisher.py``</b>

This script captures images from a Jetbot camera using the `gstreamer_pipeline` function and publishes these `images` to the `/camera/image_raw` ROS topic.

```python
#!/usr/bin/env python
import rospy
from sensor_msgs.msg import Image
from cv_bridge import CvBridge, CvBridgeError
import cv2

# GStreamer Pipeline function to open the camera
def gstreamer_pipeline(
    sensor_id=0,
    capture_width=1920,
    capture_height=1080,
    display_width=960,
    display_height=540,
    framerate=30,
    flip_method=0,
):
    return (
        "nvarguscamerasrc sensor-id=%d ! "
        "video/x-raw(memory:NVMM), width=(int)%d, height=(int)%d, framerate=(fraction)%d/1 ! "
        "nvvidconv flip-method=%d ! "
        "video/x-raw, width=(int)%d, height=(int)%d, format=(string)BGRx ! "
        "videoconvert ! "
        "video/x-raw, format=(string)BGR ! appsink"
        % (
            sensor_id,
            capture_width,
            capture_height,
            framerate,
            flip_method,
            display_width,
            display_height,
        )
    )

def capture_and_publish():
    # Create a publisher
    pub = rospy.Publisher('/camera/image_raw', Image, queue_size=1)

    # Initialize the node
    rospy.init_node('camera_publisher', anonymous=True)

    # Get the camera type from parameter server
    camera_type = rospy.get_param('~camera_type', 'webcam')

    # Initialize CvBridge
    bridge = CvBridge()

    # Open the camera based on the camera_type parameter
    if camera_type == 'jetbot':
        cap = cv2.VideoCapture(gstreamer_pipeline(flip_method=0), cv2.CAP_GSTREAMER)
    elif camera_type == 'webcam':
        cap = cv2.VideoCapture(1) # Change '1' as necessary to match your system's camera index
    else:
        rospy.logerr('Invalid camera_type. Please use either "jetbot" or "webcam".')
        return

    rate = rospy.Rate(50)  # 50 Hz
    while not rospy.is_shutdown():
        # Capture frame-by-frame
        ret, frame = cap.read()

        # Check if a valid frame was returned
        if ret:
            # Convert the image to a ROS Image message
            try:
                msg = bridge.cv2_to_imgmsg(frame, "bgr8")
            except CvBridgeError as e:
                print(e)
            else:
                pub.publish(msg)
        else:
            print("Failed to capture frame")

        rate.sleep()

    # When everything is done, release the capture
    cap.release()
    cv2.destroyAllWindows()

if __name__ == '__main__':
    try:
        capture_and_publish()
    except rospy.ROSInterruptException:
        pass

```
5. Build the package:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    catkin_make
    source devel/setup.bash
```

6. Set the camera based on the camera_type parameter and Run the node:

* `jetbot` OR `webcam`

```bash
    rosparam set /camera_publisher/camera_type 'camera_type_value' 
    rosrun camera_publish camera_publisher.py
```

7. Check the published images:

```bash
    rostopic echo /camera/image_raw
```

<a name="Web_Video_Server"></a>
### Installing the Web Video Server

Next, we'll install the web_video_server package, which allows us to view ROS topics in a web browser.

1. Install the web video server:

```bash
sudo apt-get install ros-melodic-web-video-server
```

2. Run the web video server:

* Launch a new terminal

```bash
roscore
```
* Launch a new terminal

```bash
rosrun web_video_server web_video_server
```

3. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/camera/image_raw` to view the camera images.

<a name="Launch"></a>

### Create a New Launch File

1. Create a new directory named `launch` inside your package directory (`~/MorBot/morbot_ros/morbot_ws/src/camera_publish`):

```bash
    cd ~/MorBot/morbot_ros/morbot_ws/src/camera_publish
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `camera_publisher.launch`:

```bash
    cd launch
    touch camera_publisher.launch
```

3. <b> The ``camera_publisher.launch``</b>

This launch file launches the `camera_publisher.py` node and the `web_video_server` node and Set the camera based on the `camera_type` parameter .

* `jetbot` OR `webcam`

```xml
<launch>
  <node name="camera_publisher" pkg="camera_publish" type="camera_publisher.py" output="screen">
    <param name="camera_type" value="jetbot" /> <!-- or "jetbot" -->
  </node>

  <!-- Start the web_video_server -->
  <node name="web_video_server" pkg="web_video_server" type="web_video_server" output="screen" />
</launch>

```

4. Run the launch file:

```bash
    roslaunch camera_publish camera_publisher.launch
```

5. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/camera/image_raw` to view the camera images.

6. Check the published images:

```bash
    rostopic echo /camera/image_raw
```

<a name="yolov3_pytorch_ros"></a>
# Yolov3 with Pytorch and ROS

Implementing the `YOLO3` Object Detection

At this point, you can view the published camera images in a web browser by navigating to the appropriate URL provided by the web video server.

Next, we'll integrate a YOLO3 model for object detection. The YOLO3 model will process the camera images, detect objects in these images, and publish the detection results to a new ROS topic `detections_image_topic`. Note that the specific implementation details will depend on the actual YOLO3 code that you'll be using. However, the general steps will involve modifying the `camera_publisher.py` script to include the YOLO3 model and creating a new ROS publisher for the detection results.

based on https://github.com/vvasilo/yolov3_pytorch_ros with Modifications to work with opencv and python3.6 on ros melodic ubuntu 18.04 
This package provides a ROS wrapper for [YOLOv3](https://pjreddie.com/darknet/yolo)


## Prerequisites

TODO
git ~/MorBot/morbot_ros/morbot_ws/src/yolov3_pytorch_ros)

use the python standard `requirements.txt` file to install the dependencies as well. Navigate to the package folder and run:

```bash
cd ~/MorBot/morbot_ros/morbot_ws/src/yolov3_pytorch_ros
python3.6 -m pip install -r requirements.txt
```

## Installation

Aftre making sure the required dependencies are installed following the instructions above, navigate to your catkin workspace and run:

```bash
cd ~/MorBot/morbot_ros/morbot_ws/src/yolov3_pytorch_ros/src/yolov3_pytorch_ros
sudo chmod 777 detector.py
cd ~/MorBot/morbot_ros/morbot_ws
find ~/MorBot/morbot_ros/morbot_ws/src/yolov3_pytorch_ros/msg -name '._*' -type f -delete
catkin_make 
source devel/setup.bash
```

## Basic Usage

1. First, make sure to put your weights in the [models](models) folder. This should automatically be done for the default configuration during the compilation process, however if you'd like to use your own make sure that they exist before you use them. For the **training process** in order to use custom objects, please refer to the original [YOLO page](https://pjreddie.com/darknet/yolo/).

By default during the build the following pre-trained weights are downloaded:

```bash
# download yolov3.weights
wget http://pjreddie.com/media/files/yolov3.weights
# dowload yolov3-tiny.weights
wget http://pjreddie.com/media/files/yolov3-tiny.weights
```

2. The default settings (using `yolov3.weights`) in the `launch/detector.launch` file should work, all you should have to do is change the image topic you would like to subscribe to:

<b> make sure camera_publisher is runing </b>
IF not : 

```bash
roslaunch camera_publish camera_publisher.launch
```
AND run : 

```bash
roslaunch yolov3_pytorch_ros detector.launch image_topic:=/your/image/topic
```
* in our case : /camera/image_raw

3. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/detections_image_topic` to view the camera `detections`

You can also try out the `yolov3-tiny.weights` by simply passing in different arguments at launch. This is the recommended usage on a CPU for dramatically increased framerate with slightly reduced performance:

```bash
roslaunch yolov3_pytorch_ros detector.launch image_topic:=/your/image/topic config_name:=yolov3-tiny.cfg weights_name:=yolov3-tiny.weights confidence:=0.1
```

The `confidence` argument can be adjusted to set a threshold for detected objects to be ignored.

Alternatively you can modify the parameters in the [launch file](launch/detector.launch), recompile and launch it that way so that no arguments need to be passed at runtime.

### Node parameters

* **`image_topic`** (string)

    Subscribed camera topic.

* **`weights_name`** (string)

    Weights to be used from the `models`folder.

* **`config_name`** (string)

    The name of the configuration file in the `config` folder. Use `yolov3.cfg` for YOLOv3, `yolov3-tiny.cfg` for tiny YOLOv3, and `yolov3-voc.cfg` for YOLOv3-VOC.

* **`classes_name`** (string)

    The name of the file for the detected classes in the `classes` folder. Use `coco.names` for COCO, and `voc.names` for VOC.

* **`publish_image`** (bool)

    Set to true to get the camera image along with the detected bounding boxes, or false otherwise.

* **`detected_objects_topic`** (string)

    Published topic with the detected bounding boxes.

* **`detections_image_topic`** (string)

    Published topic with the detected bounding boxes on top of the image.

* **`confidence`** (float)

    Confidence threshold for detected objects.

### Subscribed topics

* **`image_topic`** (sensor_msgs::Image)

    Subscribed camera topic.

### Published topics    

* **`detected_objects_topic`** (yolov3_pytorch_ros::BoundingBoxes)

    Published topic with the detected bounding boxes.

* **`detections_image_topic`** (sensor_msgs::Image)

    Published topic with the detected bounding boxes on top of the image (only published if `publish_image` is set to true).

## Citing

The YOLO methods used in this software are described in the paper: [You Only Look Once: Unified, Real-Time Object Detection](https://arxiv.org/abs/1506.02640).

If you are using this package, please add the following citation to your publication:

    @misc{vasilopoulos_pavlakos_yolov3ros_2019,
      author = {Vasileios Vasilopoulos and Georgios Pavlakos},
      title = {{yolov3_pytorch_ros}: Object Detection for {ROS} using {PyTorch}},
      howpublished = {\url{https://github.com/vvasilo/yolov3_pytorch_ros}},
      year = {2019},
    }








