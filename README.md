# Neural Network from Scratch — Two Moons Dataset

This repository contains an implementation of logistic regression and a fully connected neural network built from scratch using NumPy, evaluated on the Two-Moons binary classification dataset.  
The project focuses on understanding optimization behavior, learned representations, and generalization in low-dimensional non-linear problems.

---

## Problem Setup

- **Task:** Binary classification
- **Dataset:** Two-Moons (synthetic)
- **Data generation:** `sklearn.datasets.make_moons`
- **Noise:** = 0.05
- **Input dimensionality:** 2
- **Train–validation split:** Manual 80/20
- **Normalization:** Manual z-score normalization using training statistics only

All data is generated programmatically for reproducibility.

---

## Logistic Regression (Baseline)

A baseline binary classifier implemented from scratch using NumPy.

**Implementation details**
- Sigmoid activation
- Binary Cross-Entropy loss
- L2 regularization
- Batch Gradient Descent
- Manual gradient computation

**Performance**
- Training accuracy: ~50%
- Validation accuracy: ~50%
- Linear decision boundary

This establishes a linear reference point for comparison.

---

## Neural Network from Scratch

A fully connected neural network implemented without using deep learning frameworks or automatic differentiation.

### Architectures Explored
- Input layer: 2 units
- Hidden layers:
  - Single hidden layer (8 units)
-Output layer
  - 1 unit
- Activations:
  - ReLU in hidden layers
  - Sigmoid in output layer

### Training Details
- Binary Cross-Entropy loss with L2 regularization
- Full manual forward and backward propagation
- Batch Gradient Descent
- Careful handling of shapes and gradients

### Results
- Training accuracy: ≈ 0.89
- Validation accuracy: ≈ 0.85
- Final loss: ≈ 0.23

---

## Observations

- The learned decision boundary in input space remains smooth and low-curvature
- The probability surface varies gradually across the feature space

These results highlight the role of internal representations and loss-driven optimization in neural networks.

---

## TensorFlow / Keras Verification

To validate the scratch implementation, the same architectures were reimplemented using TensorFlow/Keras.

**Setup**
- Identical data preprocessing and splits
- Optimizers: SGD

**Results**
- Training accuracy: ≈ 0.87
- Validation accuracy: ≈ 0.85
- Validation loss: ≈ 0.33

Observed behavior and performance are consistent with the NumPy implementation.

---

## Visualization

- Grid-based visualization of decision boundaries and probability surfaces
- Grid normalization performed using training mean and standard deviation
- Side-by-side comparison between logistic regression and neural network outputs

Visualization is used to analyze model behavior rather than as a primary evaluation metric.

---


## Summary

This project demonstrates an end-to-end implementation of a neural network from scratch, comparative evaluation against a linear baseline, and consistency with framework-based implementations.  
The emphasis is on model behavior, optimization dynamics, and generalization in non-linear classification tasks.

---

