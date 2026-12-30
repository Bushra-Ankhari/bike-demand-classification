# Bike Demand Classification
Predicts whether an hour will have high bike demand from time and weather data.

## Methods
- Cyclic time encoding and engineered features
- Logistic regression, LDA, QDA, k-NN, bagging, random forest, AdaBoost
- Nested cross-validation, bootstrap intervals, hold-out test

## Results
Best model in cross-validation: k-NN with engineered features

| Hold-out metric | Score |
|---|---|
| F1 | 0.77 |
| Recall | 0.91 |
| Precision | 0.66 |
| ROC-AUC | 0.95 |
| Accuracy | 0.90 |

The model found 53 of 58 high-demand hours, with 27 false alarms.

## Libraries
Python, NumPy, pandas, Matplotlib, SciPy, scikit-learn

The dataset is not included.
