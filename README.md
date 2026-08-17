# 💳 Credit Scoring Model using Machine Learning

## Project Description

The **Credit Scoring Model** is an end-to-end machine learning project designed to predict whether a customer is **creditworthy** or **likely to default on a loan** based on their financial history and credit behavior. This project simulates a real-world banking and fintech risk assessment system by analyzing customer attributes such as income, debt ratio, age, credit utilization, late payment history, and the number of open credit accounts.

The project follows the complete machine learning lifecycle, including **data preprocessing, exploratory data analysis (EDA), feature engineering, model development, hyperparameter tuning, explainable AI, and model deployment preparation**. Multiple classification algorithms are trained and compared to identify the best-performing model using industry-standard evaluation metrics.

## Problem Statement

Banks and financial institutions receive thousands of loan applications every day. Approving loans without proper risk assessment can lead to significant financial losses due to customer defaults. The objective of this project is to build a predictive model that accurately classifies customers into:

* **0 — Creditworthy:** Low probability of default
* **1 — High Credit Risk:** High probability of default

This enables lenders to make data-driven and reliable loan approval decisions.

## Dataset Information

The project uses the **Give Me Some Credit** dataset from Kaggle, which contains historical customer credit records.

**Dataset Features include:**

* Revolving Credit Utilization
* Customer Age
* Monthly Income
* Debt Ratio
* Number of Open Credit Lines
* Real Estate Loans
* Number of Dependents
* Late Payment History (30–59, 60–89, 90+ Days)

The target variable is **`SeriousDlqin2yrs`**, representing whether the customer experienced serious delinquency within two years.

## Machine Learning Workflow

### 1. Data Collection

The dataset is imported from Kaggle and loaded into Google Colab using Pandas.

### 2. Data Cleaning

* Removed unnecessary ID column
* Handled missing values using median imputation
* Verified data types and null values

### 3. Exploratory Data Analysis (EDA)

Performed detailed visualization to understand customer behavior:

* Credit risk distribution
* Income distribution
* Age analysis
* Correlation heatmap
* Outlier detection using boxplots

### 4. Feature Engineering

Created new intelligent financial features to improve prediction accuracy:

* **TotalLatePayments**
* **IncomePerDependent**
* **DebtIncomeRatio**

These engineered features provide better representation of customer financial health.

### 5. Model Development

The following classification algorithms were implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* XGBoost Classifier

### 6. Hyperparameter Tuning

Optimized the Random Forest model using **GridSearchCV** and **RandomizedSearchCV** to improve ROC-AUC performance while reducing overfitting.

### 7. Model Evaluation

Each model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix
* ROC Curve

The best-performing model was selected based on ROC-AUC and overall classification performance.

### 8. Explainable AI (SHAP)

To improve model transparency, **SHAP (SHapley Additive Explanations)** was used to identify which financial factors most influenced the prediction. This makes the model more interpretable for real-world financial applications.

## Technologies Used

* **Programming:** Python
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn, XGBoost
* **Explainable AI:** SHAP
* **Model Serialization:** Joblib
* **Platform:** Google Colab

## Key Features

* End-to-end ML pipeline
* Advanced feature engineering
* Multiple model comparison
* Hyperparameter optimization
* Explainable AI with SHAP
* Credit risk probability prediction
* Deployment-ready saved model (`.pkl`)

## Project Outcome

The final model successfully predicts customer credit risk by analyzing financial behavior and generates both a **classification (Creditworthy / High Risk)** and a **risk probability score**. This project demonstrates practical applications of machine learning in banking, finance, loan approval systems, and credit risk management, making it suitable for academic, internship, and portfolio purposes.
