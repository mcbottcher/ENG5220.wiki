A neural network is used to interpret the data-stream from the sensors and predict which gesture is being performed in real-time. The use of a neural network in the Lexicon Glove framework brings multiple advantages:

* The Lexicon Glove is able to easily "learn" new gestures. This greatly increases the flexibility and therefore the appeal of the framework to the user.
* Gesture recognition is completely customisable allowing users to create custom gestures to suit their own needs.
* Having the neural network as a module allows development and changes to the neural network, interpretation structure without having to change any of the other code in the project. This is great for further development where the performance and capabilities of the network could be improved with more advanced AI techniques. 
 
The neural network is setup to have 220 inputs, and the number of outputs dependent on the user's selection of gestures. There are 11 sensors on the Lexicon Glove, and given the sampling rate of 10Hz and a 2 second gesture capture period, this gives the total of 220 inputs. Every time the 11 new samples are taken, they are inserted into the network and the existing inputs shifted by one step. In this way the network can capture gestures which involve movement and not just static hand gestures, since it can "see" the last 2 seconds of movement. 

***
### Learning
Info about the process of teaching the network a new action
- repeat action x no. times and provide desired output
- data stored in .csv files and then fed through network


***
### Interpreting
In interpretation mode, data from sensors passed through model in real time to provide output in form of text and/or synthesised speech