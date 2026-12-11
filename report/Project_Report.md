# Financial Risk Assessment

Predicting loan default, and spotting a result too good to be true

**Ali Moiez** | Machine learning project, 2025

[Download as PDF](Project_Report.pdf) | [Repository](https://github.com/Alimoiez22/Financial-Risk-Assessment)

Two models predict loan default on a synthetic dataset, and both score above 99%. The reason is that the label almost follows a fixed rule. Spotting that is the useful part.

| 10,000 | 0.994 | 0.999 | 99.65% |
|---|---|---|---|
| synthetic customers | logistic regression accuracy | random forest accuracy | from one rule, no model |

## The problem

Lenders need to know which customers may not repay a loan.

## Results

Test set of 3,000 customers:

| Method | Accuracy | ROC AUC |
|---|---:|---:|
| Logistic regression | 0.994 | 0.9998 |
| Random forest | 0.999 | 0.99999 |

One rule does about as well with no model: predict default when debt-to-income is above 2, or above 1.7 with bad credit history. It is right for 99.65% of all 10,000 rows. The high scores therefore say nothing about real borrowers.

## Charts

![Debt-to-income carries most of the weight](../images/feature-importance.png)

*Debt-to-income carries most of the weight*

![Risk scores from 0 to 100](../images/risk-score.png)

*Risk scores from 0 to 100*

## Data

A synthetic file of 10,000 customers with income, age, credit history, loan and debt.

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas | Loading and preparing the data |
| scikit-learn | Logistic regression, random forest, metrics |
| Matplotlib, Seaborn | ROC curve, feature importance, score distribution |
| Jupyter notebook | Running and presenting the work |

## How I built it

1. **Loaded the data:** income, age, credit history, loan amount and length, total debt, dependents and debt-to-income ratio.
2. **Built features.** I one-hot encoded credit history and added a loan-to-income ratio.
3. **Split the data** 70/30, stratified so both sets have the same share of defaults.
4. **Trained two models:** logistic regression as a simple baseline, and a random forest.
5. **Evaluated** with a classification report, ROC curve and feature importance.
6. **Turned probabilities into a 0 to 100 risk score.**

## Problems found and how they were handled

| Problem | How it showed up | What to do about it |
|---|---|---|
| The label is almost a fixed rule | Predicting default when debt-to-income is above 2, or above 1.7 with bad credit history, is right for **99.65%** of all 10,000 rows with no model at all | Use real lending data. The scores here say nothing about real borrowers |
| Too many defaults | 67.9% of customers default, far from a normal loan book | Same as above |
| Unscaled inputs | Logistic regression gave a convergence warning | Add a `StandardScaler` before it |

## Limits

- Synthetic data. 67.9% of customers default, far from a normal loan book.
- Inputs were not scaled, which gave a warning in logistic regression.
- The older report and slides in the repository still have wrong numbers.

## How this was built

This is a 2025 learning project. Its README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in the repository.

---

Report drafted in December 2026 with an AI assistant (Claude) from this repository's documentation and result files.
