# 🏡 Property Price Prediction Using Machine Learning

## Project Overview

This project focuses on predicting property prices using machine learning techniques.
"The target variable, PropPrice, represents property sale prices in US Dollars (USD)."
The objective is to analyze real estate data, identify important factors influencing property prices, and develop predictive models to estimate property sale prices.

The project follows an end-to-end machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, dimensionality reduction, model development, evaluation, and prediction.

## Project Objectives

- Understand and clean the real estate dataset&#x20;
- Handle missing values and outliers.
- Identify ordinal and nominal categorical variables.
- Apply appropriate categorical encoding techniques.
- Perform feature engineering.
- Conduct Exploratory Data Analysis (EDA).
- Apply feature scaling and Principal Component Analysis (PCA).
- Develop and compare machine learning regression models.
- Perform hyperparameter tuning using cross-validation.
- Evaluate model performance using MAE, RMSE, and R².
- Predict the price of a new property.

## Technologies & Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithms

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

## Model Performance Comparison

| Model                     |   MAE ($) |  RMSE ($) | R² Score |
| ------------------------- | --------: | --------: | -------: |
| Linear Regression         | 20,202.72 | 28,636.21 |   0.8515 |
| Decision Tree             | 25,278.68 | 37,932.71 |   0.7395 |
| Random Forest             | 16,089.12 | 23,867.86 |   0.8969 |
| Gradient Boosting         | 14,353.35 | 20,335.54 |   0.9251 |
| Gradient Boosting - Tuned | 14,896.94 | 20,948.00 |   0.9206 |

## Final Model Selection

Gradient Boosting was selected as the final model because it achieved the best overall test performance.

**Final Model Results:**

- MAE: $14,353.35
- RMSE: $20,335.54
- R² Score: 0.9251
- Explained Variance: Approximately 92.51%

Hyperparameter tuning was performed using cross-validation. However, the tuned model performed slightly worse than the original Gradient Boosting model, so the original model was retained.

## Exploratory Data Analysis

EDA was performed to understand property price distributions and relationships between property characteristics and sale prices.

Key analyses included:

- Property price distribution.
- Living area and property price relationships.
- Exterior and overall quality analysis.
- Feature importance analysis.
- Actual versus predicted price analysis.
- Residual analysis.

## Principal Component Analysis (PCA)

PCA was applied to reduce dimensionality while retaining approximately 95% of the variance.

A total of 135 principal components explained approximately 95.05% of the variance.

## Feature Importance

The Gradient Boosting model identified important predictors of property prices.

Key features included:

- OverallQual
- GrLivArea
- BasementCars
- BsmntFinSty1
- BsmntSqFtage
- 1stFlrSF
- 2ndFlrSF
- ExterQual
- BsmntFinish
- PropertySize

## Project Files

| File                                                    | Description                                 |
| ------------------------------------------------------- | ------------------------------------------- |
| `Property_Price_Prediction.ipynb`                       | Complete Python implementation and analysis |
| `Property_Price_Prediction_Project_Summary_Report.docx` | Detailed project report                     |
| `Property_data.csv`                                     | Dataset used for analysis                   |
| `requirements.txt`                                      | Python dependencies                         |

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Property_Price_Prediction.ipynb`.
5. Run the notebook cells sequentially.

Ensure that `Property_data.csv` is in the same directory as the notebook.

## Key Learning Outcomes

- Data cleaning and preprocessing.
- Ordinal and nominal categorical encoding.
- Feature engineering and exploratory data analysis.
- Feature scaling and dimensionality reduction.
- Regression model development and evaluation.
- Cross-validation and hyperparameter tuning.
- Model interpretation and prediction analysis.

## Author

**Muskan Malviya**

Data Analysis | Machine Learning | Python

