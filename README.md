# Predicting diabetes from health measurements

## What is this project about?

Diabetes is a condition where the body struggles to control blood sugar. If it is found early, it can be managed well. If it is missed, it can lead to serious health problems.

This project builds a computer model that looks at a few simple health measurements of a woman and estimates whether she is likely to have diabetes. It is a practice project, meant to show how data can support early screening. It is not a medical tool and should not be used to diagnose anyone.

## The aim

To build a model that predicts whether a woman has diabetes using her health measurements, and to measure honestly how well it works.

## The objectives

1. Prepare the data by fixing hidden missing values.
2. Train a model that predicts diabetes (yes or no).
3. Measure how many real diabetic women the model finds, and how often it raises a false alarm.
4. Show how changing the model's decision rule changes this balance.

## The data

The data comes from a well-known public dataset of 768 women of Pima Indian heritage, all aged 21 or older. Each woman has 8 measurements, and the model uses them to make its prediction:

| Measurement | What it means |
|---|---|
| Pregnancies | Number of times the woman has been pregnant |
| Glucose | Blood sugar level after a glucose drink |
| Blood pressure | The bottom number in a blood pressure reading |
| Skin thickness | Skin fold thickness at the arm, a rough sign of body fat |
| Insulin | Level of the hormone that controls blood sugar |
| BMI | Body mass index, which relates weight to height |
| Diabetes pedigree | A score for family history of diabetes |
| Age | Age in years |

The answer the model tries to predict is simple: diabetic or not diabetic.

## How the work was done

- Some measurements had zeros that were really missing values, so I replaced them with the typical (median) value of each measurement.
- I split the women into two groups: 80% for the model to learn from, and 20% kept aside to test it fairly on women it had never seen.
- I trained a logistic regression model, a standard method that turns the measurements into a probability of diabetes.
- I checked its results using a confusion matrix, which counts correct and wrong predictions.

## How to read the results

Four counts describe every prediction:

- **True positive:** a diabetic woman the model correctly flagged
- **False negative:** a diabetic woman the model missed
- **False positive:** a healthy woman the model flagged by mistake (a false alarm)
- **True negative:** a healthy woman the model correctly cleared

From these, I measured:

- **Recall:** of the women who really have diabetes, how many the model found
- **Precision:** when the model says "diabetic", how often it is right
- **Specificity:** of the healthy women, how many the model correctly cleared
- **F1 score:** one score that balances precision and recall

## Results

At first, the model flagged a woman as diabetic only when it was at least 50% sure. I then lowered that bar to 35% to see the effect.

| Decision rule | Diabetic women found | Diabetic women missed | False alarms | Recall | Precision | Specificity | F1 |
|---|---|---|---|---|---|---|---|
| 50% sure | 27 | 27 | 18 | 0.500 | 0.600 | 0.820 | 0.545 |
| 35% sure | 37 | 17 | 26 | 0.685 | 0.587 | 0.740 | 0.632 |

## Key takeaway

At the 50% rule, the model missed half of the diabetic women, even though its overall accuracy looked acceptable at 71%. Always predicting "not diabetic" would already be right 65% of the time, so accuracy alone can hide a weak model.

Lowering the rule to 35% found 10 more diabetic women, at the cost of 8 more false alarms. In health screening, missing a real case is usually worse than a false alarm, so the lower rule is the better trade-off here. In practice, the right balance would be decided together with doctors.

## Charts

![Old vs new confusion matrix](confusion_matrix_old_vs_new.png)

![Logistic regression on glucose](logistic_regression_glucose.png)

The second chart uses glucose only, to show how the model turns one measurement into a probability. The full model uses all 8 measurements.

## Limitations

The dataset is small and comes from one population, so the results should not be assumed to hold for everyone.

## Tools

Python, pandas, scikit-learn, Matplotlib
