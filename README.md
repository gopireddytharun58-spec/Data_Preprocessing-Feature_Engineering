### 📊 Customer Churn 

### Project Overview

Customer churn refers to customers who stop using a company's service. This project aims to analyze customer data and build a machine learning model to predict whether a customer will churn.

By identifying high-risk customers, businesses can take preventive actions and improve customer retention.

### Objective

Understand customer behavior patterns

Perform data preprocessing and cleaning

Apply feature engineering techniques

Select important features

Build an end-to-end machine learning pipeline

Predict customer churn accurately

Dataset Information

Dataset File: customer_churn.csv

The dataset contains customer-related information such as:

Customer demographics

Account details

Service subscription information

Payment details

Tenure information

Target variable: Churn

Important Columns
Column Name	Description
customerID	Unique customer identifier
gender	Customer gender
SeniorCitizen	Whether customer is senior citizen
Partner	Has partner or not
Dependents	Has dependents or not
tenure	Number of months with company
PhoneService	Whether phone service is active
InternetService	Type of internet service
Contract	Contract type
PaymentMethod	Payment method used
MonthlyCharges	Monthly bill amount
TotalCharges	Total bill amount
Churn	Target variable (Yes/No)
🛠️ Project Workflow
### Day 1: Data Exploration

Loaded dataset

Checked data types and missing values

Analyzed churn distribution

### Day 2: Handling Categorical Data

Applied Label Encoding

Applied One-Hot Encoding

### Day 3: Feature Scaling

Min-Max Scaling

Standard Scaling

### Day 4: Outlier Detection

IQR Method

Z-Score Method

### Day 5: Feature Engineering

Created Customer Lifetime Value (CLV)

Created Payment Efficiency feature

### Day 6: Feature Selection

Correlation analysis

Random Forest feature importance

### Day 7: Pipeline Creation

Built complete preprocessing + modeling pipeline

Trained Random Forest model

Evaluated performance

### Model Used

Random Forest Classifier

Evaluation Metrics:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

### Key Insights

Customers with short tenure are more likely to churn

Higher monthly charges increase churn risk

Contract type strongly affects churn

Certain payment methods have higher churn rates

### Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

