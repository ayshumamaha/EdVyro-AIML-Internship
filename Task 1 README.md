# Churn Data Exploration and Baseline Model

## Project Overview

This project focuses on exploring customer churn data for a fictional e-book subscription application called PageLeaf. The dataset contains 800 customer records and is used to understand customer behaviour and develop an initial churn prediction model.

The project covers data inspection, preprocessing, visualisation and baseline model evaluation using Logistic Regression.

## Objectives

- Inspect the dataset and identify missing values.
- Calculate the overall customer churn rate.
- Generate three visualisations to understand customer behaviour.
- Preprocess and encode the dataset.
- Split the data into training and testing sets using stratification.
- Train a Logistic Regression model.
- Compare the model against an always-not-churned baseline.
- Evaluate model performance.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Load and inspect the customer dataset.
2. Identify missing values and examine data distributions.
3. Calculate the churn percentage.
4. Generate three exploratory visualisations.
5. Encode categorical variables and prepare numerical features.
6. Split the dataset into 80% training and 20% testing data using stratification.
7. Train a Logistic Regression model.
8. Generate predictions on the test dataset.
9. Compare the model with an always-not-churned baseline.
10. Evaluate accuracy, precision, recall and the confusion matrix.

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- Confusion Matrix

The baseline comparison helps determine whether Logistic Regression provides useful predictive performance beyond simply predicting that every customer will remain subscribed.

## Expected Outcome

A processed dataset, three exploratory charts, a trained baseline churn model and an evaluation summary comparing the model with the baseline.

## Author
M. Ayshwarya
