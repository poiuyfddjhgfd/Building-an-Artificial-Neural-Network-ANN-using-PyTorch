Building an Artificial Neural Network (ANN) using PyTorch
This project demonstrates how to build, train, and evaluate an Artificial Neural Network (ANN) using PyTorch on the Fashion-MNIST dataset.

Project Overview
The notebook covers the complete pipeline for creating an ANN:

Data loading and preprocessing

Dataset and DataLoader creation

Neural network architecture design

Model training and evaluation

Visualization of results

Key Features
1. Data Preparation
Uses the Fashion-MNIST dataset containing 60,000 training and 10,000 test images

Images are 28x28 grayscale fashion items across 10 categories

Data is normalized (scaled to [0,1] range)

Custom Dataset class implementation for PyTorch compatibility

2. Neural Network Architecture
The model consists of:

Input layer (784 features)

Hidden layer 1: 128 neurons with Batch Normalization, Dropout (0.3), and ReLU activation

Hidden layer 2: 64 neurons with Batch Normalization, Dropout (0.3), and ReLU activation

Output layer: 10 neurons (one for each fashion category)

3. Training Configuration
Loss Function: CrossEntropyLoss

Optimizer: SGD with learning rate 0.1 and weight decay 1e-4

Batch size: 32

Training on GPU if available, otherwise CPU

Dataset Information
Fashion-MNIST contains 10 categories of fashion products:
0. T-shirt/top

Trouser

Pullover

Dress

Coat

Sandal

Shirt

Sneaker

Bag

Ankle boot

Requirements
Python 3.x

PyTorch

pandas

scikit-learn

matplotlib

Usage
The notebook is structured to run sequentially:

Import necessary libraries

Load and explore the dataset

Preprocess and visualize data

Create custom Dataset and DataLoader

Define the neural network architecture

Set up training parameters

Train the model

Evaluate performance

Results
The model achieves competitive performance on the Fashion-MNIST classification task, demonstrating the effectiveness of the implemented ANN architecture with regularization techniques like batch normalization and dropout to prevent overfitting.

This implementation serves as a solid foundation for understanding deep learning concepts with PyTorch and can be extended for more complex computer vision tasks.



