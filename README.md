# Diabetes classification metrics

Logistic regression on the Pima Indians diabetes dataset (768 women, 8 measurements), focused on understanding precision, recall, specificity and F1, and on how the decision threshold changes them.

## What I did

- Cleaned hidden missing values (zeros in glucose, blood pressure, skin thickness, insulin and BMI) using the median
- Split the data 80/20 with stratification, then scaled the features
- Trained a logistic regression model and evaluated it with a confusion matrix
- Lowered the decision threshold from 0.50 to 0.35 and compared the results

## Results

| Threshold | TP | FN | FP | TN | Precision | Recall | Specificity | F1 |
|---|---|---|---|---|---|---|---|---|
| 0.50 | 27 | 27 | 18 | 82 | 0.600 | 0.500 | 0.820 | 0.545 |
| 0.35 | 37 | 17 | 26 | 74 | 0.587 | 0.685 | 0.740 | 0.632 |

## Key takeaway

At the default threshold the model missed half of the diabetic women, even though accuracy looked acceptable at 71%. Lowering the threshold to 0.35 caught 10 more diabetic women at the cost of 8 more false alarms. In a health screening setting, missing a real case is usually the worse mistake, so the lower threshold is the better trade-off.

## Charts

![Old vs new confusion matrix](confusion_matrix_old_vs_new.png)

![Logistic regression on glucose](logistic_regression_glucose.png)

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib
