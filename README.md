# Neural Network Learning Project

This repository contains hands-on exercises for learning neural networks using TensorFlow/Keras, focusing on regression and multi-classification problems.

## Project Structure

- `requirements.txt` - Python dependencies
- `regression_optimize.ipynb` - Regression exercises using Auto MPG dataset
- `multi_classification.ipynb` - Multi-class classification with Iris dataset

## Exercises

### Exercise 1: Regression - Optimization
Basic neural network architecture for regression problems with sigmoid activation functions and linear output layer.

### Exercise 2: Auto MPG Prediction
Real-world regression problem predicting vehicle fuel efficiency (MPG) using:
- Features: Cylinders, Displacement, Horsepower, Weight, Acceleration
- Architecture: 64 → 32 → 1 neurons with ReLU activation
- Optimizer: Adam with MSE loss

### Exercise 3: Multi-classification - Softmax
Neural network for multi-class classification using softmax activation for probability distribution across classes.

### Exercise 4: Multi-classification - Optimization
Model compilation with categorical crossentropy loss and Adam optimizer for multi-class problems.

### Exercise 5: Iris Classification
Classic iris species classification using:
- 4 features: sepal/petal length and width
- 3 classes: setosa, versicolor, virginica
- Architecture: 16 → 3 neurons with ReLU and softmax activation
- Test accuracy: 97%

## Dependencies

- numpy
- pandas  
- scikit-learn
- matplotlib
- tensorflow
- jupyter

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Launch Jupyter:
```bash
jupyter notebook
```

3. Open the exercise notebooks to begin learning

## Results

- **Auto MPG regression**: Test MAE of ~6.86
- **Iris classification**: Test accuracy of 97%
- Training history visualization included for monitoring convergence

This project demonstrates fundamental neural network concepts including data preprocessing, model architecture design, training optimization, and performance evaluation.
