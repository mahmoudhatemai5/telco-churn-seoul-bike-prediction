# Telco Customer Churn and Seoul Bike Sharing Prediction

Two scikit-learn models in one notebook, from data cleaning to evaluation.

## Contents

- `telco_churn_and_seoul_bike.ipynb`: the notebook
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: Telco Customer Churn dataset (7,043 rows)
- `SeoulBikeData.csv`: Seoul Bike Sharing dataset (8,760 rows)

## Projects

1. **Telco customer churn (classification).** Logistic Regression predicts whether a customer will churn, with robust scaling and one-hot encoding.
2. **Seoul bike sharing demand (regression).** Linear Regression predicts the hourly rented bike count from weather and calendar features.

## Run

```bash
pip install pandas scikit-learn jupyter
jupyter notebook telco_churn_and_seoul_bike.ipynb
```
