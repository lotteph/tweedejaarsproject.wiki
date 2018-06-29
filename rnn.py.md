### Rnn

This function is called upon through the main file, and has the training set of the input features, the test set of the input features, the training set of the output, the test set of the output, the offset, the amount of epochs used in the network, the amount of data points grouped together and the name of the file you wish to save to. It returns the predictions at real values. It runs the neural network  and runs the test data through the model.  

### load rnn

This function is called upon through the main file, and has the test set of the input features, the test set of the output, the offset and the name from where the model should be loaded. It loads the model from the given location and runs the test set through the model. It returns the predictions at real values.

### save model 
Saves the model to a given location. It takes the model and the location to save to as input and does not return anything. 