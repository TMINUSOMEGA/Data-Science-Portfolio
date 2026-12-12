# Bank Customer Churn Prediction

## Project Overview

This project uses machine learning to predict whether bank customers are likely to leave a bank.

The goal was to prepare customer data, encode categorical variables, scale numerical features, train a Logistic Regression model, and generate predictions for a Kaggle competition.

## Competition

- **Platform:** Kaggle
- **Competition:** [Playground Series S4E1](https://www.kaggle.com/competitions/playground-series-s4e1)
- **Notebook:** [My Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebookdb5defbffa)
- **Model:** Logistic Regression
- **Kaggle Private Score:** 0.80920 (Version 1)

## Dataset

The project uses customer information to predict the target variable `Exited`.

The target indicates whether a customer left the bank.

The notebook loads:
- Training dataset
- Test dataset
- Sample submission file

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn

## Data Preprocessing

The notebook includes:

1. Loading the training and test datasets.
2. Inspecting the available columns.
3. Removing identifier columns:
   - `id`
   - `CustomerId`
   - `Surname`
4. Identifying categorical features.
5. Applying Label Encoding to categorical variables.
6. Separating the target variable `Exited`.
7. Applying StandardScaler to scale the features.

## Model Development

The model used was **LogisticRegression** from Scikit-learn.

Logistic Regression is a classification algorithm that estimates the probability of an observation belonging to a particular class.

The model was trained using the prepared training features and target values.

## Results

| Metric | Result |
|---|---:|
| Kaggle private score | 0.80920 |
| Local validation score | Not calculated in this notebook |

The Kaggle score represents the competition's private leaderboard evaluation.

## Submission

The trained model generated predictions for the test dataset.

Predictions were saved in `submission.csv` using the competition's required format.

## Key Learnings

Through this project, I practiced:

- Preparing structured customer data.
- Removing identifier columns.
- Encoding categorical variables.
- Scaling features using StandardScaler.
- Applying Logistic Regression to a classification problem.
- Generating predictions for a Kaggle competition.
- Preparing submission files.

## Future Improvements

Possible improvements include:

- Creating a train-validation split.
- Evaluating the model using ROC AUC and other classification metrics.
- Comparing Logistic Regression with Random Forest and Gradient Boosting.
- Exploring One-Hot Encoding for categorical features.
- Building a preprocessing and modeling Pipeline.
- Exploring feature importance and customer churn patterns.

---

**Project Status:** Completed
