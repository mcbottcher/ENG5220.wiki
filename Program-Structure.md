The overall system design for the Lexicon Glove project is split into different software modules. Modular design allows tasks to be easily allocated between collaborators but also means functionality can be individually tested and verified before being integrated into the overall project. It also means that the project is very easy to adapt and add to for people wishing to take the technology further. For example, currently all outputs are done with a text to speech audio output, but this could be easily switched with any other sort of output the user desires.

The overall system UML can be seen below. A larger version can also be found [here](https://github.com/mcbottcher/ENG5220/blob/master/images/systemUML.png).
***
![system_UML](https://github.com/mcbottcher/ENG5220/blob/master/images/systemUML.png)
***

The software for the Lexicon Glove is based around the QT framework due to its GUI capabilities, improving the user experience. The GUI provides three different window options: the Monitoring Window, the Interpret Window and the Training Window. These windows are launched from the main application window. Window specific functionality is implemented in each window's class. Functionality shared by all windows such as the sampling of sensor data is managed from the Main Window class.

The Lexicon Glove sensors use I2C to communicate with the Raspberry Pi. For this, an I2C communication module is provided. Two chip types are used on the Lexicon Glove: the MPU6050 for acceleration and gyroscopic measurements and the MCP3428 ADCs for flexion measurement. Software modules to provide the specific communication requirements of each chip type are provided.

For overall sampling management, the SampleTimer class is provided. This provides an interface between the main application and communication with the sensor hardware. The SampleTimer class also makes use of a cpp Timer module to set its sample rate and a filter module to provide customisable filtering to the sampled data. 

Training data capture and neural network training are managed from the Training Window. The neural network is trained in Python using Keras with a Tensorflow backend. The script then saves the model in json format. Real-time interpretations are provided in the Interpret Window in Cpp. The model json is loaded and converted into a Cpp model using the Frugally Deep framework.

> For more detail of the software modules please refer to the other sections of the Wiki's Software section.