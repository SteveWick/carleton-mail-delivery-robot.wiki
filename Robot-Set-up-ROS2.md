# Set-up Raspberry Pi

1. Using the Raspberry Pi Imager, install Ubuntu Server 20.04.x
2. SSH is already enabled, login with user:ubuntu, password:ubuntu and change the password.
3. Run the following commands for basic setup:

`sudo su - root`

`hostnamectl set-hostname <new hostname>`

`adduser robot`

`su - robot`



# ROS Setup

https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html

Note: Install ros-foxy-ros-base package

Run the following command after installing:

`sudo rosdep init`

`source /opt/ros/foxy/setup.bash` (May need to be run after the init)


### Get create_autonomy

(https://github.com/AutonomyLab/create_robot/tree/foxy)

Note: When running "rosdep install ...", if there is ROS distro not set error, add the flag "--rosdistro foxy" to the command

### Enable i2c

https://askubuntu.com/questions/1273700/enable-spi-and-i2c-on-ubuntu-20-04-raspberry-pi
