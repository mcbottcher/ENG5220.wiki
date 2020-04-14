A GUI written in Qt is used to control the Lexicon Glove. The application, which can be run on a Raspberry Pi and viewed on a monitor, is made up of 4 main windows:

* **Home Page** - This window is displayed when the application is started and provides the user with a menu to open the other windows from.
***
![mainwindow](https://github.com/mcbottcher/ENG5220/blob/master/images/mainwindow.png)
***

* **Training Mode** - This window handles everything associated with training the neural network. If the user wants to add a new gesture to the database, they must insert the word associated with the gesture into the text edit box and press the "Train word" button. The user is then instructed through the new gesture data acquisition in the "Data Acquisition" section, with status LEDs to display the progress to the user. When a new gesture is successfully captured, the data will be stored in a csv file with the same name as the word associated with that motion. The user can train the neural network by selecting from the list which movements they would like to include. This makes the framework highly customisable and highly flexible. The network is trained through a python script using Keras and the trained model saved in a json file format.    
***
![trainingwindow](https://github.com/mcbottcher/ENG5220/blob/master/images/trainingWindow.png)
***

* **Interpret Mode** - This window is used when the user wants the glove to interpret their hand movements in real time to provide text and audio outputs. The window further provides bars which indicate the confidence of the outputs of the neural network associated with each gesture. This is also very convenient for debugging and having a more visual indication of how the neural network is behaving. 
***
![mainwindow](https://github.com/mcbottcher/ENG5220/blob/master/images/interpretwindow.png)
***

* **Data Viewing** - In this window, graphs displaying the incoming data from each of the sensors are shown. This could be used to debug any problems that might occur with the hardware of the glove. Different sensor data plot can be turned on and off at the user's convenience. 
***
![mainwindow](https://github.com/mcbottcher/ENG5220/blob/master/images/datamonitoringwindow.png)
***