# Spaceship Titanic — Passenger Transport Prediction

## Project Overview

This project uses machine learning to predict whether passengers aboard the Spaceship Titanic were transported to another dimension.

The goal was to explore passenger information, prepare the data, build a classification model, and generate predictions for the Kaggle competition.

## Competition

- **Platform:** Kaggle
- **Competition:** [Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic)
- **Notebook:** Spaceship Titanic
- **Model:** XGBoost Classifier
- **Validation Accuracy:** 81.77%

## Dataset

The dataset contains:

| Dataset | Records |
|---|---:|
| Training data | 8,693 |
| Test data | 4,277 |

The target variable is `Transported`, which indicates whether a passenger was transported.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Exploratory Data Analysis

The notebook includes:

1. Loading the training, test, and sample submission files.
2. Inspecting dataset dimensions and data types.
3. Checking missing values.
4. Exploring numerical feature distributions.
5. Examining the target variable and its distribution.

## Data Preprocessing and Feature Engineering

Several preprocessing steps were performed:

- Split the `Cabin` column into three new features:
  - `Deck`
  - `CabinNum`
  - `Side`
- Converted `CabinNum` into a numerical feature.
- Removed the original `Cabin` column.
- Removed `Name` from the feature set.
- Excluded `PassengerId` from model features.
- Filled missing categorical values with `"Missing"`.
- Filled missing numerical values using the median.
- Applied Label Encoding to categorical features.

The training and test features were combined during preprocessing to keep categorical encoding consistent.

## Model Development

The classification model used was **XGBoost Classifier**.

The model was configured with:

| Parameter | Value |
|---|---:|
| Number of estimators | 500 |
| Learning rate | 0.05 |
| Maximum depth | 5 |
| Subsample | 0.8 |
| Column sample by tree | 0.8 |
| Random state | 42 |

The training dataset was split into training and validation sets:

- Training portion: 80%
- Validation portion: 20%
- Stratification: Enabled

## Results

<badge color="success">81.77% validation accuracy</badge>

The model achieved a validation accuracy of approximately **81.77%**.

This result was calculated using a local validation split and is not a Kaggle leaderboard score.

## Submission

After validation, the model was trained again using the full training dataset.

Predictions were generated for the 4,277 test passengers and saved in the required Kaggle submission format.

## Key Learnings

Through this project, I practiced:

- Exploratory data analysis.
- Handling missing values.
- Feature engineering from existing columns.
- Categorical feature encoding.
- Training an XGBoost classification model.
- Using stratified train-validation splitting.
- Evaluating classification accuracy.
- Generating Kaggle competition submissions.

## Future Improvements

Possible improvements include:

- Testing additional XGBoost parameters.
- Comparing XGBoost with other classification algorithms.
- Improving feature engineering.
- Using a preprocessing pipeline to prevent information leakage during validation.
- Exploring feature importance.

---

**Project Status:** Completed
