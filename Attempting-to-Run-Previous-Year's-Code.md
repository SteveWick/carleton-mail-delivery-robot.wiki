### Introduction
In my effort to investigate the work previously done, I'm walking through appendix A of the 2021 report which describes how to run the system on the pi.

### Rebuilding the project
bash>> ‘catkin_make_isolated’

Built without error.

### Attempting to run T1.
T1 - alias T1='sudo usermod -a -G dialout $USER; cd create_ws; source devel_isolated/setup.bash;
roslaunch ca_driver create_2.launch;'

**[CREATE] "CREATE_2" selected.**

The robot is a create 1 we believe. This is likely why the serial connection cannot be made.

T1R2 - alias T1R2='sudo usermod -a -G dialout $USER; cd ~/create_ws; source devel_isolated/setup.bash; roslaunch ca_driver create_1.launch;'

**[CREATE] "CREATE_1" selected.**

Same error, cannot establish serial connection.

I took it off the docking station and press the power button again. It beeped. Then I ran T1R2 again and connection was established.

### Running one script at a time.

“source devel_isolated/setup.bash”
“rosrun roomba scriptname.py”

Error: Unable to register with master node. -> Seems to work after running T1R2. Commands arn't responsive in robotTester.py

"We needed 8 different terminals to run all the necessary scripts"

It is unclear what the necessary scripts are.

The start-up sequence as explained in the report does not seem to work. I'll have to begin from scratch and work through the code to determine how and which scripts are needed to run.

### Create 1 basics
1. SSH into the raspberry Pi
2. Bash > T1R2
3. Run scripts: robotTester.py & actionTranslator.py

Running scripts:
1. Bash
2. cd create_ws
3. source devel_isolated/setup.bash
4. rosrun roomba script_name.py