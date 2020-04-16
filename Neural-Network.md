A neural network is used to interpret the data-stream from the sensors and predict which gesture is being performed in real-time. The use of a neural network in the Lexicon Glove framework brings multiple advantages:

* The Lexicon Glove is able to easily "learn" new gestures. This greatly increases the flexibility and therefore the appeal of the framework to the user.
* Gesture recognition is completely customisable allowing users to create custom gestures to suit their own needs.
* Having the neural network as a module allows development and changes to the neural network interpretation structure without having to change any of the other code in the project. This is great for further development where the performance and capabilities of the network could be improved with more advanced AI techniques. 
 
The neural network is set up to have 220 inputs, and the number of outputs is dependent on the user's selection of gestures. There are 11 sensors on the Lexicon Glove, and given the sampling rate of 10Hz and a 2 second gesture capture period, this gives the total of 220 inputs. Every time the 11 new samples are taken, they are inserted into the network and the existing inputs shifted by one step. In this way the network can capture gestures which involve movement and not just static hand gestures, since it can "see" the last 2 seconds of movement. 

***
![neuralnetworkoverview](https://github.com/mcbottcher/ENG5220/blob/master/images/neuralnet.png)
***
### Learning
When acquiring data for a new gesture, this is done in 2 second periods, giving a total of 220 samples. For each cycle, these 220 data points are inserted into a new row of a csv file dedicated to that movement. The number of iterations the user must perform is currently a set value, defined in a pre-processor statement which is easy to change. 

The training of the network is performed in a Python script, called from the Qt application. The reason this is performed in Python is that it allows the use of the well documented and easy to use neural network design API called Keras, which is currently only available in Python. Its advantage is that it makes network design very straightforward including many options for different neural network concepts and methods, making it ideal for developing a neural network. The network is currently a very simple sequential network with one fully connected hidden layer. Promising steps were made with a convolutional network approach, but time constraints meant this was not implemented into the presented product. Data from the gesture csv files is read into the script and used to train the network. The trained model is then saved to a json file format using the [Frugally Deep](https://github.com/Dobiasd/frugally-deep) API, making it in a suitable format to be used in the Cpp application. 

***
### Interpreting
When the Interpret Window is launched, the application will search for and load in the trained model stored in the json file. [Frugally Deep](https://github.com/Dobiasd/frugally-deep) allows Keras models to be imported into Cpp so this is what is used to achieve this. Every time the Interpret Window receives new samples, the existing samples are moved by one input position (throwing away the overlap), and the new samples inserted. This is done in 11 blocks of 20 representing each sensor. Therefore, each block of 20 holds the last 2 seconds worth of samples for that sensor.

The model then performs one feed forward pass of the network and the predicted output weights stored as a vector. The output weights act in such a way that they produce the probability of that output corresponding to the given network inputs. This is done on a scale from 0 - 1.0, where all the outputs will sum to 1.0.

Based on these values, the highest predicted output can be determined and, if it is larger than a threshold value, used to produce an output with the text-to-speech functionality. A threshold value is required since the network is always interpreting so if gestures aren't being performed this acts as a way blocking the output until a recognised gesture is performed.

***
# Useful Sources
These are sources found to explain the concepts of neural networks very well from a beginner point of view:
- https://victorzhou.com/blog/intro-to-cnns-part-1/
- https://victorzhou.com/blog/keras-cnn-tutorial/  