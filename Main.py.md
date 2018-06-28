# Usage of the main file

To use the functionality of this module, first import main.py in any python environment. Importing this file will automatically import the other necessary python files. Inside the main module, there is one class one could call. And there are multiple functions outside of the class which call this central class multiple times.

## A Predictor object

When initialized, this class loads all of the data from the train and test folders using the create weather pandas function in the create pandas file. It then puts these files together in the x and y of the training and test set. It assigns these as properties of the object. The class has different functions which are models that can be trained and fitted on the data.

### train_nn

Trains a recurrent neural network. Takes the amount of epochs, the batch size, a name to save the model as, and a smoothing factor as input.

### test_nn

Loads a recurrent neural network. Takes the name of the saved neural network and a smoothing factor as input.

### train_mlp

Trains a fully connected neural network. Takes the amount of epochs, the batch size, a name to save the model as, and a smoothing factor as input.

### ridge_regression

Trains a ridge regression algorithm on the Weather and solar panel data from the train folder. It then predicts the solar panel output of the weather in the test folder.
The function takes different parameters and a smoothing factor as input. It returns the predicted output.

### Bayes_regression

Trains a Bayes regression algorithm on the Weather and solar panel data from the train folder. It then predicts the solar panel output of the weather in the test folder.
The function takes different parameters and a smoothing factor as input. It returns the predicted output.

### decision tree

Trains a decision tree on the Weather and solar panel data from the train folder. It then predicts the solar panel output of the weather in the test folder.
The function takes a smoothing factor as input. It returns the predicted output.

### K_nearest

Trains a K Nearest Neighbors algorithm on the Weather and solar panel data from the train folder. It then predicts the solar panel output of the weather in the test folder.
The function takes different parameters and a smoothing factor as input. It returns the predicted output.

The smoothing factor is the standard deviation of a Gaussian smoothing over the predicted output

It saves a neural network and returns a predicted output of the weather data and solar panel properties in the test folder.

### Plot real
Plots the y_test data. This function takes a smoothing factor of the Gaussian smoothing as input.

### Show plot
Shows the plotted data with labels on the x and y-axis with a legend.

### calculate error
Calculates the error of the most recently predicted solar panel output


## Plot all
This function initializes the Prediction class, then it plots the predicted solar panel output of all the algorithms and the real output.

## Error all
This function initializes the Prediction class, then it prints the euclidean distance between the predicted output of all the algorithms and the real output