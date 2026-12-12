# Airline Passenger Satisfaction Prediction

## Project Overview

This project uses machine learning to predict whether airline passengers are satisfied with their travel experience.

The goal was to explore a large passenger dataset, handle missing values, preprocess numerical and categorical features, tune a classification model, and generate predictions for a Kaggle competition.

## Competition

- **Platform:** Kaggle
- **Competition:** [Playground Series S6E10](https://www.kaggle.com/competitions/playground-series-s6e10)
- **Notebook:** [My Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebookf0b629811f)
- **Model:** HistGradientBoostingClassifier
- **Kaggle Private Score:** 0.92107 (Version 1)

## Dataset

| Dataset | Records |
|---|---:|
| Training data | 699,635 |
| Test data | 299,844 |

The target variable is `satisfaction`.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Exploratory Data Analysis

The notebook includes:

1. Loading the training, test, and sample submission datasets.
2. Inspecting dataset dimensions and data types.
3. Checking missing values.
4. Exploring numerical and categorical features.
5. Examining the target variable.

The training dataset contained 292 missing values in `Arrival Delay in Minutes`.

## Data Preprocessing

The preprocessing steps included:

- Removing the `id` column from model features.
- Separating numerical and categorical columns.
- Filling missing numerical values using training-set medians.
- Filling missing categorical values with `"Missing"`.
- Applying Label Encoding to categorical features.
- Using combined training and test categories to maintain consistent encoding.

## Model Development

The model used was **HistGradientBoostingClassifier** from Scikit-learn.

GridSearchCV was used for hyperparameter tuning on a random sample of 50,000 training records.

The search evaluated:

| Parameter | Values tested |
|---|---|
| Learning rate | 0.05, 0.1 |
| Maximum depth | 3, 6 |
| Maximum iterations | 100, 200 |
| Cross-validation folds | 3 |
| Scoring metric | ROC AUC |

The selected parameters were:

| Parameter | Best value |
|---|---:|
| Learning rate | 0.05 |
| Maximum depth | 6 |
| Maximum iterations | 200 |

The selected model was then fitted on the full training dataset.

## Results

| Metric | Result |
|---|---:|
| Best cross-validation ROC AUC | 0.95428 |
| Kaggle private score | 0.92107 |

The cross-validation result was obtained during hyperparameter tuning on a 50,000-row sample. The Kaggle private score is a separate competition evaluation.

## Submission

The final model generated predictions for the test dataset using `predict()` and saved them in `submission.csv` using the competition's required format.

## Key Learnings

Through this project, I practiced:

- Exploring a large passenger satisfaction dataset.
- Identifying and handling missing values.
- Separating numerical and categorical features.
- Applying Label Encoding.
- Using HistGradientBoostingClassifier.
- Tuning hyperparameters with GridSearchCV.
- Evaluating classification models using ROC AUC.
- Generating Kaggle competition submissions.

## Future Improvements

Possible improvements include:

- Comparing Label Encoding with One-Hot Encoding.
- Using a preprocessing Pipeline during cross-validation.
- Experimenting with probability-based predictions.
- Comparing additional classification algorithms.
- Exploring feature importance.
- Testing additional hyperparameter combinations.

---

**Project Status:** Completed
