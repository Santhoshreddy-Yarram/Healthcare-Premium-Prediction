# Healthcare Premium Prediction (Regression)

## Project Overview

This project aims to develop machine learning regression models to predict annual healthcare insurance premiums based on demographic, financial, medical, and lifestyle-related information.

The project implements an end-to-end machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, statistical analysis, model training, hyperparameter optimization, and residual error analysis.

## Project Objectives

- Analyze factors influencing healthcare insurance premiums.
- Perform data cleaning and exploratory data analysis.
- Develop medical risk scores through feature engineering.
- Identify and address multicollinearity.
- Train and compare multiple regression models.
- Optimize model performance through hyperparameter tuning.
- Identify customer segments associated with high prediction errors.

## Dataset

The original dataset (`premiums.xlsx`) contains **50,000 records and 13 columns**.

| Feature | Description |
|---|---|
| Age | Age of the customer |
| Gender | Gender of the customer |
| Region | Geographical region |
| Marital Status | Marital status |
| Number of Dependants | Number of dependants |
| BMI Category | Body mass index category |
| Smoking Status | Smoking habits |
| Employment Status | Employment category |
| Income Level | Income category |
| Income Lakhs | Annual income in lakhs |
| Medical History | Existing medical conditions |
| Insurance Plan | Bronze, Silver, or Gold |
| Annual Premium Amount | Target variable |

After data cleaning and outlier treatment, **49,908 records** were retained for model development.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Statsmodels
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Standardized column names.
- Identified and removed missing values.
- Checked for duplicate records.
- Corrected negative values in the number of dependants.
- Removed unrealistic age values.
- Applied quantile-based outlier treatment to income.
- Standardized inconsistent categorical values in smoking status.

### 2. Exploratory Data Analysis (EDA)

- Univariate and bivariate analysis.
- Numerical and categorical feature analysis.
- Distribution analysis using histograms and boxplots.
- Relationship analysis between independent variables and insurance premiums.
- Visualization of patterns and outliers.

### 3. Feature Engineering

- Developed medical risk scores based on existing health conditions.
- Normalized medical risk scores to a range of 0–1.
- Applied ordinal encoding to ordered categorical variables.
- Applied one-hot encoding to nominal categorical variables.
- Performed numerical feature scaling using MinMaxScaler.

### 4. Feature Selection

- Applied Variance Inflation Factor (VIF) analysis to identify multicollinearity.
- Removed redundant income-level information.
- Retained 17 input features for model training.

### 5. Model Training

The processed dataset was divided into training and testing sets using a 70:30 split.

| Dataset | Number of Samples |
|---|---:|
| Training Set | 34,935 |
| Testing Set | 14,973 |

The following machine learning regression algorithms were implemented:

- Linear Regression
- Ridge Regression
- XGBoost Regression

### 6. Hyperparameter Optimization

XGBoost was optimized using RandomizedSearchCV with 3-fold cross-validation and R² as the scoring metric.

The best hyperparameters obtained were:

| Hyperparameter | Optimal Value |
|---|---:|
| n_estimators | 50 |
| max_depth | 5 |
| learning_rate | 0.1 |

Best cross-validation R² score: **0.9809**

### 7. Model Evaluation

The regression models were evaluated using the following metrics:

- R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Model Performance

| Model | Test R² | Test RMSE |
|---|---:|---:|
| Linear Regression | 0.9281 | 2,272.80 |
| Ridge Regression | 0.9281 | 2,272.81 |
| XGBoost Regression (Initial) | 0.9782 | 1,250.23 |

XGBoost demonstrated superior predictive performance, reducing RMSE by approximately **45%** compared with Linear Regression.

Hyperparameter optimization achieved a best cross-validation R² score of **0.9809**.

## Feature Importance Analysis

Feature importance analysis was performed using:

- Regression coefficients from Linear Regression.
- Feature importance scores from XGBoost.

This analysis was used to understand the contribution of individual features to healthcare premium predictions.

## Residual Error Analysis

Despite achieving a high R² score, further error analysis was conducted using the optimized XGBoost model to assess prediction reliability.

| Error Analysis Metric | Result |
|---|---:|
| Total test samples | 14,973 |
| Predictions with absolute percentage error above 10% | 4,487 |
| Percentage of high-error predictions | 29.97% |
| Predictions with absolute percentage error above 50% | 549 |

Further investigation revealed that high prediction errors were concentrated predominantly among younger customers, particularly those below 25 years of age.

This highlights the importance of evaluating individual prediction errors rather than relying solely on aggregate performance metrics.

## Key Findings

- XGBoost outperformed Linear Regression and Ridge Regression.
- Feature engineering transformed medical history into numerical risk scores.
- VIF analysis helped identify redundant features.
- Hyperparameter tuning achieved a cross-validation R² score of 0.9809.
- Residual error analysis identified younger customers as a challenging prediction segment.
- A high overall R² score does not necessarily guarantee reliable predictions across all customer segments.

## Future Improvements

- Develop separate regression models for different age groups.
- Investigate additional features relevant to younger customers.
- Implement SHAP for model explainability.
- Integrate preprocessing and model training into a Scikit-learn Pipeline to prevent data leakage.
- Evaluate the optimized model using independent datasets.

## How to Run the Project

1. Clone the repository.
2. Install the required Python libraries.
3. Ensure that `premiums.xlsx` is available in the project directory.
4. Open `ml_premium_prediction.ipynb` using Jupyter Notebook.
5. Execute all notebook cells sequentially.

## Acknowledgements

This project was completed as part of the Codebasics Machine Learning course through hands-on implementation of data analysis, feature engineering, regression modelling, hyperparameter optimization, and model evaluation.
