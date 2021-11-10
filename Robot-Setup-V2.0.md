# Raspberry Pi Setup

1. Using the raspberry imager, set up an SD card with `Ubuntu MATE 20.04.3 LTS`

Found here: https://ubuntu-mate.org/download/arm64/focal/


2. Create a file named `ssh` with no extension and put it in the root directory of the sd card.
3. Add a conf file to enable wifi (Without having to conect a monitor) 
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

# ROS Setup

http://wiki.ros.org/melodic/Installation/Ubuntu