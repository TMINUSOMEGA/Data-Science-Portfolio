# Credit Card Fraud Detection

## Project Overview

This project uses machine learning to identify potentially fraudulent credit card transactions.

It was developed as part of the **Kaggle Playground Series Season 6, Episode 11** competition.

The goal was to train a classification model that estimates the probability that a transaction is fraudulent.

## Competition and Notebook

- **Competition:** [Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/competitions/playground-series-s6e11)
- **Kaggle Notebook:** [View my notebook](https://www.kaggle.com/code/louisricky/notebook4d899973f0)
- **Recorded Kaggle Version:** [Version 1](https://www.kaggle.com/code/louisricky/notebook4d899973f0?scriptVersionId=373523531)

## Dataset

The dataset contained:

| Dataset | Rows |
|---|---:|
| Training data | 699,960 |
| Test data | 299,984 |

The target column was `is_fraud`.

The features included transaction amounts, customer information, transaction activity, card information, authentication methods, and device details.

## Work Performed

### 1. Data Loading

Loaded the training and test CSV files using Pandas.

### 2. Feature Preparation

- Saved the test dataset's `id` column for the final submission.
- Removed `id` from the model features.
- Identified five categorical columns:
  - `merchant_category`
  - `card_type`
  - `auth_method`
  - `channel`
  - `device_type`

### 3. Categorical Data Handling

Converted the categorical columns into Pandas category data types.

The test dataset was assigned the same category levels as the training dataset.

### 4. Training and Validation

Separated the features (`X`) and target (`y`).

Used `train_test_split` to divide the training data:

- 80% for training
- 20% for validation
- Random state: 42

### 5. Model Training

Used the **HistGradientBoostingClassifier** from Scikit-learn.

The model was configured with:

- `categorical_features='from_dtype'`
- `random_state=42`

### 6. Model Evaluation

Evaluated the model using ROC AUC.

The validation result was:

**0.9449249848515401**

### 7. Prediction and Submission

Used `predict_proba()` to generate fraud probabilities for the test dataset.

Created a `submission.csv` file containing:

- Transaction IDs
- Predicted fraud probabilities

## Results

| Evaluation | ROC AUC |
|---|---:|
| Local validation | 0.94492 |
| Kaggle private score (Version 1) | 0.93925 |

These scores come from different evaluations and should not be treated as the same metric result.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- HistGradientBoostingClassifier
- Kaggle Notebooks

## What I Learned

Through this project, I practiced:

- Preparing large datasets for machine learning.
- Handling categorical features with Pandas.
- Splitting data into training and validation sets.
- Training gradient boosting classification models.
- Evaluating classification models with ROC AUC.
- Generating probability-based predictions.
- Preparing Kaggle competition submissions.

## Possible Improvements

- Experiment with additional classification algorithms.
- Compare different feature engineering approaches.
- Perform more systematic hyperparameter tuning.
- Investigate model performance on different validation splits.

## Disclaimer

This is an educational machine learning project developed for a Kaggle competition. It is not a production fraud detection system.
