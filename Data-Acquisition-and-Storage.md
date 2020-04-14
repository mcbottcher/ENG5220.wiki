The basic structure of the modules responsible for data acquisition and storage are shown in the diagram below.
***
![dataAQ_uml](https://github.com/mcbottcher/ENG5220/blob/master/images/dataAQUML.png)
***

Overall sampling and data acquisition are handled by the SampleTimer class. This makes use of the CppTimer to sample at 10Hz. Sensor chip specific configuration and communication requirements are handled in the MPU6050 and MCP3428 classes. Both utilise the I2C module, which provides functions to communicate with I2C over the raspberry pis I2C bus.

When data is received, it can be filtered using IIR filters provided by the FilterBank class. The filtered samples are then passed to the MainWindow for handling. In this way, it doesn't matter for which application the data is for, the data acquisition and filtering is always handled the same in its own module. It also provides scope to use for example a different chip type by replacing one of the MPU6050 or MCP3428 modules with another chip specific module. This can be done easily with minimal requirement for changing the rest of the data acquisition code.

The Main Window decides in its handling function where data is routed depending on which of the worker windows are active. If the data Monitoring Window is active, the data is passed to it to be inserted into the graphical display buffers. If the Training Window is active, data will be passed here to be written to a csv file which holds the training data of the movement. If the Interpret Window is open, data is routed here to be inserted into the neural network input buffers. 

The Main Window has control over the Sample Timer object, so if none of the worker windows require data, the Main Window can start and stop the sampling by starting and stopping the CppTimer.
