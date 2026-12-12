# Employee Attrition Prediction

## Project Overview

This project focuses on predicting employee attrition using machine learning. The goal is to identify patterns in employee data and estimate the probability that an employee will leave an organization.

The project was completed as part of the Kaggle Playground Series S6E12 competition.

## Competition

- **Platform:** Kaggle
- **Competition:** [Playground Series S6E12](https://www.kaggle.com/competitions/playground-series-s6e12)
- **Notebook:** [Employee Attrition Prediction](https://www.kaggle.com/code/louisricky/notebook162a4fd494)
- **Kaggle Public Score:** 0.83411

## Dataset

The dataset contains:

- 699,689 training records
- 299,867 test records
- 29 training columns, including the target

The target variable is `Attrition`, indicating whether an employee left the organization.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Data Exploration and Preprocessing

The notebook includes:

1. Loading the training, test, and sample submission datasets.
2. Inspecting dataset dimensions, data types, and missing values.
3. Examining the target distribution.
4. Separating numerical and categorical features.
5. Filling missing numerical values using training-set medians.
6. Filling missing categorical values with `"Missing"`.
7. Encoding categorical features using LabelEncoder.

The target classes were encoded as `No` and `Yes`.

## Model Development

The model used was **HistGradientBoostingClassifier** from Scikit-learn.

A sample of 30,000 training records was used for hyperparameter tuning with GridSearchCV.

The search evaluated:

- Learning rates: 0.05 and 0.1
- Maximum depths: 3 and 6
- Maximum iterations: 100 and 200
- Cross-validation folds: 3

The selected parameters were:

| Parameter | Selected value |
|---|---:|
| Learning rate | 0.1 |
| Maximum depth | 3 |
| Maximum iterations | 100 |

The selected model was then trained on the full training dataset.

## Results

| Metric | Result |
|---|---:|
| Best cross-validation ROC AUC | 0.82831 |
| Kaggle public score | 0.83411 |

The cross-validation result was obtained during hyperparameter tuning on a 30,000-row sample. The Kaggle score is a separate competition evaluation.

## Submission

The trained model generated attrition probabilities for the test dataset, which were saved in `submission.csv` using the required competition format.

## Key Learnings

Through this project, I practiced:

- Exploring a large structured dataset.
- Understanding class distribution.
- Preparing numerical and categorical features.
- Encoding categorical variables.
- Using gradient boosting for binary classification.
- Tuning hyperparameters with GridSearchCV.
- Evaluating models using ROC AUC.
- Preparing predictions for a Kaggle competition.

## Future Improvements

Possible improvements include:

- Testing additional classification algorithms.
- Using a pipeline to make preprocessing and validation more consistent.
- Comparing different feature-encoding strategies.
- Exploring feature importance and model interpretation.
- Performing more extensive hyperparameter optimization.

---

**Project Status:** Completed
