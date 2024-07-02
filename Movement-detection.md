In order to determine whether the robot is moving or standing still, an accelerometer is available.

The accelerometer provides acceleration measurements along 3 axes; X, Y and Z.
The acceleration values are sampled every 100ms. The Mean Average Deviation (MAD) is calculated, for every axis, over the the samples collected during a longer period (2000ms).
The vector length of the 3 axes combined is then calculated to obtain a single vibration value, in mm/s^2.

A threshold value is used to distinguish between moving or standing still.

![afbeelding](https://github.com/Gabriel-LG/HA_Mower/assets/373107/74ecadc7-1953-4843-837a-410a589e25e6)

