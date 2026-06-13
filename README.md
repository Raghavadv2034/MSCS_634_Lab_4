# Lab 4: Regression Analysis with Regularization Techniques

**Name:** Your Name 
**Course:** MSCS 634 – Data Mining Concepts 
**Lab Title:** Regression Analysis with Linear, Polynomial, Ridge, and Lasso Regression 

---

##  Project Overview

This project explores multiple regression techniques using the **Diabetes dataset from scikit-learn**. The main objective is to evaluate and compare different regression models, including:

- Simple Linear Regression 
- Multiple Linear Regression 
- Polynomial Regression 
- Ridge Regression (L2 Regularization) 
- Lasso Regression (L1 Regularization) 

The study focuses on predicting disease progression based on physiological variables and analyzing how regularization improves model performance and reduces overfitting.

---

##  Dataset Description

The dataset used is the **Diabetes dataset** from `sklearn.datasets`.

- **Shape:** (442, 10)
- **Features:** 10 numerical medical variables (e.g., BMI, blood pressure, age, etc.)
- **Target Variable:** Continuous value representing disease progression
- **No missing values** in the dataset

### Sample Features:
- age 
- sex 
- bmi 
- bp (blood pressure) 
- s1–s6 (blood serum measurements) 

The dataset is standardized, meaning all features are already scaled.

---

##  Methodology

The analysis was performed in the following stages:

### 1. Simple Linear Regression
- Uses a single feature (`bmi`) to predict disease progression.
- Serves as a baseline model.

### 2. Multiple Linear Regression
- Uses all available features.
- Captures more relationships between predictors and target variable.

### 3. Polynomial Regression
- Extends linear regression using polynomial features (degree = 2).
- Introduces non-linearity but may increase risk of overfitting.

### 4. Ridge Regression (L2 Regularization)
- Penalizes large coefficients using L2 norm.
- Helps reduce overfitting and improves generalization.

### 5. Lasso Regression (L1 Regularization)
- Performs feature selection by shrinking some coefficients to zero.
- Encourages simpler and more interpretable models.

---

## Model Performance Summary

| Model                      | MAE     | RMSE    | R² Score |
|---------------------------|---------|---------|----------|
| Simple Linear Regression  | 52.26   | 63.73   | 0.233    |
| Multiple Regression       | 42.79   | 53.85   | 0.453    |
| Polynomial Regression     | 52.38   | 63.91   | 0.229    |
| Ridge Regression          | 42.81   | 53.78   | 0.454    |
| Lasso Regression          | 42.80   | 53.71   | 0.456    |

---

## Key Findings

- **Multiple regression significantly improves performance** compared to simple linear regression.
- **Polynomial regression did not improve results**, indicating potential overfitting.
- **Ridge and Lasso regression achieved the best performance**, showing the importance of regularization.
- Lasso slightly outperformed Ridge, suggesting some features may be less relevant.
- Regularization stabilizes model performance in high-dimensional datasets like this one.

---

## Insights

- BMI alone is not sufficient to explain disease progression effectively.
- Combining multiple physiological features improves predictive accuracy.
- Regularization techniques are essential when dealing with multiple correlated features.
- The dataset shows moderate predictability (best R² ≈ 0.456), meaning other unmeasured factors may influence disease progression.

---

## Challenges Faced

- Polynomial regression introduced complexity without improving performance.
- Feature scaling was necessary for Ridge and Lasso models.
- Ensuring fair comparison required consistent train-test splits across models.

---

##  Tools & Libraries Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

##  Conclusion

This lab demonstrates that increasing model complexity does not always improve performance. While multiple regression improved predictive accuracy, polynomial regression showed diminishing returns. Ridge and Lasso regression provided the most stable and reliable results, highlighting the importance of regularization in machine learning models.

---

## References

- Scikit-learn Documentation: https://scikit-learn.org 
- Hastie, Tibshirani, Friedman – *The Elements of Statistical Learning* 
- Data Mining Concepts and Techniques – Chapter 7 (Regression) 
- Data Mining with Python – Chapter 7 (Regression)
