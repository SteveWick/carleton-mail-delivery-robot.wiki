
**Outdated - Check Robot Setup V2.0 for the up to date setup**

=======================================

This page will be a running set-up guide for the robot. Steps will be added as the project progresses. A goal is to automate as much of this setup as possible.

# Setting up the pi
https://www.raspberrypi.com/software/
1. Using the raspberry imager, set up an SD card with a 32-bit install of Raspberry pi OS.
3. Create a file named `ssh` with no extension and put it in the root directory of the sd card.
2. Add a conf file to enable wifi (Without having to conect a monitor) 
Create a file named: `wpa_supplicant.conf`
and add the following:
<pre>
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
scan_ssid=1
ssid="your_wifi_ssid"
psk="your_wifi_password"
}
</pre>

# Setting up ROS
Install ROS and create a catkin workspace with Melodic

http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Melodic%20on%20the%20Raspberry%20Pi

Issues

* keyserver cannot be found https://github.com/IntelRealSense/librealsense/issues/9506
* Replace python-rosdep with python3-rosdep wherever listed


### Required packages
Clone the following repository
* https://github.com/AutonomyLab/create_robot

(Optional?)
* https://github.com/ros-drivers/joystick_drivers
* https://github.com/ros-teleop/teleop_twist_joy

Libcreate is also needed since we're using Melodic

https://github.com/autonomylab/libcreate

### Python Libraries

* Adafruit_ADS1x15

# Running ROS
The current method for running the scripts on the robot involves starting the create_autonomy package with create1.launch or create2.launch in on a terminal. Then opening several more terminals to launch all the other scripts.

The basic steps are:
1. ssh into pi (ssh pi@10.0.0.xxx)
2. bash
3. T1R2

To run additional scripts:
1. ssh into pi (ssh pi@10.0.0.xxx)
2. bash
3. cd create_ws
4. source devel_isolated/setup.bash
5. rosrun roomba script_name.py

### Improvements
To streamline this process we will create a single roslaunch file that will launch the nodes from all necessary packages at once. Roslaunch files can access nodes from multiple packages and this only requires a single terminal and single command to start.


