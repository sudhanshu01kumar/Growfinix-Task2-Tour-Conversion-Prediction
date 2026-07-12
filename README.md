# Tour Enquiry Conversion Prediction (Classification)

## Overview

This project predicts whether a tour enquiry will convert into a paid booking using machine learning classification techniques. The model utilizes enquiry information such as text length, submission time, and demographic features to classify whether a customer is likely to convert.

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- Joblib
- Jupyter Notebook


## Features Used

The classification model uses the following features:

- Enquiry Text
- Text Length
- Submission Time
- Submission Hour
- Age
- Gender
- City
- Occupation
- Monthly Income
- Travel Type
- Budget
- Previous Bookings 

## Workflow

1. Load Dataset
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Engineering
5. Encode Categorical Variables
6. Train-Test Split
7. Handle Class Imbalance using SMOTE
8. Train Logistic Regression
9. Train Random Forest Classifier
10. Compare Models
11. Select Best Model
12. Save Model
13. Save Evaluation Metrics

## Models Used

- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report

## Class Imbalance Handling

SMOTE is applied to balance the training dataset before model training.

## Output

The project generates:

- Trained Model (`model.pkl`)
- Performance Metrics (`metrics.txt`)
