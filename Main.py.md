# Usage of the main file

To use the functionality of this module, first import main.py in any python environment. Importing this file will automatically import the other necessary python files. Inside the main module, there is one class one could call. And there are multiple functions outside of the class which call this central class multiple times.

## A Predictor object

When initialized, this class loads all of the data from the train and test folders using the create weather pandas function in the create pandas file. It then puts these files together in the x and y of the training and test set. It assigns these as properties of the object. The class has different functions which are models that can be trained and fitted on the data.

### train_nn

Trains a recurrent neural network. Takes the amount of epochs, the batch size, a name to save the model as, and a smoothing factor as input.

The smoothing factor is the standard deviation of a Gaussian smoothing over the predicted output

It saves a neural network and returns a predicted output of the weather data and solar panel properties in the test folder.