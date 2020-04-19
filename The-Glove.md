### Overview
The glove is fitted with flex sensors on each finger and an accelerometer/gyroscope on the PCB which also includes buffers and ADCs to convert the flex sensor signals to digital data.

<p align="center">
  <img height="262" width="456" src="https://github.com/mcbottcher/ENG5220/blob/master/images/glove_diagram.png">
</p>

### Sensors
#### Flex Sensors
There are five flex sensors on the glove to measure the bending of each finger. When the user bends a finger, the sensor is flexed and its resistance increases. The flex sensors are 2.2" long and vary in resistance from approximately 25k to 100k Ohms.

https://thepihut.com/products/adafruit-short-flex-sensor?variant=27739199569&currency=GBP&gclid=EAIaIQobChMIlNqH9-2m6AIVRIjVCh1JzwrUEAkYAiABEgJhIPD_BwE

#### Accelerometer/Gyroscope
An MPU-6050 accelerometer/gyroscope is placed on the main PCB which is mounted on the back of the hand. The 3-axis gyroscope is used to measure the orientation of the hand whilst the 3-axis accelerometer is used to measure the movement/acceleration of the user's hand. This component provides on-board, 16-bit analog-to-digital conversion and outputs I2C data.

***

<p align="center">
  <img height="340" width="605" src="https://github.com/mcbottcher/ENG5220/blob/master/images/glove_photo_1.jpg">
</p>



