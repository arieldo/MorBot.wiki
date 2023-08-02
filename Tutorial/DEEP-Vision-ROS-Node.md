In this tutorial, we are going to use a ROS node for YOLO3 model to detect objects in these images and publish the results.

<b>Working good on jetson xavier and up and nvidia RTX GPU 20xx and up desktop</b>

<b>Will work on jetson nano BUT with very (very) LOW performance!!</b>

* IF you use jetson nano it's better to use [Detectnet for ROS](Detectnet-ROS) 

## Table of Contents

1. [Prerequisites](#Prerequisites)
2. [Yolov3 with Pytorch and ROS](#yolov3_pytorch_ros)

## Create a New ROS Package for Camera publishing Node

<a name="Prerequisites"></a>
### Prerequisites

- JetBot environment set up [Jetson Nano and Linux Setup](2.%20Jetson-Nano-Linux-Setup)
- ROS environment set up on your jetson , IF not Check out [HowTo ROS](3.%20ros)
- Basic knowledge of ROS concepts, such as nodes, topics, and messages ,IF not Check out [ROS 101](Ros-101)
- Basic knowledge of  Publisher and Subscriber in Python for ROS ,IF not Check out [ROS PubSubPy](PubSubPy)
- Basic knowledge of Creating new [Packages in ROS](Creating-New-Packages-in-ROS)  
- Basic knowledge of Python programming language 

<a name="yolov3_pytorch_ros"></a>
# Yolov3 with Pytorch and ROS

Implementing the `YOLO3` Object Detection

At this point, you can view the published camera images in a web browser by navigating to the appropriate URL provided by the web video server.

Next, we'll integrate a YOLO3 model for object detection. The YOLO3 model will process the camera images, detect objects in these images, and publish the detection results to a new ROS topic `detections_image_topic`. Note that the specific implementation details will depend on the actual YOLO3 code that you'll be using. However, the general steps will involve modifying the `camera_publisher.py` script to include the YOLO3 model and creating a new ROS publisher for the detection results.

based on https://github.com/vvasilo/yolov3_pytorch_ros with Modifications to work with opencv and python3.6 on ros melodic ubuntu 18.04 
This package provides a ROS wrapper for [YOLOv3](https://pjreddie.com/darknet/yolo)


## Prerequisites

TODO
git ~/MorBot/morbot_ros/morbot_ws/src/yolov3_pytorch_ros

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

### Trobelshoting
If you encounter pytorch gpu not recognized 

please install torch 1.10:

```bash
# install the dependencies (if not already onboard)
sudo apt-get install python3-pip libjpeg-dev libopenblas-dev libopenmpi-dev libomp-dev
sudo -H pip3 install future
sudo pip3 install -U --user wheel mock pillow
sudo -H pip3 install testresources
# above 58.3.0 you get version issues
sudo -H pip3 install setuptools==58.3.0
sudo -H pip3 install Cython
# install gdown to download from Google drive
sudo -H pip3 install gdown
# download the wheel
gdown https://drive.google.com/uc?id=1TqC6_2cwqiYacjoLhLgrZoap6-sVL2sd
# install PyTorch 1.10.0
sudo -H pip3 install torch-1.10.0a0+git36449ea-cp36-cp36m-linux_aarch64.whl
# clean up
rm torch-1.10.0a0+git36449ea-cp36-cp36m-linux_aarch64.whl
```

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








