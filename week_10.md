# Customer Churn Prediction – Project Documentation



## 1\. Project Title



Customer Churn Prediction Using Machine Learning



#### 2\. Introduction



Customer churn refers to customers who stop using a company’s service. Predicting churn helps businesses reduce customer loss and improve retention strategies.



In this project, we analyze a customer dataset and build a machine learning model to predict whether a customer will churn or not.



#### 3\. Objective



To understand customer behavior patterns



To identify factors influencing churn



To preprocess and clean the dataset



To build a machine learning pipeline



To evaluate model performance



#### 4\. Dataset Description



The dataset used: customer\_churn.csv



The dataset contains customer-related information including:



Customer demographics



Service usage details



Payment information



Tenure information



Target variable: Churn



Common Columns (Example Structure)



customerID



gender



SeniorCitizen



Partner



Dependents



tenure



PhoneService



InternetService



Contract



PaymentMethod



MonthlyCharges



TotalCharges



Churn



#### 5\. Project Workflow (7-Day Plan Implementation)

🔹 Day 1: Data Exploration



Loaded dataset using Pandas



Checked shape, data types, and missing values



Analyzed churn distribution



Observed class imbalance



🔹 Day 2: Handling Categorical Data



Applied Label Encoding for binary columns



Applied One-Hot Encoding for multi-category columns



Converted categorical data into numerical format



🔹 Day 3: Feature Scaling



Applied Min-Max Scaling



Applied Standard Scaling



Compared scaling effects on model performance



🔹 Day 4: Outlier Detection



Used IQR method to detect outliers



Used Z-score method for extreme value detection



Observed impact on numerical features



🔹 Day 5: Feature Engineering



Created new features:



Customer Lifetime Value (CLV) = MonthlyCharges × Tenure



Payment Efficiency = TotalCharges / Tenure



These features improve predictive power.



#### 🔹 Day 6: Feature Selection



Used Correlation Matrix



Used Random Forest Feature Importance



Selected most influential features affecting churn

#### 

#### 🔹 Day 7: Pipeline Creation



Built complete preprocessing pipeline



Integrated scaling + model



Trained Random Forest classifier



Tested on unseen data



6\. Model Used



Random Forest Classifier



Reasons:



Handles both numerical \& categorical data



Reduces overfitting



Provides feature importance



Good performance on structured datasets



7\. Model Evaluation



Evaluation Metrics Used:



Accuracy



Confusion Matrix



Precision



Recall



F1-Score



The model successfully predicts customer churn with good accuracy and balanced performance.



#### 8\. Key Insights



Customers with shorter tenure are more likely to churn



Higher monthly charges increase churn probability



Contract type strongly affects retention



Payment method influences churn rate



#### 9\. Conclusion



This project successfully:



Cleaned and preprocessed raw customer data



Engineered meaningful features



Built a machine learning pipeline



Predicted customer churn effectively



The model can help businesses:



Identify high-risk customers



Design targeted retention strategies



Improve overall customer satisfaction



10\. Future Improvements



Apply SMOTE for class imbalance



Use XGBoost / Gradient Boosting



Perform Hyperparameter Tuning



Deploy model using Flask/Streamlit



Create Power BI dashboard for visualization



#### ✅ Tools \& Technologies Used



Python



Pandas



NumPy



Scikit-learn



Matplotlib \& Seabornm



