# Set up
1. Run T1R2 or Create_autonomy create1.launch or create2.launch
2. rosrun roomba IRDistanceCalc.py

# Test #1
With a large plank plank placed 30cm away from the sensors at an approximate 90° angle, the measurements recorded were:

![30cm](https://i.imgur.com/DlXqlzg.png)

The distance calculations were all within 10% of the actual value, however, the angle was constantly changing and ranged from 65° to 103°.