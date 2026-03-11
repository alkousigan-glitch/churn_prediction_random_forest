# Customer Churn Prediction using Random Forest

A machine learning project to predict whether a telecom customer will churn based on their usage behavior.

---

## Dataset

- 3157 records and 14 features
- Target column : Churn (1 = Churned, 0 = Not Churned)

---

## What This Notebook Does

- Loads and cleans the telecom churn dataset
- Handles missing values using mean and mode
- Trains a Random Forest Classifier
- Evaluates model using confusion matrix and classification report
- Applies RFE to select the top 10 features
- Retrains and evaluates the final model

---

## Results

| Metric          | Score |
|-----------------|-------|
| Accuracy        | 94%   |
| Churn Precision | 89%   |
| Churn Recall    | 72%   |
| Churn F1-Score  | 80%   |

---

## Libraries Used

- pandas, numpy, matplotlib, seaborn, scikit-learn

---

## Author

Kousigan
