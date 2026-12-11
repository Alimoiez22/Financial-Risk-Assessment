# Financial Risk Assessment

**[Project report (PDF)](report/Project_Report.pdf)** · [read it on GitHub](report/Project_Report.md)

Predicting loan default with logistic regression and a random forest, on a **synthetic** dataset of 10,000 customers.

**Main finding:** both models score above 99%, and that is a warning, not a success. The label in this dataset follows a simple rule, so there is almost nothing to learn. I keep the project because spotting that is the useful part.

## Results

Held-out test set of 3,000 customers, from the [notebook](Financial_Risk_Assessment.ipynb):

| Model | Accuracy | ROC AUC |
|---|---:|---:|
| Logistic regression | 0.994 | 0.9998 |
| Random forest | 0.999 | 0.99999 |

Logistic regression by class:

| Class | Precision | Recall | F1 | Customers |
|---|---:|---:|---:|---:|
| 0, repaid | 0.99 | 0.99 | 0.99 | 964 |
| 1, defaulted | 0.99 | 1.00 | 1.00 | 2,036 |

![Feature importance](images/feature-importance.png)

Debt-to-income carries most of the weight, which is what led to the finding below.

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

## Problems found

| Problem | How it showed up | What to do about it |
|---|---|---|
| The label is almost a fixed rule | Predicting default when debt-to-income is above 2, or above 1.7 with bad credit history, is right for **99.65%** of all 10,000 rows with no model at all | Use real lending data. The scores here say nothing about real borrowers |
| Too many defaults | 67.9% of customers default, far from a normal loan book | Same as above |
| Unscaled inputs | Logistic regression gave a convergence warning | Add a `StandardScaler` before it |
| Wrong numbers on this page | The old README listed an F1 of 0% next to 99.4% accuracy, and methods such as SMOTE that the notebook does not use | Corrected here from the notebook output. The [report](Financial_Risk_Report.md) and [slides](Financial_Risk_Presentation.pptx) still have the old numbers |

## Run it

```bash
pip install pandas scikit-learn matplotlib seaborn jupyter
jupyter notebook Financial_Risk_Assessment.ipynb
```

The data file is `synthetic_financial_dataset.csv`.

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
