Project Title: House Price Prediction using Linear Regression

---

Badges
![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

Overview
This project builds a baseline machine learning model using Linear Regression to predict house prices from structured tabular data. 
The goal is to establish a strong, interpretable starting point and understand the limitations of linear models in real-world datasets.

---

Dataset Description
The dataset used is the Ames Housing dataset, which contains detailed information about residential homes.

Key Information

* Training samples: 1460
* Test samples: 1459
* Target variable: SalePrice
* Feature types: Numerical and categorical

Feature Categories

* Property characteristics: OverallQual, GrLivArea, LotArea
* Location: Neighborhood, Condition1
* Amenities: GarageType, FireplaceQu, PoolQC
* Temporal: YearBuilt, YearRemodAdd


Project Workflow

1. Data Loading
2. Target Transformation (log1p)
3. Missing Value Handling
4. Skewness Correction
5. Categorical Encoding (One-Hot)
6. Feature Scaling
7. Model Training
8. Cross-Validation

---

Data Preprocessing

* Numerical missing values filled using median
* Categorical missing values replaced with “None”
* Skewed features transformed using log1p
* One-hot encoding applied to categorical variables
* Robust scaling used to reduce effect of outliers

---

Model: Linear Regression

Description
Linear regression models the relationship between features and the target variable as a linear combination.

---

Performance

Evaluation Metric: Root Mean Squared Error (RMSE, log scale)

* Baseline RMSE: ~0.20 (approx)
* Improved RMSE with regularization: ~0.18–0.19

---

Prediction Pipeline

* Train model on processed training data
* Generate predictions on test data
* Apply inverse log transformation using expm1
* Export results as CSV for submission



Key Learnings

* Importance of preprocessing in tabular data
* Handling skewness significantly improves performance
* Linear models are interpretable but limited
* Regularization is critical to avoid overfitting

---

Future Improvements

* Feature selection and dimensionality reduction
* Nonlinear models for better performance
* Ensemble methods for improved accuracy

---

How to Run

1. Clone the repository
2. Install dependencies
3. Run the training script
4. Generate predictions

---

Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn

---

