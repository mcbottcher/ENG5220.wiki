### Schematic

</p><img height="590" width="800" src="https://github.com/mcbottcher/ENG5220/blob/master/images/SCHEMATIC-1.png">

The schematic is grouped into the main sections. The 5 flex sensors form voltage dividers with resistors R1-5 and these voltages are buffered by U1 and U2 and then input to ADCs J1 and J3. A quad channel op-amp and ADC are used for the first four fingers and then a single channel op-amp and ADC for the fifth.

The I2C lines (SDA and SCL) are connected to all the ADCs, the accelerometer/gyro and level shifting circuitry which converts from 3V3 to 5V for transmission to the Pi. Voltage regulation is provided J15 to step down the 5V suplly from the Pi to 3V3 for the rest of the circuitry.

***

### PCB Layout

</p><img height="262" width="320" src="https://github.com/mcbottcher/ENG5220/blob/master/images/pcb_assembled_top.jpg">
  <img height="262" width="320" src="https://github.com/mcbottcher/ENG5220/blob/master/images/pcb_assembled_bottom.jpg">
</p>

The PCB is a two layer design, made small enough to fit comfortably on the back of the hand. Right angled Molex connectors reduce the strain on wires connected to the flex sensors and a single telephone wire connector is used to connect to the Raspberry Pi.
