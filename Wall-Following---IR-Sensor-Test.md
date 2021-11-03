# Set up
1. Run T1R2 or Create_autonomy create1.launch or create2.launch
2. rosrun roomba IRDistanceCalc.py

# Test #1
With a wall 30cm away from the sensors at an approximate 90° angle, the measurements recorded were:

![30cm](https://i.imgur.com/DlXqlzg.png)

The distance calculations were all within 10% of the actual value, however, the angle was constantly changing and ranged from 65° to 103°.

# Test #2
With a wall 15cm away from the sensors at an approximate 90° angle, the measurements recorded were:

![](https://i.imgur.com/YkgA9tE.png)

The distance calculations were all well within 10% of the actual value, however, again the angle was quite unreliable ranging from 122° to 106°

# Test #3
With a wall 23cm away from the sensors at an approximate 45° angle, the measurements recorded were:

![](https://i.imgur.com/CJjoyOb.png)

The distance calculations were all well within 10% of the actual value, the angle measurements ranged from 54° to 57°. This could be used to determine a turn in the wall that the robot is following.

# Test #4

With a wall 76cm away from the sensors at an approximate 90° angle, the measurements recorded were:

![](https://i.imgur.com/ot3wzpy.png)

The distance calulations are under half the actual distance, it's clear that the measurements are no longer correct much past 30cm.

# Conclusion
It appears the sensors are useable within approximately 30-50cm of the wall. Beyond that, the distance is not accurate. For best results, we may want the robot to maintain around 15cm from the wall at all times. When the robot was over 50cm from the wall, it read ~25-30cm. If we maintain 15cm from the wall and have the robot search for the wall when it exceeds this distance, it may work fine.