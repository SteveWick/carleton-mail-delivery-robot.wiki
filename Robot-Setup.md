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
http://wiki.ros.org/noetic/Installation/Ubuntu

### Required packages
* https://github.com/AutonomyLab/create_robot


