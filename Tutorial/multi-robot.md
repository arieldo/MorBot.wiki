Master synchronization and discovery are key aspects in multi-robot ROS systems, allowing multiple ROS Masters to communicate and exchange information.

## Table of Contents
1. [Introduction](#introduction)
2. [multi_robot](#multi_robot)


<a name="introduction"></a>
## Introduction
### Master Synchronization and Discovery for multi-robot system

`Master Synchronization:` This process ensures data consistency across different ROS Masters. A popular package for this in ROS Melodic is `multimaster_fkie`.

`Master Discovery:` This process allows a ROS Master to discover other Masters in the system. It's achieved through a discovery protocol and also facilitated by `multimaster_fkie`.

<a name="multi_robot"></a>

To use `multimaster_fkie`:

1. Install the package:

```bash
    sudo apt-get install ros-melodic-multimaster-fkie
```

2. Launch a new terminal for  `roscore`:

```bash
    roscore
```

3. Launch a new terminal for the `master_discovery_fkie` node:

```bash
    rosrun master_discovery_fkie master_discovery
```

4. Launch a new terminal for the `master_sync_fkie` node:

```bash
    rosrun master_sync_fkie master_sync
```

With `multimaster_fkie`, ROS systems can effectively behave as a single system even when distributed across multiple machines or robots.




