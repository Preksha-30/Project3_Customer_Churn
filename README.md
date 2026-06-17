# Customer Churn Prediction Using Machine Learning

## Project Overview

This project focuses on predicting customer churn using the IBM Telco Customer Churn dataset. Customer churn refers to customers leaving a company's services. The goal of this project is to analyze customer behavior and build machine learning models that can predict whether a customer is likely to churn.

## Objectives

* Understand customer churn patterns.
* Perform data cleaning and preprocessing.
* Analyze customer behavior using visualizations.
* Build and compare machine learning models.
* Predict whether a customer will stay or leave the company.

## Dataset

* Dataset: IBM Telco Customer Churn Dataset
* Total Records: 7043
* Features: 21
* Target Variable: Churn (Yes/No)

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook / Google Colab

## Data Preprocessing

* Handled missing values in TotalCharges.
* Converted data types where necessary.
* Removed unnecessary columns such as customerID.
* Encoded categorical variables using Label Encoding.
* Split the dataset into training and testing sets.

## Exploratory Data Analysis (EDA)

The following analyses were performed:

* Customer Churn Distribution
* Gender vs Churn Analysis
* Contract Type vs Churn Analysis
* Correlation Analysis
* Customer Behavior Trends

## Machine Learning Models Used

### 1. Logistic Regression

Used for binary classification and achieved the highest accuracy.

### 2. Random Forest Classifier

Used as an ensemble learning model for churn prediction.

## Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 81.62%   |
| Random Forest       | 79.56%   |

## Key Insights

* Customers with month-to-month contracts showed higher churn rates.
* Customers with longer tenure were less likely to leave.
* Most customers remained with the company, while approximately 26.5% churned.
* Contract type significantly influenced customer retention.

## Conclusion

This project successfully predicts customer churn using machine learning techniques. Logistic Regression achieved the best performance with an accuracy of 81.62%. The insights generated from the analysis can help businesses identify at-risk customers and improve customer retention strategies.

## Future Improvements

* Use advanced machine learning algorithms such as XGBoost.
* Perform feature engineering for better prediction accuracy.
* Deploy the model as a web application.
* Implement customer retention recommendation systems.
