This page shows how to calibrate onboard IMU sensors (accelerometer and gyro) and compass.

# IMU Calibration
This section shows how to calibrate onboard IMU sensors (accelerometer and gyro).

## Getting Started
* The development environment should be installed as defined in [project repo](https://github.com/DevSidus/Sidus_Github).
* Connect the USB cable of the Sigma Autopilot Board (FCB).
* Put FCB on a flat surface and powered it up for a few minutes before the following steps.

## Steps
* Download the [IMU calibration code](https://github.com/DevSidus/Wiki_Documents/blob/master/Sensor_Calibration/IMU_Zero_esp32_mpu6050.zip).

* Open the .ino file with Arduino IDE.

* Select board as "ESP32 Dev Module" and select COM port.

* Upload the code to the FCB.

* Open Serial Monitor.

* Wait a few minutes until the program indicate a "----- done -----" line.

* Obtain the calibration values as follows
```
  The line just above the "done" line will look something like
    X acceleration       | Y acceleration          | Z acceleration                | X gyro               | Y gyro              | Z gyro
    ---------------------------------------------------------------------------------------------------------------------------------------------
    [567,567] --> [-1,2] | [-2223,-2223] --> [0,1] | [1131,1132] --> [16374,16404] | [155,156] --> [-1,1] | [-25,-24] --> [0,3] | [5,6] --> [0,4]
    In the sample shown just above:
       the trial showed that +567 was the best offset for the X acceleration,
       -2223 was best for Y acceleration, and so on. 
```