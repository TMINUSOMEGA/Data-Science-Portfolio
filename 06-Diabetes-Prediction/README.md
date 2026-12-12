# Diabetes Prediction

## Project Overview

This project uses machine learning to predict diabetes diagnosis outcomes from health and lifestyle-related features.

The goal was to explore a large structured dataset, preprocess numerical and categorical variables, tune a classification model, and generate predictions for a Kaggle competition.

**Important:** This is an educational machine learning project, not a medically validated diagnostic tool.

## Competition

- **Platform:** Kaggle
- **Competition:** [Playground Series S5E12](https://www.kaggle.com/competitions/playground-series-s5e12)
- **Notebook:** [My Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebook744111465c)
- **Model:** K-Nearest Neighbors (KNN)
- **Kaggle Private Score:** 0.61387 (Version 3)

## Dataset

| Dataset | Records |
|---|---:|
| Training data | 700,000 |
| Test data | 300,000 |

The target variable is `diagnosed_diabetes`.

The training target distribution was:

| Target | Records |
|---|---:|
| Positive (1.0) | 436,307 |
| Negative (0.0) | 263,693 |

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
4. Examining target distribution.
5. Reviewing numerical and categorical features.

No missing values were found in the training dataset.

## Data Preprocessing

The preprocessing steps included:

- Removing the `id` column from model features.
- Separating numerical and categorical features.
- Filling missing numerical values using medians.
- Handling categorical values.
- Applying Label Encoding to categorical features.
- Applying StandardScaler to numerical feature values.

The notebook also checked for categorical values in the test dataset that were not present in training.

## Model Development

The model used was **KNeighborsClassifier (KNN)** from Scikit-learn.

GridSearchCV was used to tune the number of neighbors.

The search evaluated:

- Number of neighbors: 1 through 9
- Cross-validation folds: 3
- Scoring metric: ROC AUC

The selected parameter was:

| Parameter | Best value |
|---|---:|
| Number of neighbors | 9 |

A random sample of 30,000 training records was used during hyperparameter tuning.

The final model was fitted using the first 20,000 preprocessed training records.

## Results

| Metric | Result |
|---|---:|
| Best cross-validation ROC AUC | 0.61516 |
| Kaggle private score | 0.61387 |

The cross-validation result was obtained during hyperparameter tuning on a 30,000-row sample. The Kaggle private score is a separate competition evaluation from Version 3.

## Submission

The trained KNN model generated predictions for the test dataset.

The predicted probabilities were saved in `submission.csv` using the competition's required format.

## Key Learnings

Through this project, I practiced:

- Exploring a large classification dataset.
- Understanding target distribution.
- Preparing numerical and categorical features.
- Applying Label Encoding.
- Feature scaling with StandardScaler.
- Using K-Nearest Neighbors for classification.
- Hyperparameter tuning with GridSearchCV.
- Evaluating classification models using ROC AUC.
- Generating Kaggle competition submissions.

## Future Improvements

Possible improvements include:

- Using a Scikit-learn Pipeline to keep scaling inside cross-validation and avoid information leakage.
- Training the final model on more of the available training data.
- Comparing KNN with tree-based classification models.
- Testing alternative feature-encoding methods.
- Exploring additional hyperparameters.

---

**Project Status:** Completed
