# MainCrafts AI/ML Internship – Task 3
## Model Validation, Overfitting Control & Hyperparameter Tuning

This project focuses on evaluating machine learning models, identifying and controlling overfitting, applying cross-validation, and optimizing hyperparameters using the **California Housing Dataset**.

## Project Overview

The objective is to build reliable regression models and improve their predictive performance through model validation and hyperparameter tuning.

### Key Concepts Covered
- Model validation and train-test splitting
- Overfitting and underfitting analysis
- Bias-variance trade-off
- K-Fold Cross-Validation
- Hyperparameter tuning using GridSearchCV
- Hyperparameter optimization using RandomizedSearchCV
- Regression evaluation metrics: RMSE, MAE, and R²

## Dataset

**California Housing Dataset**

- 20,640 records
- 8 input features
- Target variable: Median House Value

Dataset obtained using Scikit-learn's `fetch_california_housing()`.

## Models Implemented

1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor
4. Controlled Decision Tree
5. GridSearchCV Optimized Decision Tree
6. RandomizedSearchCV Optimized Decision Tree

## Model Performance Comparison

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| RandomizedSearchCV Tree | 0.5993 | 0.4038 | 0.7259 |
| GridSearchCV Tree | 0.6340 | 0.4301 | 0.6932 |
| Controlled Decision Tree | 0.6347 | 0.4299 | 0.6926 |
| Original Decision Tree | 0.7022 | 0.4531 | 0.6237 |
| Ridge Regression | 0.7456 | 0.5332 | 0.5758 |
| Linear Regression | 0.7456 | 0.5332 | 0.5758 |

## Best Model

**RandomizedSearchCV Decision Tree Regressor**

Best hyperparameters:

- `max_depth`: 15
- `min_samples_split`: 50
- `min_samples_leaf`: 6

Performance:
- RMSE: 0.5993
- MAE
