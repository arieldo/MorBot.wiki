This page details the software setup required to run JetBot.

## Table of Contents

1. [SD card flash](#Flash_SD_card) {IN WORK}
2. [Booting the jetson](#Booting) {IN WORK} 
3. [Connect JetBot to WiFi and Login](#WiFi) 
4. [Connect to JetBot from VS Code](#VS)
5. [Configure the environment](#environment)
6. [Configure power mode](#power_mode)

<a name="Flash_SD_card"></a>
### Step 1 - Flash JetBot image onto SD card

1. Download the expandable JetBot SD card image [jetbot_image_v0p4p0.zip](https://drive.google.com/open?id=1G5nw0o3Q6E08xZM99ZfzQAe7-qAXxzHN)
    > The above image is based on JetPack 4.3.  The previous image based on JetPack 4.2 may be found here: [jetbot_image_v0p3p2.zip](https://drive.google.com/open?id=1GF2D814hkViwluZ5SgNKW56cQu_5Ekt5).

2. Insert an SD card into your desktop machine
3. Using [Etcher](https://www.balena.io/etcher/), select the ``jetbot_image_v0p4p0.zip`` image and flash it onto the SD card
4. Remove the SD card from your desktop machine

<a name="Booting"></a>
### Step 2 - Boot Jetson Nano

1. Insert the SD card into your Jetson Nano (the micro SD card slot is located 
   under the module)

2. Connect the monitor, keyboard, and mouse to the Nano
3. Power on the Jetson Nano by connecting the micro USB charger to the micro USB port
   > Important! We recommend first booting the Jetson Nano once without the piOLED / motor driver connected.
   > This way you can check to make sure the system boots properly from the SD card image without 
   > worrying about hardware issues.  After you've verified that it boots, reconnect the piOLED, 
   > double check your wiring, and boot again.

<a name="WiFi"></a>
### Step 3 - Connect JetBot to WiFi

1. Log in using the user ``morbot`` and password ``morbot``

2. Connect to a WiFi network using the Ubuntu desktop GUI

Your Jetson Nano should now automatically connect to the WiFi at boot and display it's IP address on the piOLED display.

#### prepare for first connection: 

1. Shutdown JetBot using the Ubuntu GUI
2. Unplug your HDMI monitor, USB keyboard, mouse and power supply from Jetson Nano
3. Power the JetBot from the battery pack 
4. Wait a bit for JetBot to boot
5. Check the IP address of your robot on the *piOLED* display screen. 

#### If the IP address appeared on the screen , Congratulations you are ready to connect to the robot remotely !!! 

<a name="VS"></a>
### Step 4 - Connect to JetBot remotely from VS Code 

After your robot is connected to WiFi, you can easily connect to the robot from VS code remotely witout monitor, USB keyboard or mouse . 

Connecting a robot via SSH (Secure Shell) using Visual Studio Code (VS Code) is a seamless and enjoyable experience. This process enables you to interact with and control robots remotely, adding a new layer of excitement to robotics programming.

#### Follow the [wiki](Visual-Studio-SSH-Tutorial) to install Visual Studio Code (VS Code) and  SSH (Secure Shell)


<a name="environment"></a>
### Setp 5 - Configure the environment:
> Important! Setp 5 and 6 will use some Linux Command Line Interface (CLI) commands .
> So make sure you have basic knowledge of linux , IF not Check out [linux Tutorial wiki ](Linux-Tutorial-for-Beginners) to get started!


1. If you haven't already, connect to your robot .
2. Launch a new terminal
3. TODO !! add link to website and repo install requirements.txt (pip install -r requirements.txt) ro qiuckstart python

<a name="power_mode"></a>
### Step 6 - Configure power mode

To ensure that the Jetson Nano doesn't draw more current than the battery pack can supply,
place the Jetson Nano in ``5W`` mode by calling the following command

1. If you haven't already, connect to your robot .
2. Launch a new terminal
3. Select 5W power mode

    ```bash
    sudo nvpmodel -m1
    ```
4. Verify the Jetson Nano is in 5W power mode
    ```bash
    sudo nvpmodel -q
    ```


# Next step - ROS

Follow To Install [ROS](ros)
