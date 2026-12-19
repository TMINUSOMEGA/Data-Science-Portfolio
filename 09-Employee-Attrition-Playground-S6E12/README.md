# Employee Attrition Prediction — Playground S6E12

## Objective

Predict the probability of employee attrition from employee and job characteristics for the [Kaggle Playground Series S6E12 competition](https://www.kaggle.com/competitions/playground-series-s6e12).

## Data and tools

The notebook reads the competition's `train.csv`, `test.csv`, and `sample_submission.csv` from Kaggle's input directory. Obtain them from the competition page under its data terms. The datasets are not included here.

The workflow uses Python, NumPy, pandas, Matplotlib, Seaborn and scikit-learn.

## Workflow

1. Inspect the target distribution and missing values, and separate IDs from predictors.
2. Fill missing numeric values with training medians and categorical values with a missing label. Encode categories and the target.
3. Standardize features and apply principal component analysis (PCA) to retain ten components.
4. Visualize a sample of the first two components by target class.
5. Tune a histogram gradient boosting classifier with three-fold grid search using ROC AUC on a 30,000-row sample.
6. Fit the selected model on the full training data and write predicted probabilities to `submission.csv`.

## Results and limitations

The saved notebook reports a best cross-validation ROC AUC of approximately 0.8182 on the sample, with learning rate 0.05, maximum depth 3 and 200 iterations. This is a validation result, not a confirmed competition score. Preprocessing and PCA are fitted before cross-validation, so the score may be optimistic.

## Learning outcomes

This exercise practices handling mixed features, dimensionality reduction, visual exploration, model tuning and preparing a Kaggle submission. To reproduce it, attach the competition data in Kaggle and run the notebook in order.
