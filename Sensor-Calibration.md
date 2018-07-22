# Sensor Calibration
This page shows hot to calibrate onboard IMU sensors (accelerometer and gyro) and compass.

## Steps
* The development environment should be installed as defined in [project repo](https://github.com/DevSidus/Sidus_Github).

* Download the [IMU calibration code](https://github.com/DevSidus/Wiki_Documents/blob/master/Sensor_Calibration/IMU_Zero_esp32_mpu6050.zip).

* Open the .ino file with Arduino.

* Obtain the calibration values as follows
```
  The line just above the "done" line will look something like
    [567,567] --> [-1,2]  [-2223,-2223] --> [0,1] [1131,1132] --> [16374,16404] [155,156] --> [-1,1]  [-25,-24] --> [0,3] [5,6] --> [0,4]
    As will have been shown in interspersed header lines, the six groups making up
    this line describe the optimum offsets for the X acceleration, Y acceleration,
    Z acceleration, X gyro, Y gyro, and Z gyro, respectively.  In the sample shown just above,
    the trial showed that +567 was the best offset for the X acceleration, -2223 was best
    for Y acceleration, and so on. 
```