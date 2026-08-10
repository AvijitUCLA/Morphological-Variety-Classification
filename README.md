# Raisin Classification

Classifying raisin varieties (Kecimen vs. Besni) from geometric and shape-related measurements using Decision Trees, Random Forests, and Support Vector Machines.

## Overview

This project uses the Raisin Dataset to build and compare multiple classification models for distinguishing between two raisin varieties based on physical characteristics.

The analysis covers:
- **Exploratory Data Analysis** — histograms and feature distribution analysis
- **Data Preprocessing** — standardization of all features using StandardScaler
- **Decision Tree Classifier** — baseline tree model with default parameters
- **Random Forest Classifier** — ensemble method for improved prediction
- **Support Vector Machine (SVM)** — classification with multiple kernel types
- **Hyperparameter Tuning** — tuning max_depth for trees and kernel/C/gamma for SVM
- **Model Evaluation** — accuracy, precision, recall, ROC curves, and AUC comparisons
- **Bias-Variance Analysis** — comparing training vs. validation performance
- **Test Set Prediction** — applying the best model to unseen test data

## Dataset

| File | Description | Samples |
|---|---|---|
| data/raisin_train.csv | Training set (features + target) | 721 |
| data/raisin_test.csv | Test set (features only) | 179 |

### Features

| Feature | Description |
|---|---|
| Area | Number of pixels within the raisin boundary (integer) |
| MajorAxisLength | Length of the longest axis (continuous) |
| MinorAxisLength | Length of the shortest axis (continuous) |
| Eccentricity | How elongated the raisin shape is (continuous) |
| ConvexArea | Pixels in the convex hull of the raisin (integer) |
| Extent | Ratio of raisin area to bounding box area (continuous) |
| Perimeter | Length of the raisin boundary (continuous) |

### Target

| Target | Description |
|---|---|
| Class | Kecimen (0) or Besni (1) |

## Project Structure

`
raisin-classification/
├── README.md
├── .gitignore
├── Exercise_2_Group15.ipynb   # Completed analysis notebook
└── data/
    ├── raisin_train.csv       # Training data
    └── raisin_test.csv        # Test data
`

## Key Findings

- **Decision Tree** with default parameters shows high variance (overfitting) — perfect training accuracy but lower validation accuracy
- **Random Forest** reduces variance compared to a single Decision Tree
- **SVM** with tuned hyperparameters provides competitive performance
- Tuning max_depth for tree-based models helps control overfitting

## Tech Stack

- Python 3
- NumPy / Pandas
- Matplotlib
- scikit-learn (DecisionTreeClassifier, RandomForestClassifier, SVC, StandardScaler)

## Course

UCLA — ML for Decision Making
