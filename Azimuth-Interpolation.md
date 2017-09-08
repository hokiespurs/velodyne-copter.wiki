[VLP16 Manual](http://velodynelidar.com/docs/manuals/VLP-16%20User%20Manual%20and%20Programming%20Guide%2063-9243%20Rev%20A.pdf)
## Azimuth Interpolation
Azimuth data is only provided for every 32nd data point.  The azimuth associated with the other 31 data points must be interpolated.  There are three methods to perform this interpolation, as shown below:
- Method 1: interpolate by assigning the interpolated azimuth values with the previous azimuth value
- Method 2: Use linear interpolation for every 16th azimuth value, then assign the remaining azimuth values with the previous azimuth value
- Method 3: Use the given time offsets and perform a linear interpolation for each point based on time.

**Method 3 is chosen as the most accurate**.  With a delta Azimuth of 0.4 degrees, Method 1 and 2 can have an error of slightly less than 0.4 and 0.2 degrees, respectively.

![Azimuth Interpolation Methods](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/pcap/azimuthInterpolationMethods.png)

### Method 2 Pseudocode from Velodyne Manual
![Velodyne Pseudocode](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/fig/Manual_AzInterpPseudoCode.JPG)

## Method 3
The timing offset for each data block is given, so the time of each block is used for the interpolation.  This assumes that the rotation speed is constant between each reported azimuth.
![Timing Offset](https://github.com/hokiespurs/velodyne-copter/blob/master/doc/fig/Manual_TimingTable.JPG)

### Vector Based Azimuth Interpolation
All of the data is ingested before interpolation, which enables sequential data packets to be used so that extrapolation is not required.  In order to account for the 360 => 0 jump and interpolation effects, the azimuth angles are converted to a 2D vector, and the vector components are interpolated.  For small angles, the error induced by this method is negligible.
``` matlab
t = [0 1];
az = [355 5];
ti =[0:0.01:1];

% break angle into components
vec_x = cosd(az);
vec_y = sind(az);

% interpolate components
vec_x_interp = interp1(t,vec_x,ti);
vec_y_interp = interp1(t,vec_y,ti);

% convert back to angle
az_interp = atan2d(vec_y_interp,vec_x_interp);

```

### Data Gaps
Any data gaps in time greater than 200us are not interpolated across.  *Note: This threshold may need to be changed for different acquisition settings.