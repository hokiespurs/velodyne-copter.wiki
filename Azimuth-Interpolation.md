## Azimuth Interpolation
Azimuth data is only provided for every 32nd data point.  The azimuth associated with the other 31 data points must be interpolated.  There are three methods to perform this interpolation, as shown below:
- Method 1: interpolate by assigning the interpolated azimuth values with the previous azimuth value
- Method 2: Use linear interpolation for every 16th azimuth value, then assign the remaining azimuth values with the previous azimuth value
- Method 3: Use the given time offsets and perform a linear interpolation for each point based on time.

Method 3 is chosen as the most accurate.  Method 1 and 2 can have an error of slightly less than 0.4 and 0.2 degrees, respectively.

![Azimuth Interpolation Methods](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/pcap/azimuthInterpolationMethods.png)

### Method 2 Pseudocode from Velodyne Manual
![Velodyne Pseudocode](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/fig/Manual_AzInterpPseudoCode.JPG)

### Method 3 Justification
The timing offset for each data block is given, so the time of each block is used for the interpolation.  This assumes that the rotation speed is constant between each reported azimuth.
![Timing Offset](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/fig/Manual_TimingTable.JPG)
