# Cardio Risk Prediction

## Overview

Cardiovascular disease is one of the leading causes of mortality worldwide. Early identification of high-risk patients can help healthcare providers take preventive measures and improve patient outcomes.

This project develops a machine learning pipeline to predict whether a patient is at risk of cardiovascular disease using demographic, lifestyle, and clinical measurements.

---

## Business Objective

The goal is to build a predictive model that can assist healthcare professionals in identifying patients who may be at increased risk of cardiovascular disease.

The model prioritizes early detection while maintaining reasonable predictive performance.

---

## Dataset

The dataset contains approximately 70,000 patient records with the following information:

### Numerical Features
- Age
- Height
- Weight
- Systolic Blood Pressure (ap_hi)
- Diastolic Blood Pressure (ap_lo)

### Categorical Features
- Gender
- Cholesterol Level
- Glucose Level
- Smoking Status
- Alcohol Consumption
- Physical Activity

### Target Variable
- cardio
  - 0 = No Cardiovascular Disease
  - 1 = Cardiovascular Disease

---

## Project Workflow

### 1. Data Cleaning

- Removed irrelevant ID columns
- Filtered unrealistic blood pressure values
- Converted age from days to years
- Converted height from centimeters to meters
- Corrected data types for categorical variables

### 2. Exploratory Data Analysis (EDA)

Performed:

- Univariate analysis
- Bivariate analysis
- Correlation analysis
- Class balance assessment
- Target likelihood analysis

### Key Findings

- Dataset is nearly balanced
- Age is strongly associated with cardiovascular disease
- Elevated cholesterol significantly increases risk
- Higher blood pressure is associated with positive cases
- Physical inactivity shows increased disease prevalence

---

### 3. Feature Engineering

#### BMI Creation

BMI was calculated using:

BMI = Weight / Height²

#### Feature Reduction

- Dropped Height and Weight after creating BMI
- Reduced redundancy and multicollinearity

#### Encoding

Applied one-hot encoding to categorical variables.

#### Scaling

Applied MinMaxScaler to numerical features.

---

## Models Evaluated

### 1. Linear Support Vector Machine (SVM)

Why?

- Effective for binary classification
- Performs well on scaled datasets
- Strong baseline model

### 2. Decision Tree Classifier

Why?

- Highly interpretable
- Captures non-linear relationships
- Useful for healthcare decision support

---

## Hyperparameter Tuning

Decision Tree parameters optimized using GridSearchCV with 5-fold cross-validation.

### Parameters Tuned

- max_depth
- min_samples_split
- min_samples_leaf
- max_features

### Best Parameters

```python
{
    'max_depth': 7,
    'max_features': None,
    'min_samples_leaf': 8,
    'min_samples_split': 2
}
