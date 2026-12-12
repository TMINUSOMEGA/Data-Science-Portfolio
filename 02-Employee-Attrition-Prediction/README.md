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

The target classes were
