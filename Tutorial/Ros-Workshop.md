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

    if not know how - [howto](Ros-Make-New-Pkg)

    if know how  - 

    1. mkdir ~/morbot_ws/src/scenarios
    2. cd ~/morbot_ws/src/scenarios
    3. catkin_create_pkg workshop rospy add more


    make lunch fils for jetbot_control_node 

5. run demo 