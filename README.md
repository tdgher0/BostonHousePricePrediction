# 🏡 Boston House Price Prediction: Professional ML Pipeline

## Project Overview

This project implements a complete, professional Machine Learning pipeline to predict the median value of owner-occupied homes in the Boston area ($\text{MEDV}$, in \$1000s).

The pipeline covers the entire ML workflow, from robust data preprocessing and feature engineering to a comprehensive suite of models, advanced ensemble techniques, and hyperparameter tuning.

## Key Features

* **Comprehensive Data Preprocessing:** Outlier capping (IQR method) and log transformation for skewness correction.
* **Advanced Feature Engineering:** Creation of interaction terms and polynomial features (e.g., `RM_LSTAT`).
* **Multi-Method Feature Selection:** Combining Correlation, SelectKBest, and RFE to select an optimal feature subset.
* **Robust Modeling Suite:** Evaluation of 11 different regression models, including Linear models, SVR, and powerful Tree-based algorithms (LightGBM, Random Forest, etc.).
* **Ensemble Methods:** Implementation of **Stacking** and **Voting** Regressors for improved generalization and stability.
* **Hyperparameter Tuning:** Automated `GridSearchCV` on the best-performing model to achieve maximum accuracy.

## Performance Metrics

*(This section will be filled in with the results printed by your script, after you run it locally.)*

| Metric | Best Model (e.g., LightGBM) | Notes |
| :--- | :--- | :--- |
| **Test R² Score** | (Insert Best R² Score) | Coefficient of Determination (0 to 1, higher is better) |
| **Test RMSE** | \$(Insert RMSE)k | Root Mean Squared Error (lower is better) |
| **Test MAE** | \$(Insert MAE)k | Mean Absolute Error (average prediction error) |
| **Overfitting Score** | (Insert Overfit Score) | $\text{Train } R^2 - \text{Test } R^2$ (closer to 0 is better) |

## ⚙️ Getting Started

### Prerequisites

To run this project, you need the following libraries installed.

```bash
# Install using pip
pip install -r requirements.txt