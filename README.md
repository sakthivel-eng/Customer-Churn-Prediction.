# Customer Churn Prediction Using Machine Learning

## Project Overview
This project focuses on predicting customer churn in a telecommunications company using machine learning algorithms.

Customer churn occurs when customers stop using a company's services. The goal of this project is to identify customers who are likely to leave so that businesses can take appropriate customer retention actions.

## Business Problem
Telecommunication companies face customer loss due to various reasons. Predicting customer churn helps businesses understand customer behavior and improve customer retention.

## Dataset
- Dataset: IBM Telco Customer Churn
- Original records: 7,043
- Features: 21 columns
- Target variable: Churn
- Target classes:
  - 0 – Customer stayed
  - 1 – Customer churned

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning
- Checked missing values and duplicate records.
- Converted TotalCharges into numeric format.
- Handled 11 missing TotalCharges values.
- Prepared the cleaned dataset for analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer churn distribution.
- Studied churn by contract type and tenure.
- Analyzed monthly charges and total charges.
- Explored internet service and payment methods.
- Identified patterns associated with customer churn.

### 3. Data Preprocessing
- Separated input features and target variable.
- Removed customerID.
- Converted categorical variables using One-Hot Encoding.
- Split the dataset into 80% training and 20% testing.
- Applied StandardScaler to numerical features.

### 4. Machine Learning Algorithms
Implemented and evaluated four classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest

### 5. Model Evaluation

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 80.70% |
| KNN | 78.00% |
| Decision Tree | 72.53% |
| Random Forest | 78.50% |

Logistic Regression achieved the highest accuracy among the four tested models.

### 6. Hyperparameter Tuning
- Used GridSearchCV.
- Applied 5-fold Stratified Cross-Validation.
- Tuned the Logistic Regression C parameter.
- Best parameter: C = 100.
- Best cross-validation F1-score: 59.74%.

The tuned model did not outperform the original Logistic Regression model on the test dataset.

### 7. Feature Importance
Used Logistic Regression coefficients to identify influential features.

Important features included:
- Contract type
- Customer tenure
- Internet service
- Total charges
- Payment method

### 8. New Customer Prediction
Used the trained Logistic Regression model to predict churn for a new customer.

Example prediction:
- Churn probability: 64.89%
- Stay probability: 35.11%
- Prediction: Customer is likely to churn.

## Model Files
- customer_churn_model.pkl
- customer_churn_scaler.pkl
- customer_churn_columns.pkl

## Conclusion
This project demonstrates an end-to-end customer churn prediction workflow, including data cleaning, exploratory data analysis, preprocessing, machine learning model training, evaluation, hyperparameter tuning, feature analysis, and prediction for new customers.

Logistic Regression achieved the best overall performance among the four evaluated algorithms, with 80.70% accuracy.
