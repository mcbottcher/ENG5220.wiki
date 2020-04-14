A neural network is used to interpret the data-stream from the sensors and predict which gesture is being performed in real-time. The use of a neural network in the Lexicon Glove framework brings multiple advantages:

*


Brief description about why a neural network is used and structure
- to be able to teach the system new actions and link to words
- makes the design much less 'limited' and allows users to create custom gestures to suit their own needs
- input nodes are 11 different sensors, each one delayed 20 times for a total of 220 nodes
- output nodes are taught actions

***
### Learning
Info about the process of teaching the network a new action
- repeat action x no. times and provide desired output
- data stored in .csv files and then fed through network


***
### Interpreting
In interpretation mode, data from sensors passed through model in real time to provide output in form of text and/or synthesised speech