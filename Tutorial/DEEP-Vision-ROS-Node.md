In this tutorial, we are going to create a ROS node that captures images from a Jetbot camera and publishes them to a ROS topic. We'll then use a web server to visualize the published camera images in a web browser. Lastly, we'll use a YOLO3 model to detect objects in these images and publish the results.


## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Creating camera publish node](#camera_publish)
3. [Installing the Web Video Server](#Web_Video_Server)
4. [Create a New Launch File](#Launch)

## Create a New ROS Package for JetBot Control Node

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

1. Create a new package named `camera_publisher` inside your workspace directory (`~/MorBot/morbot_ros/morbot_ws/src`):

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
#!/usr/bin/env python3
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

    # Initialize CvBridge
    bridge = CvBridge()

    # Open the camera
    cap = cv2.VideoCapture(gstreamer_pipeline(flip_method=0), cv2.CAP_GSTREAMER)  # replace 0 with the index of the camera

    rate = rospy.Rate(10)  # 10 Hz
    while not rospy.is_shutdown():
        # Capture frame-by-frame
        ret, frame = cap.read()

        # Convert the image to a ROS Image message
        try:
            msg = bridge.cv2_to_imgmsg(frame, "bgr8")
        except CvBridgeError as e:
            print(e)
        else:
            pub.publish(msg)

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
```

6. Run the node:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    source devel/setup.bash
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

This launch file launches the `camera_publisher.py` node and the `web_video_server` node.

```xml
<launch>
  <!-- Start the web_video_server -->
  <node name="web_video_server" pkg="web_video_server" type="web_video_server" output="screen"  args="8080"/>

  <!-- Start the camera publisher -->
  <node name="camera_publisher" pkg="camera_publish" type="camera_publisher.py" output="screen" />
</launch>

```

4. Run the launch file:

```bash
    cd ~/MorBot/morbot_ros/morbot_ws
    source devel/setup.bash
    roslaunch camera_publish camera_publisher.launch
```

5. Open a web browser and navigate to `http://<jetbot_ip_address>:8080/stream?topic=/camera/image_raw` to view the camera images.

6. Check the published images:

```bash
    rostopic echo /camera/image_raw
```

## Next: DEEP

Implementing the YOLO3 Object Detection

At this point, you can view the published camera images in a web browser by navigating to the appropriate URL provided by the web video server.

Next, we'll integrate a YOLO3 model for object detection. The YOLO3 model will process the camera images, detect objects in these images, and publish the detection results to a new ROS topic. Note that the specific implementation details will depend on the actual YOLO3 code that you'll be using. However, the general steps will involve modifying the camera_publisher.py script to include the YOLO3 model and creating a new ROS publisher for the detection results.








