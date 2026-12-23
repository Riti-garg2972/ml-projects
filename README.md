# Machine Learning Projects: Customer Churn & Bike Rental Prediction

This repository contains two machine learning projects focused on classification and regression.

## 1. Customer Churn Prediction

### Objective
Predict whether a telecom customer is likely to leave the service based on customer information and service usage.

### Dataset
[Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

### Data Preprocessing
- Removed the customer ID column as it does not provide predictive information.
- Converted `TotalCharges` to a numeric format.
- Handled 11 missing values in `TotalCharges`.
- Applied encoding to categorical features.
- Used one-hot encoding to transform categorical variables into numerical features.

### Model and Results
- Accuracy: approximately 77%

**Note:** Add the exact algorithm(s) you used here.

## 2. Bike Rental Prediction

### Objective
Predict the number of bike rentals using historical rental and environmental data.

### Dataset
[UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

### Data Preprocessing
- Explored the dataset and its features.
- Used `cnt` as the prediction target.
- Experimented with removing the `dteday` feature to understand its impact on model performance.

### Results
| Experiment | R² Score | MSE |
|---|---:|---:|
| Before removing `dteday` | 0.97 | 303.95 |
| After removing `dteday` | 0.80 | To be added |

**Note:** Add the exact regression algorithm and verify the evaluation metrics.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Key Learnings
- Data cleaning and preprocessing
- Handling missing values
- Encoding categorical variables
- Feature selection and experimentation
- Classification and regression
- Model evaluation
