# Morphological Variety Classification

A comparative machine learning study evaluating tree-based ensembles and maximum-margin classifiers for botanical species identification.

## 📌 Executive Summary

Accurately classifying agricultural products based on physical characteristics is a critical component of automated quality control and sorting systems. This project utilizes the **Raisin Dataset** to differentiate between two distinct raisin varieties (Kecimen and Besni) purely based on their geometric and morphological features. We evaluate and contrast the performance of **Decision Trees, Random Forests, and Support Vector Machines (SVM)** to determine the optimal classification strategy.

## 🛠️ Technical Architecture

- **Exploratory Data Analysis (EDA)**: Statistical profiling and distribution analysis of morphological features.
- **Data Standardization**: Uniform scaling of geometric measurements using `StandardScaler` to ensure unbiased distance calculations for SVM kernels.
- **Algorithm Implementation & Tuning**:
  - **Decision Trees**: Baseline non-linear classification with depth-pruning to mitigate overfitting.
  - **Random Forests**: Ensemble bagging techniques to reduce model variance and improve generalization on unseen data.
  - **Support Vector Machines (SVM)**: Maximum-margin classification leveraging varied kernel functions (Linear, RBF, Poly) and hyperparameter grids (`C`, `gamma`).
- **Bias-Variance Tradeoff Analysis**: Rigorous comparison of training versus validation performance to identify and resolve model overfitting.

## 📊 Dataset Insights

The dataset consists of 900 high-resolution imaging records, partitioned into 721 training and 179 testing samples.

- **Morphological Features**: 
  - `Area`, `ConvexArea` (Pixel counts)
  - `MajorAxisLength`, `MinorAxisLength` (Dimensionality)
  - `Eccentricity`, `Extent`, `Perimeter` (Shape descriptors)
- **Target Variable**: Binary class indicating raisin variety (0 = Kecimen, 1 = Besni).

## 🚀 Key Results & Business Impact

* **Overfitting Mitigation**: The baseline Decision Tree exhibited high variance, achieving 100% training accuracy but failing to generalize. This was successfully mitigated by transitioning to a Random Forest ensemble.
* **Kernel Optimization**: The SVM model, when finely tuned, provided highly competitive decision boundaries, demonstrating the efficacy of margin-based classification on standardized continuous data.
* **Model Selection**: The project highlights the necessity of hyperparameter tuning (`max_depth` for trees, `kernel/C/gamma` for SVMs) to build robust, production-ready classifiers.

## 💻 Tech Stack

- **Language**: Python 3.x
- **Libraries**: `scikit-learn`, `pandas`, `numpy`, `matplotlib`
- **Methodologies**: Support Vector Machines, Random Forests, Decision Trees, Hyperparameter Grid Search, Feature Standardization

---
*Developed as part of the ML for Decision Making coursework at UCLA.*
