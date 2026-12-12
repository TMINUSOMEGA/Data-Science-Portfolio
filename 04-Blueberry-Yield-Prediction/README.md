# Blueberry Yield Prediction

## Project Overview

This project uses machine learning to predict blueberry crop yield based on agricultural and environmental features.

The goal was to explore the dataset, prepare numerical features, train a regression model, and generate predictions for the Kaggle competition.

## Competition

- **Platform:** Kaggle
- **Competition:** Blueberry Yield Prediction
- **Notebook:** [My Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebookb1461abe20)
- **Model:** Random Forest Regressor
- **Kaggle Private Score:** 242.18776

## Dataset

| Dataset | Records |
|---|---:|
| Training data | 15,000 |
| Test data | 10,000 |

The target variable is `yield`.

The `id` column was excluded from the model features.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Data Exploration and Preprocessing

The notebook includes:

1. Loading training, test, and sample submission datasets.
2. Inspecting dataset dimensions and data types.
3. Reviewing statistical summaries.
4. Checking missing values.
5. Separating the target variable from the input features.
6. Removing the `id` column.
7. Filling missing numerical values using training-set medians.

The training dataset contained no missing values.

## Model Development

The model used was **RandomForestRegressor** from Scikit-learn.

GridSearchCV was used to tune the model.

The parameter search included:

| Parameter | Values tested |
|---|---|
| Number of estimators | 100, 200 |
| Maximum depth | 5, 10, None |
| Cross-validation folds | 3 |

The selected parameters were:

| Parameter | Best value |
|---|---:|
| Number of estimators | 200 |
| Maximum depth | 10 |

A sample of up to 50,000 training records was used for model tuning.

## Results

| Metric | Result |
|---|---:|
| Cross-validation RMSE | 368.68542 |
| Kaggle private score | 242.18776 |

The cross-validation RMSE and Kaggle private score are separate evaluation results.

The cross-validation result was obtained during hyperparameter tuning, while the Kaggle score came from the competition's private leaderboard.

## Submission

The selected Random Forest model was trained on the full training dataset.

Predictions were generated for the 10,000 test records and saved as `submission.csv`.

## Key Learnings

Through this project, I practiced:

- Regression problem solving.
- Exploratory data analysis.
- Numerical feature preprocessing.
- Random Forest regression.
- Hyperparameter tuning with GridSearchCV.
- Evaluating regression models using RMSE.
- Generating Kaggle competition submissions.

## Future Improvements

Possible improvements include:

- Comparing Random Forest with Gradient Boosting models.
- Testing additional hyperparameters.
- Exploring feature importance.
- Improving validation strategies.
- Experimenting with feature engineering.

---

**Project Status:** Completed
