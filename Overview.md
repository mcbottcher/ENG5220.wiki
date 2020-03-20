The hardware design for the Lexicon Glove incorporates the glove itself, which is fitted with sensors and a circuit board to convert all of the sensor data into the digital domain, as well as the wired connection between the glove and the Raspberry Pi.

***
## Block Diagram
<p align="center">
  <img src="https://github.com/mcbottcher/ENG5220/blob/master/images/lex_glove_hardware.png">
</p>

Using voltage dividers, voltages determined by the resistance of each of the 5 flex sensors are created and buffered before they are sent to ADCs where they are converted to I2C data. The accelerometer/gyroscope contains on-board ADCs and can output I2C data. The I2C lines are stepped up to 5 V using a bi-directional logic buffer and sent over telephone cable to the Raspberry Pi.

***
Photo of full system (glove being worn, connected to pi)
<p align="center">
  <img src="">
</p>