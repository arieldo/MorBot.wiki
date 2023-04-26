# Creating New Packages in ROS (Robot Operating System)

This tutorial will guide you through the process of creating new packages in ROS (Robot Operating System), a flexible framework for writing robot software. The tutorial aims to provide a clear explanation of the steps required to create and manage ROS packages.

## Table of Contents

1. [Introduction to ROS Packages](#introduction)
2. [Prerequisites](#prerequisites)
3. [Creating a New ROS Package](#create_package)
4. [Building the Package](#build_package)
5. [Adding Nodes and Launch Files](#add_nodes_launch_files)

<a name="introduction"></a>
## 1. Introduction to ROS Packages

In ROS, a package is the primary unit for organizing software. It contains source code, configuration files, and other resources necessary for building and running a specific application. Packages allow developers to distribute and reuse their code easily.

<a name="prerequisites"></a>
## 2. Prerequisites

Before creating a new ROS package, make sure you have the following prerequisites:

- A working installation of ROS (e.g., ROS Noetic or ROS Melodic). If you need to install ROS, follow the official installation guide: [http://wiki.ros.org/ROS/Installation](http://wiki.ros.org/ROS/Installation)
- A ROS workspace, such as `morbot_ws`, set up on your system. If you don't have a workspace, follow the instructions in the official tutorial: [http://wiki.ros.org/catkin/Tutorials/create_a_workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

<a name="create_package"></a>
## 3. Creating a New ROS Package

To create a new ROS package, follow these steps:

1. Open a terminal window.
2. Navigate to the `src` directory of your ROS workspace, e.g., `morbot_ws/src`:

```bash
    cd ~/morbot_ws/src
```


3. Use the `catkin_create_pkg` command to create a new package. Replace `your_package_name` with the desired name for your package, and `dependency_1`, `dependency_2`, ... with the required dependencies:

```bash
    catkin_create_pkg your_package_name dependency_1 dependency_2 ...
```

For example, to create a package named `morbot_control` with the `rospy` , `std_msgs` and `sensor_msgs` dependencies, run the following command:

```bash
    catkin_create_pkg morbot_control rospy std_msgs sensor_msgs
```


* The new package will be created inside the `src` directory of your workspace. The package will contain several files and directories, including:

- `CMakeLists.txt`: The CMake build file for the package.
- `package.xml`: The package manifest, which contains metadata about the package, such as its name, version, description, and dependencies.

<a name="build_package"></a>
## 4. Building the Package

To build your newly created ROS package, follow these steps:

1. Navigate to the root of your ROS workspace:

```bash
    cd ~/morbot_ws/src
```

2. Run the `catkin_make` command:

```bash
    catkin_make
```


3. After the build is successful, source the workspace's `setup.bash` file to make the new package available in your ROS environment:

```bash
    source devel/setup.bash
```

<a name="add_nodes_launch_files"></a>
## 5. Adding Nodes and Launch Files

After creating and building your ROS package, you can add nodes and launch files to implement the desired functionality. Nodes are executable files that perform specific tasks, while launch files help start multiple nodes and set parameters simultaneously.

### 5.1 Adding Nodes

To add a new node to your package, follow these steps:

1. Add a new directory named `nodes` inside your package directory (`~/morbot_ws/src/your_package_name`):

```bash
    cd ~/catkin_ws/src/your_package_name
    mkdir nodes 
```


2. Create a new source file (e.g., C++ or Python) inside the `nodes` directory. For example, create a Python file named `my_node.py`:

```bash
    cd nodes
    touch my_node.py
```

3. Open the source file and write the code for your node, following the ROS programming guidelines and using the appropriate ROS libraries.

4. Modify the `CMakeLists.txt` file in your package directory to include the new node during the build process. For example, if you created a C++ node, add the following lines:

```bash
    add_executable(my_node nodes/my_node.cpp)
target_link_libraries(my_node ${catkin_LIBRARIES})
```


5. Build your package again using the catkin_make command:

```bash
    cd ~/catkin_ws
    catkin_make
```

6. Source the workspace's setup.bash file to make the new node available in your ROS environment:

```bash
    source devel/setup.bash
```

### 5.2 Adding Launch Files

To add a new launch file to your package, follow these steps:

1. Add a new directory named `launch` inside your package directory (`~/morbot_ws/src/your_package_name`):

```bash
    cd ~/catkin_ws/src/your_package_name
    mkdir launch 
```

2. Create a new launch file inside the `launch` directory. For example, create a launch file named `my_launch_file.launch`:

```bash
    cd launch
    touch my_launch_file.launch
```

3. Open the launch file and write the XML code to configure the nodes and parameters you want to launch. For example, to launch the my_node you created earlier:

```bash
    <launch>
    <node name="my_node" pkg="your_package_name" type="my_node" />
    </launch>
```

4. Save the launch file and close the editor.

5. Build your package again using the catkin_make command:

```bash
    cd ~/catkin_ws
    catkin_make
```

6. Source the workspace's setup.bash file to make the new launch file available in your ROS environment:

```bash
    source devel/setup.bash
```

7. Run the launch file using the roslaunch command:

```bash
    roslaunch your_package_name my_launch_file.launch
```

Now, you have successfully added nodes and launch files to your ROS package. You can continue to develop your package by adding more nodes, launch files, or other resources as needed. Remember to build your package and source the setup.bash file after making changes.