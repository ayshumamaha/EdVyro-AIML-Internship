# Model Comparison and Tuning

## Project Overview

This project focuses on comparing machine learning models for predicting customer churn in the fictional PageLeaf e-book subscription application.

Multiple classification algorithms are evaluated using a common preprocessing pipeline and cross-validation. Hyperparameter tuning is performed to identify a suitable model for churn prediction.

## Objectives

- Compare multiple classification algorithms.
- Apply consistent preprocessing to all models.
- Perform five-fold stratified cross-validation.
- Tune model hyperparameters using grid search.
- Record model configurations and experiment settings.
- Evaluate precision, recall, F1-score and ROC-AUC.
- Select and recommend the best-performing model.
- Evaluate the selected model on held-out test data.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Models Compared

The project considers the following classification algorithms:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

The available models are compared using the same dataset and evaluation approach.

## Project Workflow

1. Load the prepared customer churn dataset.
2. Separate input features and the target variable.
3. Create a consistent preprocessing pipeline.
4. Configure the classification models.
5. Perform five-fold stratified cross-validation.
6. Compare the initial model performance.
7. Apply GridSearchCV for hyperparameter tuning.
8. Record the best parameters and experiment settings.
9. Compare precision, recall, F1-score and ROC-AUC.
10. Select the most suitable model.
11. Evaluate the selected model using held-out test data.

## Evaluation Metrics

- Precision
- Recall
- F1-score
- ROC-AUC

These metrics provide a more detailed assessment of classification performance than accuracy alone.

## Expected Outcome

A model comparison summary, tuned model configurations, cross-validation results and final evaluation of the selected churn prediction model.

## Author
M. Ayshwarya
