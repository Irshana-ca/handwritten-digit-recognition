# Handwritten Digit Recognition (CNN)

A convolutional neural network that classifies handwritten digits (0-9), with a desktop app where you draw a digit and the model predicts it.

## Results
- **98.4% test accuracy** on the MNIST test set (10,000 images)
- Trained on 60,000 MNIST images

## Model
- 3 convolutional blocks (32, 64, 128 filters) with Batch Normalization, max pooling, and Dropout
- 2 dense layers, then a softmax output for 10 classes
- Adam optimizer, class weighting, early stopping, and learning-rate reduction

## Desktop app
A Tkinter app lets you draw a digit on a canvas. The drawing is preprocessed with Pillow (inversion, resizing to 28x28, thresholding, contrast enhancement, normalization) and classified by the saved model.

## Tools
Python, TensorFlow, Keras, NumPy, Scikit-learn, Pillow, Tkinter, Jupyter Notebook

## Files
- `org_project.ipynb`: model training and evaluation
- `handwritten_digit_recognition.h5`: the trained model
- `project prediction.ipynb`: the Tkinter drawing app and prediction code

## How to run
1. Install the libraries: `pip install tensorflow numpy pillow scikit-learn`
2. Open `org_project.ipynb` to train the model, or use the saved `.h5` file
3. Open `project prediction.ipynb` and run it to start the drawing app
