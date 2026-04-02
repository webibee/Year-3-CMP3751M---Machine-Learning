# Machine Learning Classifiers
- Course: CMP3751M – Machine Learning
- Institution: University of Lincoln
- Grade Received: 75%
- Language: Python 3
- Libraries: numpy, pandas, sklearn (evaluation only), math, collections
- Tools: Jupyter notebook 

# Overview
This project implements two classification algorithms from scratch without using ML library implementations:
- k-Nearest Neighbours (kNN) – A distance-based lazy learner
- Decision Tree – An interpretable tree-based classifier using information gain

The implementations are applied to two real-world datasets:
- Battery Crystal System Classification (numerical features only)
- Forest Cover Type Prediction (mixed numerical and categorical features)

All models are evaluated using accuracy, precision, recall, and Cohen's Kappa metrics.

# Key Features
Dataset Statistics (Task 1)
- class_probabilities() – Calculates class frequencies in a dataset
- most_common_class() – Returns the majority class label

k-Nearest Neighbours (Task 2)
- euclidean_distance() – L2 distance metric implementation
- knn class – Complete kNN classifier with:
  - Configurable k (number of neighbours)
  - Custom distance function support
  - Majority voting with tie-breaking

Decision Tree (Task 3)
- entropy() – Shannon entropy calculation for class probabilities
- information_gain() – Measures reduction in entropy after a split
- DecisionTree class – Full decision tree implementation with:
  - Numerical and categorical feature support
  - Configurable max_depth and min_samples_per_node
  - Recursive tree building with best-split selection
  - Information gain maximisation for split selection

Model Evaluation (Task 4)
- evaluate() – Comprehensive classification metrics:
  - Overall accuracy
  - Per-class precision
  - Per-class recall
  - Cohen's Kappa (inter-rater agreement)
