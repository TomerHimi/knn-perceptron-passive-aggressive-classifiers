# KNN, Perceptron & Passive-Aggressive Classifiers

## Overview

An implementation of three classification algorithms using Python and NumPy, applied to a wine dataset. The project explores distance-based classification and multiclass linear classifiers through K-Nearest Neighbors (KNN), Perceptron, and Passive-Aggressive algorithms.

## Methodology

- Encoding categorical wine type labels (red/white) into numerical values and applying Min-Max normalization to input features.
- Implementing nearest-neighbor classification using Euclidean distance.
- Implementing a multiclass Perceptron with iterative weight updates over 100 epochs.
- Implementing a multiclass Passive-Aggressive algorithm with adaptive weight updates.
- Training the classifiers on labeled wine data, generating predictions for unseen test samples, and comparing their results.

## Usage

Run from the repository root, providing the training features file, training labels file, and test features file: `python code.py train_x.txt train_y.txt test_x.txt`. The script prints the predicted class for each test sample using all three classifiers (KNN, Perceptron, and Passive-Aggressive).
