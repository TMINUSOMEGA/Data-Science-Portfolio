# Backpack Price Prediction

## Project Overview

This project focuses on predicting backpack prices using machine learning regression techniques.

The goal was to explore a large product dataset, preprocess numerical and categorical features, train a regression model, and generate price predictions for a Kaggle competition.

## Competition

- **Platform:** Kaggle
- **Competition:** [Playground Series S5E2](https://www.kaggle.com/competitions/playground-series-s5e2)
- **Notebook:** [My Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebook40409d2efa)
- **Model:** HistGradientBoostingRegressor
- **Kaggle Private Score:** 38.98020

## Dataset

The project used three main datasets:

| Dataset | Records |
|---|---:|
| Original training data | 300,000 |
| Additional training data | 3,694,318 |
| Test data | 200,000 |
| Combined training data | 3,994,318 |

The target variable is `Price`.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Exploratory Data Analysis

The notebook includes:

1. Loading the original training, additional training, test, and sample submission datasets.
2. Combining the two training datasets.
3. Inspecting dataset dimensions and data types.
4. Checking missing values and duplicate records.
5. Exploring the distribution of backpack prices.
6. Visualizing the target variable using histograms and boxplots.

## Feature Engineering and Preprocessing

The model used the following features:

- Brand
- Material
- Size
- Compartments
- Laptop Compartment
- Waterproof
- Style
- Color
- Weight Capacity (kg)

Features were separated into numerical and categorical groups.

Preprocessing included:

- Numerical features: median imputation.
- Categorical features: most-frequent imputation.
- One-hot encoding with `handle_unknown='ignore'`.
- ColumnTransformer to apply the appropriate preprocessing to each feature group.

## Model Development

The model used was **HistGradientBoostingRegressor** from Scikit-learn.

The configuration was:

| Parameter | Value |
|---|---:|
| Maximum iterations | 100 |
| Maximum leaf nodes | 15 |
| Learning rate | 0.1 |
| Random state | 42 |

The data was divided into training and validation portions using an 80/20 split.

## Results

| Metric | Result |
|---|---:|
| Validation RMSE | 38.87797 |
| Kaggle private score | 38.98020 |

The validation RMSE and Kaggle private score are separate evaluation results.

**Important implementation detail:** The validation experiment used the 80/20 split, while the final submission model was fitted using a random sample of 20,000 records from the combined training data. Therefore, the validation result does not directly measure the final submission model.

## Submission

The final model generated predictions for the 200,000 test records.

The predictions were saved in `submission.csv` using the competition's required format.

## Key Learnings

Through this project, I practiced:

- Combining multiple training datasets.
- Working with millions of records.
- Exploratory data analysis.
- Building preprocessing pipelines.
- Handling numerical and categorical features.
- One-hot encoding.
- Gradient boosting regression.
- Evaluating regression models using RMSE.
- Preparing Kaggle competition submissions.

## Future Improvements

Possible improvements include:

- Training the final model on more of the available training data.
- Comparing different regression algorithms.
- Experimenting with additional model parameters.
- Exploring feature importance.
- Improving validation consistency with the final training procedure.

---

**Project Status:** Completed
