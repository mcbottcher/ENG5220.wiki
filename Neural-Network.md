A neural network is used to interpret the data-stream from the sensors and predict which gesture is being performed in real-time. The use of a neural network in the Lexicon Glove framework brings multiple advantages:

* The Lexicon Glove is able to easily "learn" new gestures. This greatly increases the flexibility and therefore the appeal of the framework to the user.
* Gesture recognition is completely customisable allowing users to create custom gestures to suit their own needs.
* Having the neural network as a module allows development and changes to the neural network, interpretation structure without having to change any of the other code in the project. This is great for further development where the performance and capabilities of the network could be improved with more advanced AI techniques. 
 
The neural network is setup to have 220 inputs, and the number of outputs dependent on the user's selection of gestures. There are 11 sensors on the Lexicon Glove, and given the sampling rate of 10Hz and a 2 second gesture capture period, this gives the total of 220 inputs. Every time the 11 new samples are taken, they are inserted into the network and the existing inputs shifted by one step. In this way the network can capture gestures which involve movement and not just static hand gestures, since it can "see" the last 2 seconds of movement. 

***
### Learning
When acquiring data for a new gesture, this is done in 2 second periods, giving a total of 220 samples. For each cycle, these 220 data points are inserted into a new row of a csv file dedicated to that movements. The number of iterations the user must perform is currently a set value, defined in a pre-processor statement which is easy to change. 

The training of the network is performed in a python script, called from the Qt application. The reason this is performed in python is that it allows the use of the well documented and easy to use neural network design API called Keras. Keras is only available in python currently. Its advantage is that it makes network design very straight forward including many options for different neural network concepts and methods, making it ideal for developing a neural network. The network is currently a very simple sequential network with one fully connected hidden layer. Data from the gesture csv files is read into the script and used to train the network. The trained model is then saved to a json file format using the [Frugally Deep](https://github.com/Dobiasd/frugally-deep) API, meaning it ready in a format to be used in the Cpp application. 

***
### Interpreting
In interpretation mode, data from sensors passed through model in real time to provide output in form of text and/or synthesised speech