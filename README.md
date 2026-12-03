# KNN, Perceptron & Passive-Aggressive Classification

## Overview

An implementation of three classification algorithms using Python and NumPy, applied to a wine dataset.
The project explores distance-based classification and multiclass linear classifiers through K-Nearest Neighbors (KNN), Perceptron, and Passive-Aggressive algorithms.

## Methodology

- Converting categorical wine type labels (red/white) into numerical values using label encoding.
- Applying Min-Max normalization to numerical features.
- Implementing nearest-neighbor classification using Euclidean distance.
- Implementing a multiclass Perceptron with iterative weight updates over 100 epochs.
- Implementing a multiclass Passive-Aggressive algorithm with adaptive weight updates.
- Training the classifiers on labeled wine data and generating predictions for unseen test samples.
- Comparing classification predictions across the three algorithms.
