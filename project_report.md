
# Employee Attrition Prediction System

## 1. Project Overview

This project uses machine learning to predict employee attrition
and identify employees who may be at risk of leaving an organization.

The project uses the publicly available IBM HR Analytics Employee
Attrition dataset, a practice dataset rather than actual employee records.

## 2. Project Objectives

- Analyze employee data and attrition patterns.
- Clean and preprocess the dataset.
- Train and compare multiple machine learning models.
- Optimize the classification threshold using validation data.
- Evaluate the final model on unseen test data.
- Save a reusable machine learning model.

## 3. Dataset Information

- Total records: 1,470
- Total original features: 35
- Missing values: 0
- Duplicate records: 0
- Employees who stayed: 1,233
- Employees who left: 237

## 4. Data Preprocessing

- Removed EmployeeNumber as an identifier.
- Removed constant columns: EmployeeCount, Over18 and StandardHours.
- Separated features and target variable.
- Encoded categorical variables using One-Hot Encoding.
- Scaled numerical variables using StandardScaler.
- Used stratified train-test splitting.

## 5. Machine Learning Models

Three classification algorithms were trained and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

Logistic Regression was selected for the final model.

## 6. Final Model Performance

Classification threshold: 0.7

- Accuracy: 84.4%
- Precision: 51.2%
- Recall: 44.7%
- F1-score: 47.7%
- ROC-AUC: 80.3%
- Average Precision: 56.1%

## 7. Model Optimization

The classification threshold was selected using a separate
validation dataset to maximize the F1-score.

Best validation F1-score: 0.6173
Selected threshold: 0.7

The original test dataset was kept separate for final evaluation.

## 8. Feature Analysis

The Logistic Regression coefficients highlighted features
associated with higher or lower predicted attrition.

Important features included job role, business travel,
overtime, education field and total working years.

These are model associations and should not be interpreted
as causal relationships.

## 9. Model Deployment Preparation

The trained model was saved using Joblib.

The saved model package contains:
- Trained Logistic Regression model
- Classification threshold
- Input feature names

A reusable prediction function was also developed.

## 10. Limitations

- The dataset is a public practice dataset.
- The dataset may not represent real-world workforce patterns.
- Class imbalance affects attrition detection.
- Model predictions are not explanations of why an employee leaves.
- Predictions should not be used alone for employment decisions.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab
- GitHub
